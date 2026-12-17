# 基於 Zynq-7000 軟硬體協同設計的網路檔案完整性驗證系統（CRC32）

## 專案概述
本專題以 **Zynq-7000** 開發板搭配 **PetaLinux** 為核心，結合 **Samba** 網路儲存分享（掛載 USB 儲存裝置至 `/mnt/usb`，供區網內電腦 A、B 進行檔案讀寫）與 **CRC32 完整性校驗**，並透過三顆按鈕與一顆狀態 LED 實作四態有限狀態機（FSM）。同時建立 **PS 端軟體查表法** 與 **PL 端硬體加速 IP** 的實驗對照，針對不同檔案大小（**1KB、1MB、50MB**）比較運算延遲、CPU 佔用率、FPGA 資源消耗與功耗估算。

### 目前開發進度（截至 2026-12-16）
- **已完成**：
  - PetaLinux 整合 Samba 伺服器，準備於區網內進行 A、B 雙機傳檔測試。
  - Vivado Block Design 加入雙 AXI GPIO（3-bit 按鈕輸入 `axi_gpio_0`、狀態 LED 輸出 `axi_gpio_1`）與 `xlconcat_0` 接至 Zynq PS `IRQ_F2P[1:0]`（目前按鈕中斷編號為 IRQ 29），並於 `system-user.dtsi` 覆寫 `compatible` 屬性。
  - 參考既有中斷字元裝置驅動經驗，完成 `crc32-gpio-ctrl` 按鍵中斷與 LED 控制驅動程式編譯，並撰寫整合四態 FSM 與 256-entry 查表法 CRC32（IEEE 802.3 多項式 `0xEDB88320`）的使用者空間程式。
- **待整合與上板驗證**：
  - 明日上板進行 Samba 傳檔測試、四態 FSM 實機驗證與 1KB / 1MB / 50MB 軟體端基準量測。
  - 與 PL 端隊友對接自定義 CRC32 硬體加速 IP（AXI4-Lite 或 AXI DMA）與完整 PPA／測試報告。

---

## 1. AXI Wrapper (Master, Slave)
- **AXI Slave**：
  - **PS 端周邊控制（AXI GPIO）**：透過 Zynq PS `M_AXI_GP0` 連接 `axi_gpio_0`（按鈕輸入與中斷上報）及 `axi_gpio_1`（LED 狀態輸出）。
  - **PL 端 CRC32 IP 控制介面（規劃中）**：接收來自 PS 端的控制、長度設定、啟動觸發與狀態／CRC32 結果讀取暫存器（如 AXI4-Lite Slave）。
- **AXI Master（規劃中）**：
  - **PL 端高速資料搬移**：由 PL 端 CRC32 模組透過 AXI4 Master 或 AXI DMA 主動存取 DDR 記憶體中的目標檔案資料，降低 PS 端搬運負擔。

---

## 2. RTL Modules
- **CRC32 計算核心（PL 端負責）**：實作 IEEE 802.3 CRC32 計算邏輯（多項式 `0xEDB88320`、初值 `0xFFFFFFFF`、末值 XOR `0xFFFFFFFF`），支援多位元／平行化或管線化處理以提升吞吐量。
- **介面與中斷控制模組（PL 端負責）**：包含暫存器讀寫解碼、資料串流／傳輸控制、計算完成中斷輸出，以及與 PS 端 `xlconcat` / `IRQ_F2P` 的介接訊號。

---

## 3. Linux Driver
- **按鍵中斷與 LED 控制驅動（PS 端實作）**：
  - 透過 Device Tree 節點（`crc32,btns-gpio`、`crc32,status-led`）映射 AXI GPIO 暫存器並註冊中斷處理常式，以字元裝置（`/dev/crc32_gpio`）將按鍵事件（按鈕 1、2、3）上報至使用者空間，並依狀態機指令控制 LED **恆亮**、**閃爍**或**熄滅**。
- **PL CRC32 加速驅動（整合階段補齊）**：
  - 負責配置 PL 端 CRC32 IP 參數／位址與長度、啟動硬體計算、等待計算完成中斷並回傳 CRC32 校驗值給應用程式。

---

## 4. Power, Performance, Area (PPA) ...Bonus
針對 **1KB、1MB、50MB** 三種檔案大小，比較 **PS 端（ARM Cortex-A9 軟體查表法）** 與 **PL 端（FPGA 硬體加速 IP）**：

| 比較維度 | 1KB（PS 查表法） | 1KB（PL 加速） | 1MB（PS 查表法） | 1MB（PL 加速） | 50MB（PS 查表法） | 50MB（PL 加速） |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **運算延遲（Execution Time）** | *待量測* | *待量測* | *待量測* | *待量測* | *待量測* | *待量測* |
| **CPU 佔用率** | *待量測* | *待量測* | *待量測* | *待量測* | *待量測* | *待量測* |
| **FPGA 資源消耗（LUT / FF）** | — | *待綜合統計* | — | *待綜合統計* | — | *待綜合統計* |
| **功耗估算** | *待估算* | *待估算* | *待估算* | *待估算* | *待估算* | *待估算* |

---

## 5. 技術文件

### Specifications
- **功能**：
  - 透過 PetaLinux Samba 伺服器將 `/mnt/usb` 分享給區網內電腦 A、B 進行讀寫。
  - 按鈕 1（Verify）觸發 CRC32 計算與校驗；按鈕 2（Ack / Mute）在警報下解除閃爍並保留舊基準值；按鈕 3（Update / Trust）在警報下解除警報並將最新 CRC32 更新為新基準值。
  - LED 狀態指示：恆亮＝基準已建立且安全；閃爍＝偵測到變更（ALARM）；熄滅＝警報已解除且處於未受信任變更狀態（UNTRUSTED）。
- **效能**：比較 PS 軟體查表法與 PL 硬體加速於 1KB、1MB、50MB 檔案之延遲與 CPU 佔用率。
- **介面**：Samba（SMB/CIFS over Ethernet）、AXI4 / AXI4-Lite / AXI GPIO、Linux Character Device（`/dev/crc32_gpio`）、中斷訊號（`IRQ_F2P`）。
- **驗證（Test Script）**：*待補充自動化或逐步測試腳本（含 Samba 雙機讀寫、四態 FSM 轉移與 1KB/1MB/50MB 計時記錄）*。
- **限制**：*待補充檔案鎖定／併發寫入限制、記憶體與傳輸頻寬瓶頸、時脈與資源上限等說明*。

### Analysis (Breakdown)
- **系統拆解**：將系統切分為「網路儲存層（Samba + `/mnt/usb`）」、「人機互動與狀態控制層（3 按鈕 + 1 LED + Kernel Driver + User-space FSM）」、「CRC32 計算引擎（PS 查表法 vs. PL 硬體加速 IP）」與「效能與 PPA 量測評估」。

### Design
- **架構**：*待補上系統方塊圖（標示 PS、PL、DDR、USB、Samba、AXI 匯流排與中斷線之 Input / Output 關係）*。
- **FSM（有限狀態機）**：
  - `INIT`：尚未建立基準；按下按鈕 1 計算 CRC32 並存為基準值 → 轉入 `SAFE`（LED 恆亮）。
  - `SAFE`：檔案與基準值一致（LED 恆亮）；按下按鈕 1 重新計算，若 CRC32 不符 → 轉入 `ALARM`（LED 閃爍），若相符則維持 `SAFE`。
  - `ALARM`：偵測到檔案變更（LED 閃爍）；按下按鈕 2 → 轉入 `UNTRUSTED`（LED 熄滅，保留舊基準值）；按下按鈕 3 → 更新基準值為最新 CRC32 並轉入 `SAFE`（LED 恆亮）。
  - `UNTRUSTED`：已確認警報、保留舊基準值但未信任目前檔案（LED 熄滅）；若未還原檔案再按按鈕 1 仍會回到 `ALARM`。
- **流程圖**：*待補上按鈕觸發、檔案讀取與 CRC32 比對／更新流程圖*。
- **API**：*待整理驅動程式裝置介面（`/dev/crc32_gpio` 讀寫協定）、CRC32 計算函式與 PL 硬體控制介面規格*。

### Code
- **RTL（PL 端）**：`*.v` / `*.vhd`（CRC32 計算核心、AXI Wrapper、控制／狀態暫存器與中斷邏輯）。
- **PS 與應用程式**：`crc32-gpio-ctrl`（Kernel Driver `.c`）、`crc32_guard_fsm.c`（四態 FSM 與 256-entry 查表法 CRC32 實作，以及後續 PL 加速呼叫介面）。

### Verification
- **測試報告（期待 v.s. 實際量測）**：
  - *待填入 Samba 雙機測試、四態 FSM 預期行為與實際結果對照，以及 1KB / 1MB / 50MB 預期與實際量測數據*。
