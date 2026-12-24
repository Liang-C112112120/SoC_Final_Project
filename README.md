# USB-NAS 檔案完整性校驗系統（CRC32 PS/PL 軟硬體協同設計 + Linux Driver）

> 平台：EGO-XZ7（Zynq-7020, XC7Z020-CLG484-1）｜ 系統：PetaLinux 2018.3（kernel 4.14）｜ 工具：Vivado / SDK 2018.3
> **更新日期**：2026-12-24

---

## 1. 專案概述

在 EGO-XZ7 上建立一個 **USB 隨身碟 SMB NAS**（掛載於 `/mnt/usb`，供區網內電腦 A、B 進行讀寫），結合 **CRC32（IEEE 802.3，`0xEDB88320`）完整性校驗** 與 **實體按鍵／LED 四態有限狀態機（FSM）**。

同時建立 **PS 端軟體查表法（ARM Cortex-A9）** 與 **PL 端硬體加速 IP（AXI DMA + AXI4-Stream CRC32）** 的實驗對照，針對不同檔案大小（**1KB、1MB、50MB**）比較運算延遲、I/O 瓶頸、CPU 佔用率、FPGA 資源消耗與功耗估算。

| 教授要求 | 本專案對應 |
|---|---|
| AXI Wrapper（Master、Slave） | **Slave**：`axi_gpio_0/1` 與 `crc32_axis_0`（AXI4-Lite 控制與中斷）<br>**Master**：`axi_dma_0`（MM2S 經 `axi_smc` 透過 `S_AXI_HP0` 讀取 DDR） |
| RTL Modules | PL 端 `crc32_axis_0` 計算核心（IEEE 802.3 CRC32）、介面與完成中斷控制、`xlconcat_0` |
| Linux Driver | **已完成**：`crc32-gpio-ctrl.ko`（`/dev/crc32_gpio`，按鍵中斷與 LED 控制 |
| PPA（加分） | 面積／時序／功耗報告，加上 **1KB / 1MB / 50MB** 冷讀取／暖快取下的延遲與 CPU 使用率比較 |

---

## 2. 目前開發進度（截至 2026-12-24）

| 項目 | 內容 | 狀態 |
|---|---|---|
| **PetaLinux 與 Samba NAS** | 開機、GbE 網路（Marvell 88E1518 PHY）、Dropbear SSH、USB 掛載 `/mnt/usb` 與 Samba 分享 | 完成（待雙機實測） |
| **Vivado Block Design (PS+PL)** | `axi_gpio_0`（3-bit 按鈕輸入）、`axi_gpio_1`（LED 輸出）、`xlconcat_0` 接 `IRQ_F2P[1:0]`，已於 `system-user.dtsi` 覆寫 `compatible` | 完成 |
| **Linux 按鍵/LED 驅動** | `crc32-gpio-ctrl.ko`（`/dev/crc32_gpio`）：`of_iomap` 映射、中斷清旗標、`wait_event_interruptible` 阻塞讀取、`timer_list` LED 閃爍 | 完成 |
| **User-space 四態 FSM 程式** | `crc32-guard-fsm`：IEEE 802.3 CRC-32 軟體實作、`flock(LOCK_SH)` 讀檔、`CLOCK_MONOTONIC` 分段計時、基準值持久化（`/var/lib/crc32_guard/baseline.crc32`）；已修復 `.bb` 缺 `crc32_pl_ioctl.h` 問題 | 完成 |
| **系統架構圖與交接文件** | 完成 PS/PL 橫式架構總覽圖與 `HANDOVER_PROGRESS.md` | 完成 |
| **上板驗證與 PS 基準量測** | Samba 雙機竄改測試、四態 FSM 轉移、1KB / 1MB / 50MB 冷讀取與暖快取量測 | 待執行（今日上板） |
| **PL CRC32 加速與 DMA 驅動** | `PL版的guard-fsm的.ko檔名`（`/dev/crc32_pl`）與 `axi_dma_0` / `crc32_axis_0` 實機整合對照 | 整合中 |

---

## 3. 系統架構

**PS版 系統方塊圖**
<img width="1176" height="427" alt="PS版_block diagram" src="https://github.com/user-attachments/assets/1eab2468-6510-4817-8b8a-ed2ed3ea1cef" />

**PL版 系統方塊圖**
<img width="1546" height="697" alt="PL版_block diagram" src="https://github.com/user-attachments/assets/afbd67e3-81e2-461d-b922-a8bde8f0b6ca" />

### 兩條主要資料流

* **路徑一：NAS 檔案存取（Samba）**
  `PC A / PC B` ⇄ `Gigabit Ethernet` ⇄ `smbd (Samba)` ⇄ `Linux VFS / Page Cache (DDR)` ⇄ `USB 2.0 Hub` ⇄ `/mnt/usb`
* **路徑二：檔案完整性校驗（PS 基準 vs. PL 加速）**
  * **PS - IEEE 802.3 CRC-32 軟體實作（已完成）**：按下按鈕 1 → `/dev/crc32_gpio` 中斷喚醒 `crc32-guard-fsm` → `open()` + `flock(LOCK_SH)` + `64KB read()` 分塊讀檔 → ARM Cortex-A9 查表計算 CRC32 → 比對 `/var/lib/crc32_guard/baseline.crc32` → 寫入 LED 模式。
  * **PL - IEEE 802.3 CRC-32 硬體加速 IP（整合中）**：`crc32-guard-fsm` 透過 `ioctl()` 呼叫 `/dev/crc32_pl` → `axi_dma_0` 經 `S_AXI_HP0` 從 DDR 讀取檔案緩衝區 → AXI4-Stream 送入 `crc32_axis_0` → 完成後拉高 `irq` 經 `xlconcat_0` (`IRQ_F2P[1]`) 通知 CPU 讀回結果。

---

## 4. 硬體位址與介面規格（Specifications）

### 4.1 模組與記憶體位址對應

| 模組 / 介面 | 位址 / 訊號 | 方向（PS 視角） | 說明 |
| :--- | :--- | :--- | :--- |
| `axi_gpio_0` (`btns_3bits`) | `0x4120_0000` | Slave / In | 3 顆實體按鈕輸入，`ip2intc_irpt` 接 `xlconcat_0/In0` |
| `axi_gpio_1` (`status_led`) | `0x4121_0000` | Slave / Out | 狀態 LED 輸出（`0`=熄滅、`1`=恆亮、`2`=閃爍 `HZ/4`） |
| `axi_dma_0` | `0x4040_0000` | GP0 / HP0 | MM2S DMA 控制器，經 `axi_smc` 透過 `S_AXI_HP0` 讀取 DDR |
| `crc32_axis_0` | `0x43C0_0000` | GP0 / AXIS | PL 端 CRC32 硬體加速 IP，`irq` 接 `xlconcat_0/In1` |
| `IRQ_F2P[1:0]` | `xlconcat_0/Dout` | 中斷輸入 | `[0]`=按鈕中斷（IRQ 29）、`[1]`=PL CRC32 完成中斷 |

### 4.2 系統功能定義

* **按鈕 1（Verify）**：觸發 CRC32 計算與校驗；若尚無基準則建立基準並進入 `SAFE`。
* **按鈕 2（Ack / Mute）**：在 `ALARM` 下解除 LED 閃爍，保留舊基準值並轉入 `UNTRUSTED`。
* **按鈕 3（Update / Trust）**：在 `ALARM` 下更新基準值為最新 CRC32，存檔並轉入 `SAFE`。
* **LED 狀態**：`熄滅`＝`INIT` 或 `UNTRUSTED`；`恆亮`＝`SAFE`；`閃爍`＝`ALARM`。

### 4.3 已知限制與邊界

* **USB 2.0 頻寬限制**：EGO-XZ7 的 4 埠共用同一條 USB 2.0 匯流排，冷讀取（無 Page Cache 命中）時 `TotalTime` 主要受限於 USB I/O。
* **快取影響**：同一檔案連續第二次讀取會命中 Linux Page Cache，量測時必須明確區分 **冷讀取（`drop_caches`）** 與 **暖快取**。
* **併發讀寫**：程式使用 `flock(LOCK_SH)` 共享鎖保護讀取，但 Samba 端若剛存檔尚未 flush 完成，應待寫入穩定後再觸發驗證。

---

## 5. 分析（Breakdown）

| 區塊 | 輸入 | 輸出 | 說明 |
| :--- | :--- | :--- | :--- |
| 網路儲存層 | PC A/B SMB 讀寫 | `/mnt/usb` 檔案 | PetaLinux Samba (`smbd`) + USB 儲存裝置 |
| 人機互動驅動 (`crc32-gpio-ctrl`) | `axi_gpio_0` 按鍵中斷 | `/dev/crc32_gpio` 事件、LED 控制 | `of_iomap` 映射、ISR 寫 1 清旗標、計時器閃爍 |
| 狀態控制與 PS 引擎 (`crc32-guard-fsm`) | 按鍵事件、目標檔案 | LED 模式指令、基準檔、`log` | 四態 FSM、256-entry 查表法 CRC32、分段計時 |
| PL 加速引擎（整合中） | DDR 檔案緩衝區 | CRC32 結果、`irq` | `axi_dma_0` + `crc32_axis_0` + `crc32-dma-ctrl.ko` |

---

## 6. 設計（Design）

### 6.1 四態有限狀態機（FSM）

| 狀態 | LED 狀態 | 按鈕 1（Verify） | 按鈕 2（Ack / Mute） | 按鈕 3（Update / Trust） |
| :--- | :--- | :--- | :--- | :--- |
| `INIT` | 熄滅 | 算 CRC32 → 寫入基準 → **`SAFE`** | — | — |
| `SAFE` | 恆亮 | 相符 → 維持 `SAFE`<br>不符 → **`ALARM`** | — | — |
| `ALARM` | 閃爍 | 重新計算（仍不符則維持 `ALARM`） | 保留舊基準 → **`UNTRUSTED`** | 更新並儲存新基準 → **`SAFE`** |
| `UNTRUSTED` | 熄滅 | 若未還原檔案 → **`ALARM`** | — | — |

### 6.2 Linux Driver 與 User-space 介面

* **`/dev/crc32_gpio`（已完成）**：
  * `read()`：預設透過 `wait_event_interruptible()` 阻塞等待按鍵中斷，回傳 `"btn=1..3 count=N\n"`。
  * `write()`：接收 `led_mode`（`0`=OFF、`1`=ON、`2`=BLINK），透過 `spin_lock_irqsave()` 與 `timer_list` 控制 `axi_gpio_1`。
  * Device Tree `compatible`：`crc32,btns-gpio`、`crc32,status-led`。

---

## 7. 程式碼結構

```text
.
├── README.md
├── HANDOVER_PROGRESS.md         # PS/PL 跨模型交接報告
├── recipes-modules/
│   ├── crc32-gpio-ctrl/         # 按鍵中斷與 LED 控制驅動 (.c / .bb)
│   └── ??????                   # 填入PL版的材料
├── recipes-apps/
│   ├── crc32-guard-fsm/         # 四態 FSM、IEEE 802.3 CRC-32 軟體實作
│   └── ??????                   # 填入PL版的材料
└── vivado/                      # EGO-XZ7 Block Design (GPIO / DMA / CRC32 / xlconcat)
```

---

## 8. 驗證計畫與測試腳本（Verification）

### 8.1 測試資料準備（PowerShell 產生）
* `test_1KB.txt`（1,024 Bytes）
* `test_1MB.txt`（1,048,576 Bytes）
* `test_50MB.txt`（52,428,800 Bytes）

### 8.2 逐步測試指令（以 PS 版環境為例）

```bash
mkdir -p /tmp/crc32_logs

# 載入驅動並確認裝置節點與中斷
insmod crc32-gpio-ctrl.ko
ls -l /dev/crc32_gpio
cat /proc/interrupts | grep crc32

# 逐檔量測（每檔先清 baseline；冷讀取前先於另一視窗執行 sync && echo 3 > /proc/sys/vm/drop_caches）
rm -f /var/lib/crc32_guard/baseline.crc32
crc32-guard-fsm /dev/crc32_gpio /mnt/usb/test_1KB.txt  2>&1 | tee /tmp/crc32_logs/1kb_$(date +%Y%m%d_%H%M%S).log

rm -f /var/lib/crc32_guard/baseline.crc32
crc32-guard-fsm /dev/crc32_gpio /mnt/usb/test_1MB.txt  2>&1 | tee /tmp/crc32_logs/1m_$(date +%Y%m%d_%H%M%S).log

rm -f /var/lib/crc32_guard/baseline.crc32
crc32-guard-fsm /dev/crc32_gpio /mnt/usb/test_50MB.txt 2>&1 | tee /tmp/crc32_logs/50m_$(date +%Y%m%d_%H%M%S).log
```

### 8.3 Samba 雙機與 FSM 測試報告格式

| 測試項目 | 操作與預期行為 | 實測結果 | 結論 |
| :--- | :--- | :---: | :---: |
| `INIT -> SAFE` | 按按鈕 1 建立基準，LED 恆亮 | `成功` | |
| 雙機讀取 (`SAFE`) | PC A/B 讀檔後按按鈕 1，維持 `SAFE` | `成功` | |
| 遠端竄改 (`SAFE -> ALARM`) | PC B 經 Samba 修改檔案，按按鈕 1 觸發 `Mismatch!`、LED 閃爍 | `成功` | |
| 解除警報 (`ALARM -> UNTRUSTED`) | 按按鈕 2，LED 熄滅且保留舊基準 | `成功` | |
| 更新基準 (`ALARM -> SAFE`) | 按按鈕 3，覆寫新基準並回 `SAFE`（LED 恆亮） | `成功` | |

---

## 9. 效能分析（1KB / 1MB / 50MB）

針對 **PS IEEE 802.3 CRC-32 軟體實作** 與 **PL IEEE 802.3 CRC-32 硬體加速 IP** 進行對照（`CalcTime`＝純運算時間、`TotalTime`＝含開檔／鎖／I/O 總時間）：

| 檔案大小 | 快取狀態 | PS `CalcTime (ms)` | PS `TotalTime (ms)` | PS `CPU %` 峰值 | PL `CalcTime (ms)` | PL `TotalTime (ms)` | PL `CPU %` 峰值 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **1KB** | 冷讀取 | `0.02` | `1.797` | `0.4` | `<待填>` | `<待填>` | `<待填>` |
| **1KB** | 暖快取 | `0.019` | `0.106>` | `0.4` | `<待填>` | `<待填>` | `<待填>` |
| **1MB** | 冷讀取 | `16.509` | `54.207` | `1.4` | `<待填>` | `<待填>` | `<待填>` |
| **1MB** | 暖快取 | `15.942` | `18.612` | `1.9` | `<待填>` | `<待填>` | `<待填>` |
| **50MB** | 冷讀取 | `828.698` | `2491.856` | `16.8` | `<待填>` | `<待填>` | `<待填>` |
| **50MB** | 暖快取 | `798.948` | `940.324` | `32.0` | `<待填>` | `<待填>` | `<待填>` |

* 冷讀取（Cold Read）：Page Cache 裡沒有該檔案的快取（例如剛開機、剛 drop_caches 或剛改完檔被淘汰）；按按鈕 1 時會觸發真實的 USB 實體 I/O，所以 TotalTime 通常會明顯變長（尤其 50MB 最有感）。

* 暖快取（Warm Cache）：先前已經讀過或寫過該檔案，檔案內容還留在 Linux Page Cache（DRAM）裡；按按鈕 1 呼叫 read() 時可直接命中記憶體，I/O 時間很短，但 CPU 還是會跑 crc32_update_chunk() 算 CRC32。


---

## 10. 硬體備註

- 晶片：XC7Z020-CLG484-1；記憶體：DDR3 1GB（32 位元）。
- 網路：Marvell 88E1518 PHY（RGMII）。
- USB：USB3320C ULPI PHY + GL850A USB hub（4 埠共用同一條 USB 2.0 匯流排）。
- 目前設計之 PL 時脈（`FCLK_CLK0`）為 50 MHz。
