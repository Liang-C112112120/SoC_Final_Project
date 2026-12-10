# USB-NAS 檔案完整性校驗加速器（SHA-256 AXI IP + Linux Driver）

> 平台：EGO-XZ7（Zynq-7020）｜ 系統：PetaLinux 2018.3（kernel 4.14）｜ 工具：Vivado / SDK 2018.3

---

## 1. 專案概述

在 EGO-XZ7 上建立一個 **USB 隨身碟 SMB NAS**，並自行設計一個 **SHA-256 硬體加速 IP**，
用來對 NAS 上的檔案做完整性校驗（偵測資料損毀、重複檔案）。

NAS（USB 儲存 + Samba + GbE）是**應用情境**；專案的核心工作是以下三項：

| 教授要求 | 本專案對應 |
|---|---|
| AXI Wrapper（Master、Slave） | AXI4-Lite Slave（控制暫存器與中斷）、AXI4 Master（從 DDR 讀取資料的 DMA） |
| RTL Modules | SHA-256 核心（訊息排程、64 輪壓縮）、控制 FSM、輸入緩衝 |
| Linux Driver | 平台驅動程式（DT 綁定、DMA 緩衝區、中斷、`/dev` 介面）與使用者端應用程式 |
| PPA（加分） | 面積／時序／功耗報告，加上硬體對 ARM 軟體的吞吐量與 CPU 使用率比較 |

### 為什麼選這個題目

- Samba 串流檔案時，CPU 與 USB 已是瓶頸；把雜湊運算交給硬體，可以降低 CPU 使用率。
- SHA-256 有 NIST 標準測試向量，容易建立「期待值 vs 實測值」的驗證報告。
- 迭代式 SHA-256 核心面積小、FSM 清楚，適合在期限內完成並做面積／效能取捨分析。

---

## 2. 已完成的基礎

| 項目 | 內容 | 狀態 |
|---|---|---|
| 裸機多中斷 LED 控制 | 5 顆按鈕各自一條 IRQ，Timer 提供動畫節拍 | 完成 |
| 自訂 AXI-Lite IP `button_debouncer_axi_ip` | 硬體去彈跳、按下事件旗標、4 個暫存器、5 條中斷輸出；含 AXI 層級 testbench | 完成 |
| PetaLinux 2018.3 | 開機、GbE 網路與 PHY 的裝置樹設定 | 完成 |
| Linux 字元驅動 `ego-led-cdev` | 以裝置樹解析按鈕 IP 中斷、`read` 阻塞等待事件、`write` 切換花樣 | 進行中（IRQ 綁定驗證中） |

這些成果提供了 Slave wrapper、中斷、裝置樹與 driver 的實作經驗，本專案在此基礎上新增 Master wrapper 與 DMA。

---

## 3. 系統架構
<img width="629" height="512" alt="image" src="https://github.com/user-attachments/assets/4bba5221-b3a7-4896-9600-235f1a3ffec2" />

### 一次雜湊運算的流程

1. 使用者程式從 USB 儲存讀出檔案內容，分段交給 driver。
2. Driver 把資料放進 DMA 緩衝區，寫入 `SRC_ADDR`、`LENGTH`，設定 `CTRL.START`。
3. Master 以 burst 從 DDR 讀入資料，餵給 SHA-256 核心，逐 block 處理。
4. 最後一段（`LAST`）由硬體補 padding，算出 256 位元摘要，寫入 `DIGEST` 暫存器並發出中斷。
5. Driver 在中斷中喚醒等待者，使用者程式讀回摘要並與記錄值比對。

路徑一：NAS 本身（完全不經過 SHA-256）

電腦 ⇄ 網路線 ⇄ Samba ⇄ Linux 檔案系統 ⇄ USB hub ⇄ 隨身碟

路徑二：校驗（獨立的工作，由你的程式主動發起）

nas_verify 讀檔 → driver 放進 DDR 緩衝區 → 加速器用 DMA 讀走
→ 算出 32 位元組指紋 → 中斷通知 → nas_verify 拿到指紋 → 與記錄值比對

加速器拿到的只是檔案內容的「複本」，它只輸出指紋，隨身碟上的檔案不受影響。

檔案存進 NAS 時，算一次指紋記錄下來。
之後定期重新算指紋比對。
指紋不同，代表檔案被損毀（隨身碟壞軌、傳輸錯誤）；指紋相同的兩個檔案，可以判斷是重複檔。

---

## 4. 規格（Specifications，草案）

### 4.1 功能

- 支援任意長度訊息的 SHA-256（以多段 DMA 傳輸累積雜湊狀態）。
- 硬體負責 padding 與總長度計數。
- 完成與錯誤以中斷通知，並提供週期計數器供效能量測。

### 4.2 介面

| 介面 | 類型 | 用途 |
|---|---|---|
| `S00_AXI` | AXI4-Lite Slave，32 位元 | 控制與狀態暫存器 |
| `M00_AXI` | AXI4 Master（只讀），64 位元，INCR burst | 從 DDR 讀取訊息資料，接 PS 的 `S_AXI_HP0` |
| `irq` | 高準位持續到清除 | 接 `IRQ_F2P`，經 GIC 通知 CPU |

### 4.3 暫存器對照（草案，位址位元寬需由 4 位元擴充為 7 位元）

| 偏移 | 名稱 | 存取 | 說明 |
|---|---|---|---|
| `0x00` | CTRL | RW | `[0]` START（自動清除）、`[1]` INIT（以初始值重置雜湊狀態）、`[2]` LAST（處理完本段後做 padding）、`[3]` SOFT_RESET、`[4]` IRQ_EN |
| `0x04` | STATUS | RO | `[0]` BUSY、`[1]` DONE、`[2]` ERR |
| `0x08` | IRQ_STATUS | RW1C | `[0]` DONE、`[1]` ERR，寫 1 清除 |
| `0x0C` | SRC_ADDR | RW | 本段資料的實體位址（需 8 位元組對齊） |
| `0x10` | LENGTH | RW | 本段位元組數（非 `LAST` 時須為 64 的倍數） |
| `0x14` | CYCLES | RO | 上一次運算耗用的時脈週期數 |
| `0x20`～`0x3C` | DIGEST0～7 | RO | 256 位元摘要 |

### 4.4 效能目標（預估，待實測）

- 迭代式核心：每 block 約 65 個時脈（64 輪加 1 個載入週期）。
- 50 MHz 時約 49 MB/s，100 MHz 時約 98 MB/s（理論值，不含 DMA 與 DDR 延遲）。
- 實際吞吐量與 CPU 使用率以第 8 節量測為準。

### 4.5 限制

- 目前 PL 時脈為 50 MHz，是否能提高需看時序報告。
- USB 2.0 為共用匯流排，整體 NAS 吞吐量預期受 USB 與 CPU 限制，不是 GbE。
- 單次 DMA 傳輸受緩衝區大小限制，大檔需分段。

---

## 5. 分析（Breakdown）

| 區塊 | 輸入 | 輸出 | 說明 |
|---|---|---|---|
| Slave wrapper | AXI-Lite 讀寫 | 控制訊號、狀態、`irq` | 暫存器解碼、W1C 旗標、中斷遮罩 |
| Control FSM | START、LENGTH、LAST、Master 完成訊號 | 讀取請求、核心控制 | 管理分段、block 計數、padding |
| Master wrapper | 位址、長度 | 64 位元資料流、錯誤旗標 | 發出 AR、接收 R，處理 `RRESP` 錯誤 |
| SHA-256 核心 | 512 位元 block | 256 位元雜湊狀態 | 訊息排程加 64 輪壓縮 |
| Driver | 使用者緩衝區 | 摘要 | DMA 緩衝區管理、中斷、阻塞等待 |

---

## 6. 設計（Design，草案）

### 6.1 控制 FSM

| 狀態 | 動作 | 下一狀態 |
|---|---|---|
| IDLE | 等待 START | FETCH |
| FETCH | 對一個 block 發出 AR（8 beats × 64 位元 = 64 位元組） | FEED |
| FEED | 收齊 R 資料，載入訊息暫存器 | HASH；`RRESP` 錯誤則 ERR |
| HASH | 迭代 64 輪，更新工作變數 | UPDATE |
| UPDATE | 把結果加回雜湊狀態 | 還有 block 則 FETCH；否則 PAD 或 DONE |
| PAD | `LAST` 時補 `0x80`、零、64 位元總長度，再處理 1～2 個 block | HASH |
| DONE | 寫入 `DIGEST`、設定 DONE 旗標、拉高 `irq` | IDLE |
| ERR | 設定 ERR 旗標、拉高 `irq` | IDLE（軟體清除後） |

### 6.2 Linux driver 介面（草案）

- 以 platform driver 實作，由裝置樹（`compatible`、`reg`、`interrupts`）綁定。
- DMA 緩衝區使用 `dma_alloc_coherent()` 或 reserved-memory。
- 對使用者提供 `/dev/sha256`，以 `ioctl` 傳入資料指標與長度，回傳 32 位元組摘要。
- 提供 sysfs 或 ioctl 讀取 `CYCLES`，供效能量測。

### 6.3 使用者端

- `nas_verify`：掃描 Samba 分享資料夾，對每個檔案算摘要，與記錄檔比對。
- 提供 `--sw`（純軟體）與 `--hw`（硬體加速）兩種模式，方便 PPA 比較。

---

## 7. 程式碼結構（規劃）

```text
.
├── README.md
├── docs/            規格、分析、設計、驗證報告
├── rtl/             sha256_core.v、axi_master_rd.v、sha256_axi_slave.v、頂層
├── sim/             testbench、測試向量
├── vivado/          專案與 Block Design 匯出腳本
├── petalinux/       system-user.dtsi、driver 的 recipe
├── driver/          sha256_axi.c
├── sw/              nas_verify.c、測試腳本
└── reports/         utilization、timing、power 報告
```

---

## 8. 驗證計畫（Verification）

### 8.1 測試向量（NIST）

| 輸入 | 期待的 SHA-256 |
|---|---|
| 空字串 | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` |
| `"abc"` | `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad` |

另加入 56 位元組、64 位元組、跨 block 的訊息，以及隨機資料（對照 `sha256sum`）。

### 8.2 分層驗證

| 層級 | 方法 | 通過條件 |
|---|---|---|
| 核心 | 單元 testbench | 與 NIST 向量一致 |
| Slave | AXI-Lite testbench（延伸既有 `tb_axi_btn`） | 暫存器讀寫、W1C、中斷行為正確 |
| Master | AXI memory model 或 Vivado AXI VIP | burst 位址、長度、錯誤回應處理正確 |
| 整合 | 全系統模擬 | 摘要與參考值一致 |
| 上板 | 裸機程式驗證 DMA | 摘要與 PC 計算結果一致 |
| Linux | 測試腳本，對照 `sha256sum` | 多種大小檔案結果全部一致 |

### 8.3 測試報告格式（期待 vs 實測）

| 項目 | 期待 | 實測 | 結論 |
|---|---|---|---|
| NIST 向量 | 與標準值一致 | `<待填>` | |
| 吞吐量（硬體） | 約 49 MB/s 以上（50 MHz） | `<待填>` | |
| 吞吐量（ARM 軟體） | 基準值 | `<待填>` | |
| CPU 使用率（Samba 串流中同時校驗） | 硬體低於軟體 | `<待填>` | |
| USB 讀取速度 | 待量測 | `<待填>` | |

---

## 9. PPA 分析（加分）

| 指標 | 方法 |
|---|---|
| 面積 | Vivado `report_utilization`：LUT、FF、BRAM、DSP |
| 效能 | `report_timing_summary` 的 Fmax；實測吞吐量與延遲；CPU 使用率比較 |
| 功耗 | `report_power`（工具估計值，需說明其限制） |
| 取捨 | 迭代式（1 輪／週期）與展開式（2 輪／週期）的面積對吞吐量比較 |

---

## 10. 風險與待確認事項

| 風險 | 對策 |
|---|---|
| USB 在 PetaLinux 上的支援（`usb0`、hub、儲存驅動、檔案系統） | 先用 `lsusb -t`、`lsblk` 驗證，並用 `dd` 量測讀寫速度 |
| DDR 穩定性（裸機曾有 DDR 相關問題，改放 OCM 才正常） | 在 Linux 下做記憶體壓力測試，確認 DMA 資料不會出錯 |
| AXI Master 與 HP 埠設定、快取一致性 | 使用 coherent DMA 緩衝區，先用模擬驗證 burst 行為 |
| PetaLinux 建置與開機媒體更新流程耗時 | 初期用裸機驗證硬體，driver 同步開發 |

---

## 11. 時程（相對週次，待依學期調整）

| 階段 | 內容 |
|---|---|
| M1 | 規格與暫存器定案；SHA-256 核心與 testbench 通過 |
| M2 | Slave wrapper 與整合模擬 |
| M3 | Master wrapper 與 AXI memory model 模擬 |
| M4 | 上板：裸機驗證 DMA 讀取與雜湊 |
| M5 | Linux driver 與使用者程式 |
| M6 | NAS 整合、PPA 量測 |
| M7 | 技術文件與報告 |

---

## 12. 硬體備註

- 晶片：XC7Z020-CLG484-1；記憶體：DDR3 1GB（32 位元）。
- 網路：Marvell 88E1518 PHY（RGMII）。
- USB：USB3320C ULPI PHY 之後接 GL850A USB hub（新版板卡）；4 個埠共用同一條 USB 2.0 匯流排。
- 目前設計的 PL 時脈（`FCLK_CLK0`）為 50 MHz。
