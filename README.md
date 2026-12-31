# Sobel 邊緣偵測加速器（EGO-XZ7 / Zynq XC7Z020）

> **文件狀態：設計階段文件（v2）。**
> - 標示 ✅ 的是已確認的決定；⚠️ 是草案，實作時可能調整。
> - **尚未做 RTL 合成、尚未上板。** 所有「驗證」「PPA」欄位若為「尚未執行」，表示沒有任何結果數字；有數字之處會註明是**模擬**、**理論推算**或**板上實測**。

---

## 1. Specifications（規格）

### 1.1 功能

將一張 8 位元灰階影像存放於 DDR，由 PL 端加速器以 **AXI Master** 自行讀取，做 Sobel 邊緣偵測後，以 AXI Master 寫回 DDR。CPU 透過 **AXI4-Lite Slave** 暫存器設定與啟動，完成時以**中斷**通知，由 Linux 驅動程式處理。

| 項目 | 規格 | 狀態 |
|---|---|---|
| 輸入 | 8 位元灰階（0~255），每像素 1 byte，列優先（row-major）連續存放 | ✅ |
| 運算 | 3×3 Sobel，Gx、Gy 兩方向 | ✅ |
| 合併方式 | `\|Gx\| + \|Gy\|`（近似，不做開根號） | ✅ |
| 超出範圍 | 結果大於 255 時**飽和**為 255 | ✅ |
| 邊界像素 | 最外一圈不運算，輸出填 0；輸入輸出同尺寸 | ✅ |
| 影像大小 | 預設 64×64，寬高由暫存器設定 | ✅ |
| 存取策略 | 使用 line buffer，每個輸入像素只讀 DDR 一次 | ✅ |
| 完成通知 | 中斷（沿用 HW4 的 INT_STATUS / INT_ENABLE 機制） | ✅ |

**Sobel 係數：**

```
Gx:  -1  0 +1      Gy:  -1 -2 -1
     -2  0 +2            0  0  0
     -1  0 +1           +1 +2 +1
```

**手算範例（與測試 T1 對應）：** 3×3 視窗

```
10 10 90
10 10 90
10 10 90
```

- Gx = 第 1 列 80 + 第 2 列 160 + 第 3 列 80 = **320**（左欄全 10、右欄全 90，差異大）
- Gy = 上排 (−10−20−90) + 中排 0 + 下排 (10+20+90) = −120 + 0 + 120 = **0**（上下對稱，無差異）
- 邊緣強度 = |320| + |0| = 320，大於 255，飽和後為 **255**

（此為手算，將於測試 T1 以 golden model 核對。）

### 1.2 介面

**AXI4-Lite Slave（CPU → 加速器）：** 32 位元資料。暫存器偏移如下（⚠️ 草案）。

| 偏移 | 名稱 | 存取 | 說明 |
|---|---|---|---|
| 0x00 | CTRL | R/W | bit0 = START（寫 1 啟動） |
| 0x04 | STATUS | R | bit0 = BUSY，bit1 = DONE |
| 0x08 | INT_STATUS | R/W1C | bit0 = 完成中斷旗標，寫 1 清除 |
| 0x0C | INT_ENABLE | R/W | bit0 = 允許完成中斷 |
| 0x10 | SRC_ADDR | R/W | 輸入影像起始實體位址 |
| 0x14 | DST_ADDR | R/W | 輸出影像起始實體位址 |
| 0x18 | SIZE | R/W | [15:0] = WIDTH，[31:16] = HEIGHT |
| 0x1C | RD_COUNT | R | 本次處理的 DDR 讀取次數（供 PPA 的 memory #access） |
| 0x20 | WR_COUNT | R | 本次處理的 DDR 寫入次數 |

**AXI4 Master（加速器 → DDR，經 PS 的 `S_AXI_HP0`）：** 讀取通道（AR、R）與寫入通道（AW、W、B）。

⚠️ **設計決定：** 本版每次傳輸 1 個像素（單筆傳輸，不使用 burst、不把 4 個像素打包成一個 32 位元字）。優點是控制最簡單，memory #access 與像素數一一對應；缺點是匯流排利用率低（見 1.5）。

**中斷：** 1 條中斷線，接 PS 的 `IRQ_F2P`。

### 1.3 效能目標

以下為**設計目標與理論推算，不是量測值**。

| 項目 | 目標 / 推算 |
|---|---|
| DDR 讀取次數（64×64） | 4,096（每個像素讀一次） |
| DDR 寫入次數（64×64） | 4,096（含邊界填 0） |
| 合計 | 8,192 |
| 對照：不用 line buffer（每個輸出讀 9 像素） | 讀 34,596（62×62×9）+ 寫 4,096 = 38,692 |
| 啟動延遲（取得第一個有效 3×3 視窗） | 2 × WIDTH + 3 個像素（64 寬為 131） |
| 實際處理時間、功耗、面積 | **尚未量測**（尚未合成、尚未上板） |

### 1.4 限制

- 僅支援 8 位元灰階。
- WIDTH 上限受 line buffer 深度限制（預設 64）；WIDTH、HEIGHT 皆須 ≥ 3。
- **SRC 與 DST 區域不可重疊**（不支援原地處理，否則尚未讀取的像素會被覆寫）。
- 邊界一圈固定輸出 0，不是真實邊緣值。
- `|Gx|+|Gy|` 為近似，與精確的 √(Gx²+Gy²) 有誤差。
- 飽和處理會讓強邊緣的強弱差異被壓平。
- 每次傳輸 1 個像素，匯流排利用率低（32 位元匯流排只用 8 位元）。

---

## 2. Analysis（分析／拆解）

### 2.1 問題拆解

Sobel 對每個像素要看它周圍 3×3 共 9 格。若每算一個輸出就向 DDR 讀 9 個像素，則同一個像素會被讀約 9 次，記憶體存取過多。因此：

1. 像素以**串流**方式一次進來 1 個，只向 DDR 讀 1 次。
2. 用 **line buffer** 記住最近兩列，與目前進來的像素組成 3×3 視窗。
3. 視窗湊滿後（有效）才做 Sobel 運算。
4. 結果依光柵順序寫回 DDR；邊界位置寫 0。

line buffer 大小：2 列 × 64 = 128 個像素，加 3×3 視窗約 9 個像素，約 137 像素 × 8 位元 ≈ 1,100 位元；對照整張圖全存需 4,096 × 8 = 32,768 位元。

### 2.2 方塊與輸入輸出

| # | 方塊 | 輸入 | 輸出 | 說明 |
|---|---|---|---|---|
| 1 | **Slave 暫存器** | AXI4-Lite 讀寫（來自 CPU）；done、busy、計數值 | start、src、dst、width、height、irq_en；中斷輸出 `irq` | CPU 的設定與狀態介面 |
| 2 | **Master 讀取** | start、src、width、height | `pixel_in`（8 位元）、`pixel_valid`；AXI AR/R | 依序向 DDR 讀 1 像素 |
| 3 | **Line buffer + 3×3 視窗** | `pixel_in`、`pixel_valid`、width | 9 個像素 `p00…p22`（各 8 位元）、`win_valid` | 湊視窗，`win_valid`=1 才代表 9 格有效 |
| 4 | **Sobel 運算** | 9 個像素、`win_valid` | `edge`（8 位元）、`edge_valid` | 算 Gx、Gy、絕對值相加、飽和 |
| 5 | **Master 寫回** | `edge`、`edge_valid`、dst；邊界位置寫 0 | AXI AW/W/B、`wr_done` | 依光柵順序寫回 |
| 6 | **控制器（FSM）** | start、`wr_done` | busy、done、`irq` 觸發；各方塊的致能與列行計數 | 決定先後順序、判斷邊界 |

---

## 3. Design（設計）

### 3.1 架構圖

```mermaid
flowchart LR
    CPU[CPU / Linux 驅動] -- AXI4-Lite --> REG[1 Slave 暫存器]
    REG -- start,src,dst,size --> FSM[6 控制器 FSM]
    FSM --> RD[2 Master 讀取]
    RD -- AXI AR/R --> DDR[(DDR)]
    RD -- pixel_in, pixel_valid --> LB[3 Line buffer + 3x3 視窗]
    LB -- 9 像素, win_valid --> SOB[4 Sobel 運算]
    SOB -- edge, edge_valid --> WR[5 Master 寫回]
    WR -- AXI AW/W/B --> DDR
    FSM -- busy, done --> REG
    REG -- irq --> GIC[PS 中斷控制器]
```

### 3.2 FSM

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> RUN: START=1
    RUN --> FINISH: 全部像素寫回完成
    RUN --> IDLE: AXI 回應錯誤（⚠️ 錯誤處理待定）
    FINISH --> IDLE: 設 DONE，INT_ENABLE=1 時送出 irq
```

| 狀態 | 行為 | 輸出 |
|---|---|---|
| IDLE | 等 START；STATUS.BUSY=0 | — |
| RUN | 讀取、運算、寫回同時進行（串流）；列行計數器追蹤目前位置，邊界位置寫 0 | BUSY=1 |
| FINISH | 設 DONE=1、設 INT_STATUS.bit0；若 INT_ENABLE=1 則拉起 `irq` | DONE=1 |

### 3.3 流程圖

```mermaid
flowchart TD
    A[CPU 寫 SRC / DST / SIZE / INT_ENABLE] --> B[CPU 寫 CTRL.START=1]
    B --> C[FSM 進入 RUN，BUSY=1]
    C --> D[Master 讀入 1 像素]
    D --> E[Line buffer 更新視窗]
    E --> F{視窗有效且非邊界?}
    F -- 是 --> G[Sobel 運算 + 飽和]
    F -- 否 --> H[輸出 0 / 不運算]
    G --> I[Master 寫回 1 像素]
    H --> I
    I --> J{全部完成?}
    J -- 否 --> D
    J -- 是 --> K[DONE=1，INT_STATUS=1，irq]
    K --> L[CPU 的 ISR 清 INT_STATUS，驅動喚醒應用程式]
```

⚠️ 邊界位置的輸出與像素輸入存在一個固定的延遲關係（輸出落後輸入約 WIDTH+1 個像素），詳細時序留待 RTL 實作時確認。

### 3.4 APIs

**驅動程式（Linux）：** 沿用 HW4 的 platform driver + 字元裝置架構。⚠️ 以下為設計，**尚未實作**。

**API 1：`sobel_run`**

| 項目 | 內容 |
|---|---|
| 輸入 | `src_phys`：輸入影像實體位址；`dst_phys`：輸出影像實體位址；`width`、`height`：影像大小 |
| 輸出 | 回傳 0 表示成功，負值為錯誤碼；輸出影像寫在 `dst_phys` |
| 參數限制 | 3 ≤ width ≤ 64；height ≥ 3；src、dst 區域不重疊 |
| 方法 | ① 檢查參數 ② 寫 SRC_ADDR、DST_ADDR、SIZE ③ 設 INT_ENABLE=1 ④ 寫 CTRL.START=1 ⑤ 睡眠等待完成中斷（`wait_event_interruptible`）⑥ ISR 清 INT_STATUS 並喚醒 ⑦ 回傳 |
| 使用案例 | 輸入：8×8 影像，中間有一條垂直亮暗交界；期待輸出：交界兩側像素為高值、平坦區為 0、邊界一圈為 0（具體數值以 golden model 為準） |

**API 2：`sobel_get_counts`**

| 項目 | 內容 |
|---|---|
| 輸入 | 無 |
| 輸出 | `rd_count`、`wr_count`（讀自 RD_COUNT、WR_COUNT） |
| 方法 | 讀兩個計數暫存器並回傳 |
| 使用案例 | 64×64 處理後，期待兩者皆為 4,096 |

**DMA 緩衝區：** 驅動以 `dma_alloc_coherent` 配置連續記憶體，取得實體位址傳給加速器；使用 coherent 配置可避開 cache 一致性問題（⚠️ 實作時確認）。

---

## 4. Code（程式碼）

| 檔案 | 內容 | 狀態 |
|---|---|---|
| `sobel_core.vhd` | Line buffer、3×3 視窗、Sobel 運算、飽和（行為層級；**僅模擬，尚未合成**） | ✅ 已完成，已模擬 |
| `tb_sobel.vhd` | testbench：讀入影像檔、餵給核心、記錄輸出 | ✅ 已完成 |
| `run_tests.py` | 獨立的 Python golden model、產生測試圖、呼叫 GHDL、逐像素比對 | ✅ 已完成 |
| `sobel_axi_slave.vhd` | AXI4-Lite Slave 與暫存器 | 尚未撰寫 |
| `sobel_axi_master.vhd` | AXI Master 讀寫 | 尚未撰寫 |
| `sobel_ctrl.vhd` | FSM | 尚未撰寫 |
| `sobel.c`（驅動） | platform driver、`sobel_run`、中斷 | 尚未撰寫 |
| `sobelapp.c`（應用程式） | 呼叫驅動並與軟體結果比對 | 尚未撰寫 |
| Block Design | PS + 加速器 + Interconnect | 尚未建立 |

---

## 5. Verification（驗證）

以 C（或 Python）寫一份**軟體參考模型（golden model）**，對同一份輸入算出期待輸出，與硬體輸出逐像素比對。

| 編號 | 測試 | 期待 |
|---|---|---|
| T1 | 8×8 手算影像 | 與手算及 golden model 一致 |
| T2 | 全平坦影像（每格同值） | 內部像素全為 0 |
| T3 | 垂直邊緣（左暗右亮） | 邊緣兩側出現高值 |
| T4 | 水平邊緣（上暗下亮） | 同上，驗證 Gy 路徑 |
| T5 | 64×64 合成圖形（方塊、圓） | 與 golden model 逐像素一致 |
| T6 | RD_COUNT、WR_COUNT | 64×64 時皆為 4,096 |
| T7 | 真實照片（縮為 64×64 灰階） | 與 golden model 一致；用於展示 |

### 5.1 結果（**全部為 GHDL 模擬，不是上板，也不是合成後模擬**）

**模擬範圍：只有 `sobel_core`（line buffer + 視窗 + Sobel + 飽和）。** AXI Slave、AXI Master、FSM、驅動程式都**還沒寫、還沒驗證**。

環境：GHDL 4.1.0，VHDL-2008。golden model 為獨立的 Python 實作（`run_tests.py`），與 VHDL 分開撰寫，逐像素比對。

| 編號 | 測試 | 影像 | 期待 vs 實際（內部像素數） | 不一致數 | 結果 |
|---|---|---|---|---|---|
| T1 | 手算驗證 | 8×8，垂直交界 10/90 | 36 vs 36；邊緣處為 255、平坦處為 0（與 §1.1 手算相符） | 0 | **PASS（模擬）** |
| T2 | 全平坦 | 8×8，每格 100 | 36 vs 36；全為 0 | 0 | **PASS（模擬）** |
| T3 | 垂直邊緣 | 16×16 | 196 vs 196 | 0 | **PASS（模擬）** |
| T4 | 水平邊緣（驗證 Gy 路徑） | 16×16 | 196 vs 196 | 0 | **PASS（模擬）** |
| T5 | 合成圖形（方塊、圓） | 64×64 | 3,844 vs 3,844 | 0 | **PASS（模擬）** |
| T8 | 隨機影像（補強覆蓋） | 64×64 | 3,844 vs 3,844；123 種不同輸出值 | 0 | **PASS（模擬）** |
| T6 | 讀取次數 | 64×64 | 餵入 4,096 像素，與 4,096 相符；**寫入次數尚未驗證**（寫回方塊還沒寫） | — | **部分完成（僅讀取側）** |
| T7 | 真實照片 | — | — | — | **尚未執行** |

**啟動延遲（模擬量得）：** 第一個有效輸出出現在第 **131** 個輸入像素之後（64 寬），與 §1.3 的 `2 × WIDTH + 3` 相符；8 寬為 19、16 寬為 35，亦相符。

**測試有效性檢查：** 故意改壞 RTL（把 Gy 的中間權重 2 改成 1；把飽和改成溢位繞回），測試皆回報 FAIL，還原後恢復 PASS，顯示測試能抓到錯誤。

**已知限制：** T5 的合成圖只有 4 種輸出值，中間強度的覆蓋主要靠 T8（隨機圖，約 75% 像素飽和為 255）；尚未對照真實照片；尚未做合成後（post-synthesis）或時序模擬。

---

## 6. PPA

| 項目 | 結果 |
|---|---|
| Power | 尚未合成，無數據 |
| Performance | 僅有 §1.3 的理論推算，無量測 |
| Area | 僅有 §2.1 的 line buffer 位元數推算，無合成報告 |
| Memory #access | 理論推算：8,192（有 line buffer）vs 38,692（無）；待 T6 驗證 |
