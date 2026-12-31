# USB-NAS 檔案完整性校驗系統（CRC32 PS/PL 軟硬體協同設計 + Linux Driver）

> 平台：EGO-XZ7（Zynq-7020, XC7Z020-CLG484-1）｜ 系統：PetaLinux 2018.3（kernel 4.14）｜ 工具：Vivado / SDK 2018.3
> **更新日期**：2026-12-31

---
組員：C112112120 梁祐豪、F115112130 蔡孟廷、F115112105 陳昱融  
  
分工：PS 軟體實作 - C112112120 梁祐豪；PL 硬體加速 IP - F115112130 蔡孟廷、F115112105 陳昱融

## 1. 專案概述

在 EGO-XZ7 上建立一個 **USB 隨身碟 SMB NAS**（掛載於 `/mnt/usb`，供區網內電腦 A、B 進行讀寫），結合 **IEEE 802.3 標準 CRC-32（`0xEDB88320`）完整性校驗** 與 **實體按鍵／LED 四態有限狀態機（FSM）**。

本專案分為 **PS 端軟體對照組（`crc32-guard-fsm`）** 與 **PL 端硬體加速實驗組（`crc32-guard-fsm-pl`）**。兩者共用同一套按鍵／LED 驅動（`crc32-gpio-ctrl.ko`）與四態 FSM 邏輯，在維持 Samba 檔案分享的前提下，將運算量最大的 CRC-32 計算透過 **AXI DMA（MM2S）** 與 **AXI4-Stream** 卸載至 PL 端自製 IP（`crc32_axis_0`，每 clock 4 bytes），算完以中斷通知 PS，取代 PS 端的軟體運算。

**研究動機與假設（PS vs. PL）**：
* **動機**：在嵌入式 NAS 環境中，CPU 同時需要處理 Samba 網路傳輸、檔案系統讀寫與按鍵監控；若在大檔案校驗時由 CPU 執行 **IEEE 802.3 CRC-32 軟體實作**，會佔滿 CPU 並拉長驗證延遲。
* **假設**：將 CRC-32 卸載至 **IEEE 802.3 CRC-32 硬體加速 IP** 後，在無儲存 I/O 瓶頸（RAM／暖快取）與大檔案條件下，端到端延遲與 CPU 佔用率應顯著下降；而在小檔案（如 1 KB）或冷讀取時，則會分別受到「DMA／中斷固定開銷」與「USB 2.0 讀取頻寬」主導。

| 教授要求 | 本專案對應 |
|---|---|
| AXI Wrapper（Master、Slave） | **Slave**：`axi_gpio_0/1` 與 `crc32_axis_0`（AXI4-Lite 控制與中斷）<br>**Master**：`axi_dma_0`（MM2S 經 `axi_smc` 透過 `S_AXI_HP0` [AXI3] 讀取 DDR） |
| RTL Modules | PL 端 `crc32_axis_0`（`ego:user:crc32_axis:1.0`）、`crc32_core`、完成中斷控制、`xlconcat_0` |
| Linux Driver | **PS 按鍵／LED 驅動**：`crc32-gpio-ctrl.ko`（`/dev/crc32_gpio`）<br>**PL CRC32／DMA 驅動**：`crc32pl.ko`（`/dev/crc32pl`） |

---

## 2. 開發進度（截至 2026-12-31）

| 項目 | 內容 | 負責人 | 狀態 |
| :--- | :--- | :---: | :---: |
| **PetaLinux 與 Samba NAS** | 開機、GbE 網路（Marvell 88E1518 PHY）、Dropbear SSH、USB 掛載 `/mnt/usb` 與 Samba 分享 | PS 組員 | 完成（已雙機實測） |
| **Vivado Block Design (PS+PL)** | `axi_gpio_0`（按鈕輸入）、`axi_gpio_1`（LED 輸出）、`axi_dma_0`（MM2S）、`crc32_axis_0`、`axi_smc`、`xlconcat_0` 接 `IRQ_F2P[1:0]` | PS 組員 / PL 組員 | 完成 |
| **Linux 按鍵／LED 驅動** | `crc32-gpio-ctrl.ko`（`/dev/crc32_gpio`）：`of_iomap` 映射、中斷清旗標、`wait_event_interruptible` 阻塞讀取、`timer_list` LED 閃爍（PS/PL 共用） | PS 組員 | 完成 |
| **User-space 四態 FSM 程式** | 同一支程式的兩個版本：<br>• `crc32-guard-fsm`（PS 版，IEEE 802.3 CRC-32 軟體實作）<br>• `crc32-guard-fsm-pl`（PL 版，支援 `pl` / `sw` / `both` 模式與開機自測） | PS 組員 / PL 組員 | 完成 |
| **PL CRC32 IP 與模擬驗證** | `crc32_axis_top.v` / `crc32_core.v` 封裝為 IP，完成 19/19 RTL 回歸測試與 mutation test | PL 組員 | 完成 |
| **PL CRC32 與 DMA 驅動** | `crc32pl.ko`（`/dev/crc32pl`）：雙緩衝 ping-pong（預設 `2 × 1 MB`）、DMA 暫存器直控、中斷喚醒、`ioctl` 介面 | PL 組員 | 完成 |
| **上板驗證與效能基準量測** | Samba 雙機竄改測試、PS/PL 四態 FSM 轉移、1KB / 1MB / 50MB 冷讀取與暖快取／RAM 對照量測 | PS 組員 / PL 組員 | 完成 |

---

## 3. 系統架構

### 3.1 PS 版系統方塊圖
<img width="1176" height="427" alt="PS版_block diagram" src="https://github.com/user-attachments/assets/1eab2468-6510-4817-8b8a-ed2ed3ea1cef" />

PS 版以 Zynq-7000 PS 端硬體子系統（ARM Cortex-A9、DDR、GbE、USB 控制器）為主，搭配按鍵／LED 控制路徑進行基準量測與四態 FSM 驗證。

### 3.2 PL 版系統方塊圖
<img width="1546" height="697" alt="PL版_block diagram" src="https://github.com/user-attachments/assets/afbd67e3-81e2-461d-b922-a8bde8f0b6ca" />

`CRC32 AXI4-Stream Accelerator`（`crc32_axis_0`）為本專題自製的 Soft IP（PL 邏輯實作）；其餘如 `axi_dma_0`、`axi_gpio`、`xlconcat` 屬 PL 端 Xilinx 標準 IP，PS 端核心與周邊控制器則為 Zynq Hard IP。

### 3.3 分層系統視圖（Level 0 / Level 1）

#### Level 0：系統與外部
```mermaid
flowchart LR
  PCA[電腦 A] -- Samba 修改檔案 --> BOARD
  PCB[電腦 B] -- Samba 修改檔案 --> BOARD
  USB[(USB 隨身碟<br/>受監控的檔案)] --- BOARD
  USER((使用者)) -- 按鈕 1 / 2 / 3 --> BOARD
  BOARD[ego-xz7<br/>CRC32 檔案完整性驗證系統] -- LED 恆亮 / 閃爍 / 熄滅 --> USER
  BOARD -- UART log --> PC[MobaXterm / PuTTY]
```

#### Level 1：PS / PL 分工
```mermaid
flowchart LR
  subgraph PS[PS：ARM Cortex-A9 + Linux]
    APP[user space<br/>crc32-guard-fsm / crc32-guard-fsm-pl]
    DRV[kernel<br/>crc32pl.ko、crc32-gpio-ctrl.ko]
    DDR[(DDR)]
  end
  subgraph PL[PL：FPGA]
    ACC[CRC32 加速器<br/>axi_dma_0 + crc32_axis_0]
    IO[按鈕 / LED<br/>axi_gpio_0 / axi_gpio_1]
  end
  APP <--> DRV
  DRV -- AXI4-Lite 暫存器 --> ACC
  DRV -- AXI4-Lite 暫存器 --> IO
  ACC -- S_AXI_HP0 (AXI3) 讀資料 --> DDR
  ACC -- 中斷 GIC 62 --> DRV
  IO -- 中斷 GIC 61 --> DRV
```

### 3.4 兩條主要資料流

- **路徑一：NAS 檔案存取（Samba）**
  `PC A / PC B` ⇄ `Gigabit Ethernet` ⇄ `smbd (Samba)` ⇄ `Linux VFS / Page Cache (DDR)` ⇄ `USB 2.0 Hub` ⇄ `/mnt/usb`
- **路徑二：檔案完整性校驗（PS 基準 vs. PL 加速）**
  - **PS - IEEE 802.3 CRC-32 軟體實作**：按下按鈕 1 → `/dev/crc32_gpio` 中斷喚醒 `crc32-guard-fsm` → `open()` + `flock(LOCK_SH)` + `64KB read()` 分塊讀檔 → ARM Cortex-A9 軟體計算 CRC32 → 比對 `/var/lib/crc32_guard/baseline.crc32` → 寫入 LED 模式。
  - **PL - IEEE 802.3 CRC-32 硬體加速 IP**：`crc32-guard-fsm-pl` 透過 `write()` 與 `ioctl()` 呼叫 `/dev/crc32pl` → `axi_dma_0` 經 `S_AXI_HP0`（AXI3）從 DDR 讀取檔案緩衝區 → AXI4-Stream 送入 `crc32_axis_0` → 完成後拉高 `irq` 經 `xlconcat_0`（`IRQ_F2P[1]`，GIC 62）通知 CPU 讀回結果。

---

## 4. 規格定義（Specifications）

### 4.1 系統規格（位址、功能與邊界）

#### 模組與記憶體位址對應
| 模組 / 介面 | 位址 / 訊號 | 方向（PS 視角） | 說明 |
| :--- | :--- | :--- | :--- |
| `axi_gpio_0` (`btns_3bits`) | `0x4120_0000` | Slave / In | 3 顆實體按鈕輸入，`ip2intc_irpt` 接 `xlconcat_0/In0` |
| `axi_gpio_1` (`status_led`) | `0x4121_0000` | Slave / Out | 狀態 LED 輸出（`0`=熄滅、`1`=恆亮、`2`=閃爍 `HZ/4`） |
| `axi_dma_0` | `0x4040_0000` | `M_AXI_GP0` (AXI3) / `S_AXI_HP0` (AXI3) | MM2S DMA 控制器，經 `axi_smc` 透過 `S_AXI_HP0`（AXI3）讀取 DDR |
| `crc32_axis_0` | `0x43C0_0000` | `M_AXI_GP0` (AXI3) / AXIS | PL 端 CRC32 硬體加速 IP，`irq` 接 `xlconcat_0/In1` |
| `IRQ_F2P[1:0]` | `xlconcat_0/Dout` | 中斷輸入 | `[0]`=按鈕中斷（**GIC 61、DT `<0 29 4>`**）<br>`[1]`=PL CRC32 完成中斷（**GIC 62、DT `<0 30 4>`**） |

#### 系統功能定義
* **按鈕 1（Verify）**：觸發 CRC32 計算與校驗；若尚無基準則建立基準並進入 `SAFE`。
* **按鈕 2（Ack / Mute）**：在 `ALARM` 下解除 LED 閃爍，保留舊基準值並轉入 `UNTRUSTED`。
* **按鈕 3（Update / Trust）**：在 `ALARM` 下更新基準值為最新 CRC32，存檔並轉入 `SAFE`。
* **LED 狀態**：`熄滅`＝`INIT` 或 `UNTRUSTED`；`恆亮`＝`SAFE`；`閃爍`＝`ALARM`。

#### 已知限制與邊界
* **USB 2.0 頻寬限制**：EGO-XZ7 的 4 埠共用同一條 USB 2.0 匯流排，冷讀取（無 Page Cache 命中）時 `TotalTime` 主要受限於 USB I/O。
* **快取影響**：同一檔案連續第二次讀取會命中 Linux Page Cache，量測時必須明確區分 **冷讀取（`drop_caches`）** 與 **暖快取**。
* **併發讀寫**：程式使用 `flock(LOCK_SH)` 共享鎖保護讀取，但 Samba 端若剛存檔尚未 flush 完成，應待寫入穩定後再觸發驗證。

### 4.2 PL IP 規格（`crc32_axis_0` 與 `axi_dma_0`）

#### CRC32 演算法規格（PS / PL 一致）
| 參數 | 值 |
| :--- | :--- |
| 多項式 | `0x04C11DB7`（reflected：**`0xEDB88320`**） |
| Init / XorOut | `0xFFFFFFFF` / `0xFFFFFFFF` |
| RefIn / RefOut | `true` / `true`（每個 byte 低位元先處理） |
| 標準檢查值 | `"123456789"` → **`0xCBF43926`** |

#### 硬體規格
| 項目 | 規格 |
| :--- | :--- |
| 運算吞吐量 | 4 bytes / clock（本專案 `FCLK_CLK0 = 50 MHz` → 200 MB/s；100 MHz 時 400 MB/s） |
| 資料介面 | AXI4-Stream slave 32-bit（`TDATA`、`TKEEP`、`TLAST`、`TVALID`、`TREADY`），`TREADY` 恆為 1 |
| 控制介面 | AXI4-Lite slave 32-bit，經 `ps7_0_axi_periph` 接至 `M_AXI_GP0`（AXI3） |
| DMA | AXI DMA simple mode，只開 MM2S，32-bit，burst 16，長度暫存器 23 bit（單次最多 8 MB） |
| 記憶體路徑 | `axi_dma_0/M_AXI_MM2S` → `axi_smc` → `S_AXI_HP0`（32-bit，AXI3）→ DDR |
| 中斷 | `crc32_axis_0/irq` → `xlconcat_0/In1` → `IRQ_F2P[1]`（**GIC 62，DT `<0 30 4>`**） |
| Linux 介面 | `/dev/crc32pl`：`write()` 送資料、`ioctl()` / `read()` 取結果 |

#### 暫存器表（`crc32_axis_top`，AXI4-Lite）
| Offset | 名稱 | R/W | 說明 |
| :--- | :--- | :---: | :--- |
| `0x00` | `CTRL` | R/W | bit0 `CLEAR`（寫 1：CRC = `0xFFFFFFFF`、計數歸零、DONE 清除，自動回 0）；bit1 `IRQ_EN` |
| `0x04` | `STATUS` | R / W1C | bit0 `BUSY`（第一個 beat 到 TLAST）；bit1 `DONE`（收到 TLAST，寫 1 清除並清中斷） |
| `0x08` | `CRC_RESULT` | R | 自上次 `CLEAR` 以來所有 bytes 的 CRC32（`= state ^ 0xFFFFFFFF`） |
| `0x0C` | `BYTE_CNT` | R | 收到的 bytes 數（低 32 bit） |
| `0x10` | `BEAT_CNT` | R | 收到的 stream beats 數 |
| `0x14` | `CYCLE_CNT` | R | 傳輸期間的 clock 數 |
| `0x18` | `ID` | R | 固定 `0x43524333`（`"CRC3"`） |

* `irq = IRQ_EN & DONE`
* AXI DMA 僅使用 MM2S 之 `DMACR (0x00)`、`DMASR (0x04)`、`SA (0x18)`、`LENGTH (0x28)`，由 `crc32pl.ko` 直接操作。

#### IP 與驅動限制
* AXI4-Stream 只支援 32-bit、`TKEEP` 需為低位連續的 bytes（AXI DMA 未開 DRE 時符合）。
* DMA buffer 起始位址需 4-byte 對齊（由 `dma_alloc_coherent` 配置，已對齊）。
* 單次 DMA 傳輸 ≤ 8 MB（長度暫存器 23 bit）；`crc32pl.ko` 預設每次 1 MB，大檔案自動切段。
* 同一時間只允許一個程式開啟 `/dev/crc32pl`（其餘回傳 `EBUSY`）。
* `CYCLE_CNT` 為 32 bit，在 100 MHz 下約 42 秒溢位（50 MB 在 50 MHz 下約 0.26 秒，足夠）。

---

## 5. 分析（Breakdown）

### 5.1 系統 Breakdown 圖（PS / PL 分類）

<img width="2044" height="1964" alt="Breakdown圖" src="https://github.com/user-attachments/assets/7e4081fc-d556-486a-80a2-550a9e640172" />

> **分類說明**：本圖依 Zynq-7000 硬體實體位置將 USB 控制器（`PS7 USB0`）與 Gigabit Ethernet 控制器（`PS7 GEM0`）歸類於 **PS** 端 Hard IP 下；PL 端則包含自製 `crc32_axis_0`、`axi_dma_0`、`axi_smc` 與 `axi_gpio_0/1`。

### 5.2 模組對應關係與介面

| 軟體元件 → 硬體元件 | 中間介面 |
| :--- | :--- |
| CRC32 driver（`crc32pl.ko`）→ `crc32_axis_0` + `axi_dma_0` | AXI4-Lite 暫存器（`0x43C0_0000`、DMA `0x4040_0000`）、`IRQ_F2P[1]`（GIC 62） |
| LED + SW GPIO driver（`crc32-gpio-ctrl.ko`）→ `axi_gpio_0/1` | AXI4-Lite 暫存器（`0x4120_0000`、`0x4121_0000`）、`IRQ_F2P[0]`（GIC 61） |
| eth driver（`macb`）→ PS7 GEM0 | GEM 暫存器 `0xE000_B000`、GIC 54 |
| USB host driver（`ci_hdrc` + `usb-storage`）→ PS7 USB0 | USB0 暫存器 `0xE000_2000`、GIC 53 |
| app（`crc32-guard-fsm` / `crc32-guard-fsm-pl`）→ drivers | `/dev/crc32pl`、`/dev/crc32_gpio`（`read` / `write` / `ioctl`） |
| app → vfat file system | `open` / `read` / `flock` 檔案 `/mnt/usb/...` |

### 5.3 元件規格與 API 定義

#### ①-a app：FSM 互動 — `crc32-guard-fsm`（PS 版）／ `crc32-guard-fsm-pl`（PL 版）
> 註：`crc32-guard-fsm`（PS 版）與 `crc32-guard-fsm-pl`（PL 版）為**同一支狀態機程式的兩個版本**；PL 版沿用相同的四態 FSM、按鈕定義與基準檔路徑，並加入 `/dev/crc32pl` 呼叫與開機自我測試。

| 項目 | 內容 |
| :--- | :--- |
| 種類 | user-space 程式（C），`crc32-guard-fsm.c` / `crc32-guard-fsm-pl.c` |
| inputs | 按鈕事件：`read(/dev/crc32_gpio)` 回傳 `"btn=N count=M\n"`（N = 1/2/3）；受監控檔案 `/mnt/usb/test.txt`；基準值檔 `/var/lib/crc32_guard/baseline.crc32` |
| outputs | LED 模式：`write(/dev/crc32_gpio, "0"/"1"/"2")`（熄滅 / 恆亮 / 閃爍）；終端機 log：`[EVENT]`、`[CRC32-PL]`、`[CRC32-PS]`、`[FSM]`；更新後的基準值檔 |
| parameters | `argv[1]` gpio 裝置（預設 `/dev/crc32_gpio`）；`argv[2]` 檔案（預設 `/mnt/usb/test.txt`）；`argv[3]` 計算引擎 `pl`（預設）/ `sw` / `both`（PL 版）；`--once <file> [engine]`；`PL_CLK_MHZ = 50` |
| method | ① 以 `"123456789"` 自我測試 PL（須為 `0xCBF43926`，否則退回 `sw`）② 讀回基準值 → 有則 `SAFE`、無則 `INIT` ③ 阻塞等待按鈕 ④ 按鈕 1：計算 CRC → `INIT` 時存為基準 → 否則比對：相同 `SAFE`、不同 `ALARM` ⑤ 按鈕 2（僅 `ALARM`）：→ `UNTRUSTED`，保留舊基準 ⑥ 按鈕 3（僅 `ALARM`）：目前 CRC 存為新基準 → `SAFE` ⑦ 寫 LED 模式，回到 ③ |
| use case | `crc32-guard-fsm-pl /dev/crc32_gpio /mnt/usb/test.txt both` → PC B 經 Samba 改檔 → 按鈕 1 → `SAFE -> ALARM (Mismatch!)`，LED 閃爍 |

#### ①-b app：CRC32 對照組 — `sw_crc32()`、`crc32bench`、`pl_test.sh`
| 項目 | 內容 |
| :--- | :--- |
| 種類 | C 函式（`pl_crc32.h`）、量測程式（`crc32bench.c`）、測試腳本（`pl_test.sh`） |
| inputs | 資料緩衝區或檔案路徑；`crc32bench` 的檔案清單；`pl_test.sh` 的子指令 |
| outputs | CRC32 值；比較表（SW / PL 時間、MB/s、CPU %、加速倍數、是否一致）；`/mnt/usb/pl_logs/*.log`、`*_report.md` |
| parameters | 多項式 `0xEDB88320`（reflected）、初值 / XorOut `0xFFFFFFFF`；`crc32bench -n`（次數，預設 10）、`-f`（PL 時脈，填 50）；`pl_test.sh bench N`（每組次數，預設 5） |
| method | **IEEE 802.3 CRC-32 軟體實作**（256-entry table），量測時以 `CLOCK_MONOTONIC` 量經過時間、`CLOCK_PROCESS_CPUTIME_ID` 量 CPU 時間，重複取平均並與 PL 結果比對 |

API：
| 函式 | inputs | outputs |
| :--- | :--- | :--- |
| `uint32_t sw_crc32(const void *buf, size_t len)` | 資料、長度 | CRC32 |
| `uint32_t sw_crc32_update(uint32_t crc, const void *buf, size_t len)` | 目前狀態、資料、長度 | 新狀態（分段計算用，最後 XOR `0xFFFFFFFF`） |
| `int pl_crc32_buf(const void *buf, size_t len, uint32_t *crc)` | 資料、長度 | `*crc`；回傳 `0` 成功、`-1` 失敗 |
| `int pl_crc32_file(const char *path, uint32_t *crc)` | 檔案路徑 | `*crc`；回傳 `0` 成功、`-1` 失敗 |

#### ② CRC32 driver（Linux）— `crc32pl.ko`
| 操作 | inputs | outputs |
| :--- | :--- | :--- |
| `open("/dev/crc32pl", O_RDWR)` | （`O_TRUNC` 時自動 CLEAR） | fd；同時只允許一個使用者（否則 `EBUSY`） |
| `write(fd, buf, len)` | 任意長度、可多次 | 已送出 bytes 數；CRC 跨多次 write 累積 |
| `ioctl(fd, CRC32PL_IOC_CLEAR)` | — | CRC 回到初值、計數歸零 |
| `ioctl(fd, CRC32PL_IOC_GET, &res)` | — | 等最後一段完成，填入 `res`（`crc`, `bytes`, `beats`, `hw_cycles`, `transfers`, `total_bytes`） |
| `read(fd, buf, n)` | — | 文字結果：`crc32=0x... bytes=...` |

#### ③ LED + SW GPIO driver — `crc32-gpio-ctrl.ko`
| 操作 | inputs | outputs |
| :--- | :--- | :--- |
| `read("/dev/crc32_gpio", ...)` | 阻塞等待中斷（GIC 61） | `"btn=N count=M\n"`（N = 1/2/3） |
| `write("/dev/crc32_gpio", mode, ...)` | `"0"` / `"1"` / `"2"` | 控制 `axi_gpio_1`（熄滅 / 恆亮 / `HZ/4` 閃爍） |

---

## 6. 設計（Design）

### 6.1 四態有限狀態機（FSM）

採 Moore 機表示法（LED 輸出由狀態決定）；CRC32 計算與基準檔讀寫以轉移條件／動作標註於邊上。

<img width="1404" height="1464" alt="Design_FSM圖" src="https://github.com/user-attachments/assets/3720c558-ddf5-42c4-bd41-fe1f6451e36c" />

### 6.2 Block Design 連接（Vivado）

```mermaid
flowchart LR
  subgraph PS[processing_system7_0]
    GP0[M_AXI_GP0 AXI3]
    HP0[S_AXI_HP0 32-bit AXI3]
    F2P[IRQ_F2P 1:0]
    DDR[(DDR)]
  end
  IC[ps7_0_axi_periph]
  G0[axi_gpio_0<br/>3 buttons]
  G1[axi_gpio_1<br/>status LED]
  DMA[axi_dma_0<br/>MM2S only]
  CRC[crc32_axis_0]
  CC[xlconcat_0]
  GP0 --> IC
  IC --> G0
  IC --> G1
  IC -- S_AXI_LITE --> DMA
  IC -- s_axi --> CRC
  DMA -- M_AXI_MM2S --> HP0
  HP0 --- DDR
  DMA -- M_AXIS_MM2S --> CRC
  G0 -- ip2intc_irpt --> CC
  CRC -- irq --> CC
  CC -- In0, In1 --> F2P
```

### 6.3 CRC32 IP 架構、狀態與時序

```mermaid
flowchart LR
  AXIS[s_axis<br/>tdata 32 / tkeep 4 / tlast] --> CORE[crc32_core<br/>4 bytes 組合邏輯]
  STATE[(crc_state<br/>32-bit)] --> CORE
  CORE -->|每個 beat 更新| STATE
  STATE -->|~state| RES[CRC_RESULT]
  AXIS -->|tlast| DONE[DONE → irq]
  AXIL[s_axi 暫存器] -->|CLEAR| STATE
```

```mermaid
stateDiagram-v2
  [*] --> IDLE: reset / CLEAR
  IDLE --> IN_PKT: beat, TLAST=0
  IDLE --> DONE: beat, TLAST=1
  IN_PKT --> IN_PKT: beat, TLAST=0
  IN_PKT --> DONE: beat, TLAST=1 / irq
  DONE --> IDLE: STATUS 寫 1（W1C）
  DONE --> IN_PKT: 下一次 DMA 的 beat
```

IP 的 `s_axis_tready` 恆為 1，每個 `TVALID=1` 的 clock 上升緣收一拍（little-endian，`TDATA[7:0]` 為第一個 byte）：

| Clock | TDATA | TKEEP | TLAST | 處理的 bytes | `crc_state`（上升緣後） | `CRC_RESULT`（`= ~state`） |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| CLEAR 後 | — | — | — | — | `0xFFFFFFFF` | `0x00000000` |
| 1 | `0x34333231` | `1111` | `0` | `"1234"` | `0x641C1F5C` | `0x9BE3E0A3` |
| 2 | `0x38373635` | `1111` | `0` | `"5678"` | `0x651F2550` | `0x9AE0DAAF` |
| 3 | `0xXXXXXX39`（高 3 bytes 為無效資料） | `0001` | `1` | `"9"` | `0x340BC6D9` | **`0xCBF43926`** ✅ |
| 4 | — | — | — | — | 不變 | `DONE = 1`，`irq = 1` |

### 6.4 Driver 流程（`crc32pl.ko` Ping-Pong 雙緩衝）

```mermaid
sequenceDiagram
  participant App as crc32-guard-fsm-pl
  participant Drv as crc32pl.ko
  participant DMA as axi_dma_0
  participant CRC as crc32_axis_0
  App->>Drv: ioctl(CLEAR)
  Drv->>CRC: CTRL = IRQ_EN | CLEAR
  App->>Drv: write(data, 50 MB)
  loop 每 1 MB
    Drv->>Drv: copy_from_user → buf[cur]（同時上一段還在 DMA）
    Drv->>Drv: 等上一段的中斷
    Drv->>DMA: SA = buf[cur]，LENGTH = n（開始傳輸）
    DMA->>CRC: AXI4-Stream，最後一拍 TLAST
    CRC-->>Drv: irq（GIC 62, DONE）→ W1C
  end
  App->>Drv: ioctl(GET)
  Drv-->>App: crc、bytes、hw_cycles
```

### 6.5 軟硬體分工與設計取捨

| 設計選擇 | 原因 |
| :--- | :--- |
| AXI DMA + AXI4-Stream（不自寫 AXI Master） | CRC 為循序串流運算，DMA 處理 burst 與 4KB 邊界，自製 IP 只需處理串流，易於驗證 |
| 每 clock 4 bytes | 與 32-bit 資料寬度對齊，IP 不會成為瓶頸（實測達理論值） |
| CRC 跨傳輸累積、`CLEAR` 才重設 | 大檔案可切段傳輸，不需一次配置 50 MB 連續記憶體 |
| driver `2 × 1 MB` ping-pong | 一塊在 DMA 傳輸時，CPU 同時將下一段複製到另一塊（50 MB 端到端僅比純硬體多 1.3%） |
| 開機自我測試 + 自動退回 PS | PL 異常或未載入時，系統仍可運作 |

---

## 7. 程式碼結構（Code）

```text
.
├── README.md
├── hw/
│   ├── rtl/
│   │   ├── crc32_axis_top.v         # AXI4-Stream + AXI4-Lite + irq（自製 IP 頂層）
│   │   └── crc32_core.v             # 4 bytes/clock CRC32 組合邏輯
│   ├── tb/
│   │   ├── tb_crc32.v               # testbench（模擬 AXI DMA MM2S）
│   │   └── run_sim.py               # 自動回歸測試（對照 zlib.crc32）
│   └── vivado/
│       ├── package_ip.tcl           # 打包 IP：ego:user:crc32_axis:1.0
│       └── add_crc32_pl.tcl         # BD 加入 DMA + CRC IP 並接線
├── recipes-modules/
│   ├── crc32-gpio-ctrl/             # 按鍵中斷與 LED 控制驅動（PS/PL 共用）
│   └── crc32pl/                     # PL CRC32 與 DMA 驅動（crc32_pl.c / crc32_pl_ioctl.h
├── recipes-apps/
│   ├── crc32-guard-fsm/             # PS 版四態 FSM（IEEE 802.3 CRC-32 軟體實作）
│   ├── crc32-guard-fsm-pl/          # PL 版四態 FSM（支援 pl / sw / both）
│   ├── crc32bench/                  # 純 CRC 效能基準量測程式（crc32bench.c / pl_crc32.h）
│   └── pl_test.sh                   # 板端整合測試腳本
└── petalinux/
    └── system-user.dtsi             # Device Tree（含按鈕/LED、DMA、CRC32、USB0 host）
```

---

## 8. 驗證（Verification）

### 8.1 RTL 模擬（19/19 PASS）
使用 Icarus Verilog（`hw/tb/run_sim.py`），模擬 DMA 的 `TLAST` / `TKEEP` / 隨機 `TVALID` 空檔，結果與 Python `zlib.crc32` 比對全數通過（含 mutation test）。

| 測試項目 | 期待結果（zlib） | 實測結果（RTL） |
| :--- | :---: | :---: |
| `check_123456789`（9 bytes） | `0xCBF43926` | `0xCBF43926` ✅ |
| `empty`（0 byte） | `0x00000000` | `0x00000000` ✅ |
| `len1 / 2 / 3 / 5 / 7`（TKEEP 邊界） | 與 zlib 一致 | 全數相同 ✅ |
| `chunks_4K_x1K` / `chunks_odd_333` / `chunks_64K_x4K` | 跨多段 DMA 累積一致 | 全數相同 ✅ |
| `midclear`（中途 CLEAR） | `0xE9DBAD83` | `0xE9DBAD83` ✅ |

### 8.2 上板整合驗證（期待 vs. 量測）

| 測試項目 | 期待結果 | 實測結果 |
| :--- | :--- | :--- |
| driver 載入 | `CRC32 PL ready: /dev/crc32pl, ... chunk 1024 KB x2` | `CRC32 PL ready: /dev/crc32pl, crc 0x43c00000, irq 46, chunk 1024 KB x2` ✅ |
| 中斷計數 | `GIC 62`，每次 DMA 傳輸 +1 | `46: 171 GIC-0 62 Level crc32pl` ✅ |
| 標準檢查值（`crc32bench -t`） | SW、PL 皆為 `0xCBF43926` | SW、PL 皆為 `0xCBF43926` ✅ |
| 1KB / 1MB / 50MB CRC | `0x4AC297AA` / `0xE6568D53` / `0xDD92ABBE` | 三者皆相符，PL = PS ✅ |
| USB host & Ethernet | 出現 `/dev/sda1`、`eth0 link up` | `sda: sda1`（vfat）、`1000/Full` ✅ |
| `INIT -> SAFE`（按按鈕 1） | 建立基準，LED 恆亮 | `INIT -> SAFE`，LED 恆亮 ✅ |
| 雙機讀取（`SAFE`） | PC A/B 讀檔後按按鈕 1，維持 `SAFE` | 維持 `SAFE`，LED 恆亮 ✅ |
| 遠端竄改（`SAFE -> ALARM`） | PC B 經 Samba 修改檔案，按按鈕 1 觸發 `Mismatch!`、LED 閃爍 | `SAFE -> ALARM`，LED 閃爍 ✅ |
| 解除警報（`ALARM -> UNTRUSTED`） | 按按鈕 2，LED 熄滅且保留舊基準 | `ALARM -> UNTRUSTED`，LED 熄滅 ✅ |
| 更新基準（`ALARM -> SAFE`） | 按按鈕 3，覆寫新基準並回 `SAFE`（LED 恆亮） | `ALARM -> SAFE`，LED 恆亮 ✅ |

---

## 9. 效能分析（1KB / 1MB / 50MB）

針對 **PS IEEE 802.3 CRC-32 軟體實作** 與 **PL IEEE 802.3 CRC-32 硬體加速 IP** 進行對照。

* **量測平台**：EGO-XZ7（Zynq-7020），`FCLK_CLK0 = 50 MHz`（4 bytes/clock 理論上限 200 MB/s）
* **量測定義**：
  * `PS CalcTime`：CPU 進行 CRC-32 軟體運算的時間（不含讀檔）
  * `PL HwTime`：IP 真正運算時間 = `CYCLE_CNT ÷ 50 MHz`；運算加速 = `PS CalcTime ÷ PL HwTime`
  * `TotalTime`：含開檔、讀檔；冷讀取 = PS、PL 各自先清 page cache，從 USB 讀；暖快取 = 資料已在記憶體
  * `CPU`：`CLOCK_PROCESS_CPUTIME_ID ÷ CLOCK_MONOTONIC`（PL 等中斷時睡眠，不計入 CPU 時間）；`CPU 下降 = PS CPU − PL CPU`

### 9.1 USB 隨身碟實測（`pl_test.sh bench 5`，每組 5 次平均）

| 檔案 | 讀取 | PS CalcTime (ms) | PL HwTime (ms) | 運算加速 (x) | PL 送資料 (ms) | PS TotalTime (ms) | PL TotalTime (ms) | Total 加速 (x) | PS CPU | PL CPU | CPU 下降 | CRC32 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 KB | 冷讀取 | 0.020 | 0.005 | 4.00 | 0.075 | 3.103 | 4.641 | 0.67 | 0.25 | 0.27 | -0.02 | `0x4AC297AA` |
| 1 KB | 暖快取 | 0.019 | 0.005 | 3.80 | 0.073 | 0.133 | 0.565 | 0.24 | 1.00 | 0.95 | +0.05 | `0x4AC297AA` |
| 1 MB | 冷讀取 | 16.508 | 5.243 | 3.15 | 6.846 | 62.710 | 53.704 | 1.17 | 0.39 | 0.19 | +0.20 | `0xE6568D53` |
| 1 MB | 暖快取 | 16.679 | 5.243 | 3.18 | 6.841 | 21.543 | 12.671 | 1.70 | 1.00 | 0.59 | +0.41 | `0xE6568D53` |
| 50 MB | 冷讀取 | 840.868 | 262.144 | 3.21 | 106.053 | 2846.218 | 2279.060 | 1.25 | 0.40 | 0.17 | +0.23 | `0xDD92ABBE` |
| 50 MB | 暖快取 | 824.849 | 262.144 | 3.15 | 111.929 | 970.320 | 271.150 | **3.58** | 1.00 | 0.88 | +0.12 | `0xDD92ABBE` |

- **1 KB 現象**：開裝置、清除、DMA 啟動與等中斷等固定開銷約 `0.4 ms`，遠大於 `0.005 ms` 的硬體運算時間，因此小檔 PL 端到端反而較慢。
- **50 MB 瓶頸**：冷讀取約 2 秒花在 USB 2.0 實體讀取（約 25 MB/s），主要瓶頸在儲存 I/O；暖快取下 PL 端到端加速達 **3.58x**。
- **PL 送資料說明**：`write()` / `ioctl()` 放入 DMA 緩衝區後即可返回，可能與後續讀檔／運算重疊，不等於純硬體計算時間。

### 9.2 RAM 對照組（`/mnt/usb` 在 RAM，無 USB 瓶頸）

| 檔案 | 讀取 | PS CalcTime (ms) | PL HwTime (ms) | 運算加速 (x) | PS TotalTime (ms) | PL TotalTime (ms) | Total 加速 (x) | PS CPU | PL CPU |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 KB | 冷 | 0.019 | 0.005 | 3.80 | 0.137 | 0.542 | 0.25 | 1.00 | 1.00 |
| 1 KB | 暖 | 0.020 | 0.005 | 4.00 | 0.135 | 0.563 | 0.24 | 1.00 | 0.96 |
| 1 MB | 冷 | 16.656 | 5.243 | 3.18 | 21.968 | 12.982 | 1.69 | 1.00 | 0.60 |
| 1 MB | 暖 | 16.681 | 5.243 | 3.18 | 21.784 | 12.801 | 1.70 | 1.00 | 0.59 |
| 50 MB | 冷 | 830.887 | 262.144 | 3.17 | 997.191 | 271.759 | **3.67** | 1.00 | 0.89 |
| 50 MB | 暖 | 830.907 | 262.144 | 3.17 | 986.795 | 271.518 | **3.63** | 1.00 | 0.89 |

### 9.3 純 CRC 基準（`crc32bench -f 50`，1KB/1MB 各 10 次、50MB 3 次平均）

| 檔案 | 大小 (bytes) | SW 時間 (ms) | SW MB/s | SW CPU | PL 端到端 (ms) | PL MB/s | PL CPU | PL 純硬體 (ms) | 理論硬體 (ms) | Speed-up (x) | CRC32 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 KB | 1,024 | 0.015 | 68.27 | 0.98 | 0.028 | 36.57 | 0.75 | 0.005 | 0.00512 | 0.54 | `0x4AC297AA` |
| 1 MB | 1,048,576 | 15.813 | 66.31 | 1.00 | 6.666 | 157.30 | 0.21 | 5.243 | 5.24288 | 2.37 | `0xE6568D53` |
| 50 MB | 52,428,800 | 790.166 | 66.35 | 1.00 | 265.506 | 197.47 | 0.28 | 262.144 | 262.144 | **2.98** | `0xDD92ABBE` |

---

## 10. 硬體備註

- 晶片：XC7Z020-CLG484-1；記憶體：DDR3 1GB（32 位元）。
- 網路：Marvell 88E1518 PHY（RGMII）。
- USB：USB3320C ULPI PHY + GL850A USB hub（4 埠共用同一條 USB 2.0 匯流排）。
- 目前設計之 PL 時脈（`FCLK_CLK0`）為 50 MHz。
