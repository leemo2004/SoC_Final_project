# Sobel 邊緣偵測加速器（EGO-XZ7 / Zynq XC7Z020）

> **文件狀態：設計階段文件（v5）。** 結構依課堂白板：規格需求 → Breakdown → 設計 → 程式 → 驗收。
> - ✅ 已確認的決定；⚠️ 草案，實作時可能調整。
> - **尚未做 RTL 合成、尚未上板。** 凡有數字之處皆註明是**模擬**、**理論推算**或**板上實測**；標「尚未」者沒有任何結果。
> - **目前只有「核心運算」（F4 + F5）有 GHDL 模擬結果**（§5）；AXI 介面、FSM、驅動、應用程式尚未實作。
> - **編號規則：** §2 的樹狀拆解給每個方塊一個編號（A1、C3、F4…）。§3 的架構圖、流程圖、API 以及 §4 的程式清單，**全部使用同一套編號**，見 §3.7 對應表。

---

## 1. 規格需求（功能、介面、效能、驗收計畫、限制）

### 1.1 功能

將一張 8 位元灰階影像存放於 DDR，由 PL 端加速器以 **AXI Master** 自行讀取，做 Sobel 邊緣偵測後，以 AXI Master 寫回 DDR。CPU 透過 **AXI4-Lite Slave** 暫存器設定與啟動，完成時以**中斷**通知，由 Linux 驅動程式處理，應用程式取得結果。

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

**手算範例（對應測試 T1）：** 3×3 視窗

```
10 10 90
10 10 90
10 10 90
```

- Gx = 第 1 列 80 + 第 2 列 160 + 第 3 列 80 = **320**（左欄全 10、右欄全 90，差異大）
- Gy = 上排 (−10−20−90) + 中排 0 + 下排 (10+20+90) = −120 + 0 + 120 = **0**（上下對稱，無差異）
- 邊緣強度 = |320| + |0| = 320，大於 255，飽和後為 **255**

### 1.2 介面

#### 1.2.1 硬體介面

**AXI4-Lite Slave（CPU → 加速器 F1）：** 32 位元資料。暫存器偏移如下（⚠️ 草案）。

| Offset | 名稱 | 存取 | 說明 |
|---|---|---|---|
| 0x00 | CTRL | R/W | bit0 = START（寫 1 啟動）；⚠️ bit1 = NAIVE（選用，見 §1.3：對照模式，每個輸出重讀 9 像素） |
| 0x04 | STATUS | R | bit0 = BUSY，bit1 = DONE |
| 0x08 | INT_STATUS | R/W1C | bit0 = 完成中斷旗標，寫 1 清除 |
| 0x0C | INT_ENABLE | R/W | bit0 = 允許完成中斷 |
| 0x10 | SRC_ADDR | R/W | 輸入影像起始實體位址 |
| 0x14 | DST_ADDR | R/W | 輸出影像起始實體位址 |
| 0x18 | SIZE | R/W | [15:0] = WIDTH，[31:16] = HEIGHT |
| 0x1C | RD_COUNT | R | 本次處理的 DDR 讀取次數（每完成一次 AXI 讀取握手加 1） |
| 0x20 | WR_COUNT | R | 本次處理的 DDR 寫入次數（每完成一次 AXI 寫入回應加 1） |

**AXI4 Master（加速器 F3、F6 → DDR，經 PS 的 `S_AXI_HP0`）：** 讀取通道（AR、R）與寫入通道（AW、W、B）。

⚠️ **設計決定：** 本版每次傳輸 1 個像素（單筆傳輸，不使用 burst、不把 4 個像素打包成一個 32 位元字）。優點是控制最簡單，memory #access 與像素數一一對應；缺點是匯流排利用率低（見 1.5）。

**中斷：** 1 條中斷線，接 PS 的 `IRQ_F2P`。

#### 1.2.2 軟體介面

| 層 | 介面 | 說明 |
|---|---|---|
| 驅動 C3 ↔ 硬體 F1 | 讀寫上表暫存器；接收中斷 | 沿用 HW4 的 platform driver 架構 |
| 應用程式 D1 ↔ 驅動 C3 | 字元裝置 `/dev/sobel`，提供 `sobel_run`、`sobel_get_counts`（詳見 §3.6） | ⚠️ 尚未實作 |

### 1.3 效能

以下為**設計目標與理論推算，不是量測值**。

| 項目 | 目標 / 推算 |
|---|---|
| DDR 讀取次數（64×64） | 4,096（每個像素讀一次） |
| DDR 寫入次數（64×64） | 4,096（含邊界填 0） |
| 合計 | 8,192 |
| 對照：不用 line buffer（每個輸出讀 9 像素） | 讀 34,596（62×62×9）+ 寫 4,096 = 38,692 |
| 啟動延遲（取得第一個有效 3×3 視窗） | 2 × WIDTH + 3 個像素（64 寬為 131）；**已由模擬驗證**（§5） |
| 實際處理時間、功耗、面積 | **尚未量測**（尚未合成、尚未上板） |

**如何用數據證明「省了讀取次數」：** 硬體內有 `RD_COUNT`、`WR_COUNT` 兩個計數器，Master 每完成一次 DDR 傳輸握手就加 1，處理完後由 CPU 讀出。只有一版的計數器只會顯示 4,096，無法證明有省，所以規劃 ⚠️ **對照模式（CTRL.bit1 = NAIVE）**：同一個 IP 在此模式下改為「每個輸出重新讀 9 個像素」，兩種模式各量一次計數器，預期分別為 34,596 與 4,096（**尚未實作、尚未量測**）。寫入次數不論哪種模式都是 4,096；若要降低，需改為多像素打包寫入（列為未來改進）。

### 1.4 驗收計畫

以 C（或 Python）寫一份**軟體參考模型（golden model）**，對同一份輸入算出期待輸出，與硬體輸出逐像素比對。判定標準：**不一致像素數為 0**。

| 編號 | 測試 | 期待 | 驗收環境 |
|---|---|---|---|
| T1 | 8×8 手算影像 | 與手算及 golden model 一致 | 模擬 |
| T2 | 全平坦影像（每格同值） | 內部像素全為 0 | 模擬 |
| T3 | 垂直邊緣（左暗右亮） | 邊緣兩側出現高值 | 模擬 |
| T4 | 水平邊緣（上暗下亮） | 同上，驗證 Gy 路徑 | 模擬 |
| T5 | 64×64 合成圖形（方塊、圓） | 與 golden model 逐像素一致 | 模擬 |
| T6 | RD_COUNT、WR_COUNT（含 NAIVE 對照） | 64×64 時為 4,096／4,096；NAIVE 模式讀取為 34,596 | 模擬／板上 |
| T7 | 真實照片（縮為 64×64 灰階） | 與 golden model 一致；用於展示 | 板上 |
| T8 | 隨機影像（補強數值覆蓋） | 與 golden model 一致 | 模擬 |

結果見 §5。

### 1.5 限制

- 僅支援 8 位元灰階。
- WIDTH 上限受 line buffer 深度限制（預設 64）；WIDTH、HEIGHT 皆須 ≥ 3。
- **SRC 與 DST 區域不可重疊**（不支援原地處理，否則尚未讀取的像素會被覆寫）。
- 邊界一圈固定輸出 0，不是真實邊緣值。
- `|Gx|+|Gy|` 為近似，與精確的 √(Gx²+Gy²) 有誤差。
- 飽和處理會讓強邊緣的強弱差異被壓平。
- 每次傳輸 1 個像素，匯流排利用率低（32 位元匯流排只用 8 位元）。

---

## 2. Breakdown（拆解）

整個系統拆成 **6 個大類（A～F）**，每類再拆成具體的檔案或 IP（葉節點）。後面所有圖表使用同一套編號。

```mermaid
flowchart TD
    ROOT["Sobel 邊緣偵測加速器系統<br/>EGO-XZ7 + Linux"]
    ROOT --> A["A 影像資料與結果<br/>外部"]
    ROOT --> B["B PC 工具<br/>離線"]
    ROOT --> C["C Linux 核心與開機<br/>PS"]
    ROOT --> D["D 應用程式<br/>使用者空間"]
    ROOT --> E["E system_wrapper<br/>Block Design（PL）"]
    ROOT --> F["F sobel_ip<br/>RTL"]

    A --> A1["A1 測試影像<br/>64×64 灰階"]
    A --> A2["A2 結果檢視<br/>序列埠印出 → PC 轉圖"]

    B --> B1["B1 gen_image.py<br/>產生或轉換測試圖"]
    B --> B2["B2 golden model<br/>期待輸出"]
    B --> B3["B3 run_tests.py + GHDL<br/>模擬並比對"]

    C --> C1["C1 PetaLinux 映像<br/>沿用 HW3、HW4"]
    C --> C2["C2 device tree 節點<br/>IP 位址、中斷"]
    C --> C3["C3 sobel.ko 驅動<br/>/dev/sobel、DMA、ISR"]

    D --> D1["D1 sobelapp.c<br/>載入、呼叫、顯示"]
    D --> D2["D2 軟體版 Sobel<br/>CPU 對照"]

    E --> E1["E1 ZYNQ7 PS<br/>CPU、DDR、GP0、HP0、IRQ_F2P"]
    E --> E2["E2 sobel_ip<br/>展開見 F"]
    E --> E3["E3 AXI Interconnect<br/>GP0 控制、HP0 資料"]
    E --> E4["E4 Reset 與時脈"]

    F --> F1["F1 Slave 暫存器"]
    F --> F2["F2 控制器 FSM"]
    F --> F3["F3 Master 讀取"]
    F --> F4["F4 Line buffer + 3×3 視窗"]
    F --> F5["F5 Sobel 運算"]
    F --> F6["F6 Master 寫回"]
```

### 2.1 各方塊的輸入、輸出與狀態

| 編號 | 方塊 | 輸入 | 輸出 | 實作狀態 |
|---|---|---|---|---|
| A1 | 測試影像 | — | 64×64 灰階陣列（程式產生的圖形，或照片轉換） | 尚未 |
| A2 | 結果檢視 | D1 印出的邊緣值 | 可檢視的圖片 | 尚未（⚠️ 做法待定） |
| B1 | gen_image.py | 圖形參數或照片 | 影像檔／C 陣列 | 尚未 |
| B2 | golden model | 影像 | 期待的邊緣輸出 | ✅ 已完成（在 `run_tests.py` 內） |
| B3 | run_tests.py + GHDL | 測試影像、`sobel_core.vhd` | PASS／FAIL、不一致數、啟動延遲 | ✅ 已完成 |
| C1 | PetaLinux 映像 | — | 可開機的 Linux | ✅ 沿用 HW4 做法，專案映像尚未重建 |
| C2 | device tree 節點 | IP 的位址與中斷編號 | 讓驅動找到 IP | 尚未 |
| C3 | sobel.ko 驅動 | D1 的呼叫、F1 的中斷 | 暫存器設定、DMA 緩衝區位址、喚醒 D1 | 尚未 |
| D1 | sobelapp.c | A1 影像 | 比對結果、計數、耗時、邊緣圖輸出 | 尚未 |
| D2 | 軟體版 Sobel | 影像 | 期待輸出（CPU 計算）、CPU 耗時 | 尚未 |
| E1 | ZYNQ7 PS | — | CPU、DDR、AXI 埠、GIC | Xilinx 提供（非自行設計） |
| E2 | sobel_ip | AXI4-Lite、AXI Master | 見 F | 見 F |
| E3 | AXI Interconnect | AXI 控制與資料 | 連接 PS 與 IP | Xilinx 提供（非自行設計） |
| E4 | Reset 與時脈 | — | 重置與時脈訊號 | Xilinx 提供（非自行設計） |
| F1 | Slave 暫存器 | AXI4-Lite 讀寫；busy、done、計數值 | start、src、dst、width、height、irq_en；`irq` | 尚未 |
| F2 | 控制器（FSM） | start、`wr_done`、width、height | busy、done、各方塊致能、列行計數、邊界旗標 | 尚未 |
| F3 | Master 讀取 | start、src、width、height | `pixel_in`、`pixel_valid`；AXI AR/R | 尚未 |
| F4 | Line buffer + 視窗 | `pixel_in`、`pixel_valid`、width | 9 個像素 `p00…p22`、`win_valid` | ✅ 已完成，已模擬（`sobel_core.vhd`） |
| F5 | Sobel 運算 | 9 個像素、`win_valid` | `edge`、`edge_valid` | ✅ 已完成，已模擬（`sobel_core.vhd`） |
| F6 | Master 寫回 | `edge`、`edge_valid`、dst、邊界旗標 | AXI AW/W/B、`wr_done` | 尚未 |

**拆解理由（為什麼要 F4）：** Sobel 對每個像素要看周圍 3×3 共 9 格，若每算一個輸出就向 DDR 讀 9 次，同一像素會被讀約 9 次。因此像素以串流一次進來 1 個，只讀 DDR 1 次，用 line buffer 記住最近兩列湊出視窗。line buffer 約 2 × 64 + 9 = 137 個像素 ≈ 1,100 位元；整張圖全存需 4,096 × 8 = 32,768 位元。

**哪些方塊需要 API：** 有功能、會被呼叫的方塊：**D1、C3、F1～F6，共 8 份**（§3.6）。E1、E3、E4、C1 為 Xilinx 或現成元件，不是自行設計，不寫 API。⚠️ 此範圍待與老師確認。

---

## 3. 設計

### 3.1 軟硬分工

```
┌──────────────── Linux（PS，ARM CPU）────────────────┐
│  D1 應用程式 ──呼叫──▶ C3 驅動程式                    │
└─────────────────────────────────┬────────────────────┘
                                  │ AXI4-Lite（暫存器）／中斷
┌─────────────────────────────────▼────────────────────┐
│  硬體 PL：E2 sobel_ip（F1 ～ F6）                     │
└─────────────────────────────────┬────────────────────┘
                                  │ AXI Master（像素資料）
                                DDR
```

### 3.2 Block Design（E，Vivado）

⚠️ **尚未建立**，規劃內容如下：

| 編號 | 元件 | 用途 |
|---|---|---|
| E1 | ZYNQ7 Processing System | CPU、DDR 控制器、`M_AXI_GP0`、`S_AXI_HP0`、`IRQ_F2P` |
| E2 | sobel_ip | Slave 接 `M_AXI_GP0`；Master 接 `S_AXI_HP0` |
| E3 | AXI Interconnect | 連接 PS 與 IP 的兩條 AXI（控制用、資料用） |
| E4 | Processor System Reset | 提供重置訊號 |

連線：`E1.M_AXI_GP0 → E3 → F1`；`F3、F6 → E3 → E1.S_AXI_HP0 → DDR`；`F1.irq → E1.IRQ_F2P`。

### 3.3 架構圖（Block Diagram）

圖中每個方塊的編號與 §2 一致。

```mermaid
flowchart LR
    A1["A1 測試影像"] --> D1
    subgraph SW["軟體：Linux on PS"]
        D1["D1 應用程式"]
        D2["D2 軟體版 Sobel"]
        C3["C3 驅動程式"]
        D1 --> D2
        D1 --> C3
    end
    D1 --> A2["A2 結果檢視"]

    subgraph PL["硬體 PL：F sobel_ip"]
        F1["F1 Slave 暫存器"]
        F2["F2 控制器 FSM"]
        F3["F3 Master 讀取"]
        F4["F4 Line buffer + 視窗"]
        F5["F5 Sobel 運算"]
        F6["F6 Master 寫回"]
        F1 -->|"start, src, dst, size"| F2
        F2 -->|"busy, done"| F1
        F2 --> F3
        F3 -->|"pixel_in, pixel_valid"| F4
        F4 -->|"9 像素, win_valid"| F5
        F5 -->|"edge, edge_valid"| F6
        F6 -->|"wr_done"| F2
    end

    C3 -->|"AXI4-Lite 讀寫暫存器<br/>經 E3"| F1
    F1 -->|"irq"| E1GIC["E1 PS 內的 GIC"]
    E1GIC --> C3
    E1DDR[("E1 DDR")] -->|"AXI AR/R<br/>經 E3、HP0"| F3
    F6 -->|"AXI AW/W/B<br/>經 E3、HP0"| E1DDR
    D1 -.->|"影像放入 DDR"| E1DDR
```

**三種線：** C3 ↔ F1 為控制（少量資料，CPU 當 Master）；F3、F6 ↔ DDR 為像素資料（大量，本 IP 當 Master，CPU 不經手搬運）；F 內部方塊之間為內部訊號，不是 AXI。

### 3.4 FSM（F2）

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> RUN: START=1
    RUN --> FINISH: 全部像素寫回完成
    RUN --> IDLE: AXI 回應錯誤（⚠️ 錯誤處理待定）
    FINISH --> IDLE: 設 DONE；INT_ENABLE=1 時送出 irq
```

| 狀態 | 行為 | 輸出 |
|---|---|---|
| IDLE | 等 START；STATUS.BUSY=0 | — |
| RUN | 讀取、運算、寫回同時進行（串流）；列行計數器追蹤目前位置，邊界位置寫 0 | BUSY=1 |
| FINISH | 設 DONE=1、設 INT_STATUS.bit0；若 INT_ENABLE=1 則拉起 `irq` | DONE=1 |

### 3.5 流程圖 / AoV

⚠️ 「AoV」的定義待與老師確認；此處以**活動為節點、箭頭表先後相依**的方式呈現，每個活動標示負責的方塊編號。

```mermaid
flowchart TD
    S["A1 取得測試影像"] --> P["D1 把影像放進 DMA 緩衝區（C3 配置）"]
    P --> A["C3 寫 SRC / DST / SIZE / INT_ENABLE 到 F1"]
    A --> B["C3 寫 CTRL.START=1"]
    B --> C["F2 進入 RUN，BUSY=1"]
    C --> D["F3 讀入 1 像素"]
    D --> E["F4 更新視窗"]
    E --> F{"視窗有效且非邊界?"}
    F -- 是 --> G["F5 Sobel 運算 + 飽和"]
    F -- 否 --> H["輸出 0"]
    G --> I["F6 寫回 1 像素"]
    H --> I
    I --> J{"全部完成?"}
    J -- 否 --> D
    J -- 是 --> K["F2 設 DONE=1；F1 發出 irq"]
    K --> L["C3 的 ISR 清 INT_STATUS，喚醒 D1"]
    L --> M["D2 CPU 算期待輸出"]
    M --> N["D1 逐像素比對、讀 RD_COUNT / WR_COUNT"]
    N --> O["D1 輸出結果到 A2"]
```

⚠️ 邊界位置的輸出與像素輸入存在固定延遲關係（輸出落後輸入約 WIDTH+1 個像素），詳細時序留待 RTL 實作時確認。

### 3.6 APIs（每個功能方塊一份，共 8 份）

格式：**in**（輸入）、**out**（輸出）、**param**（可調參數）、**method**（演算法或步驟）、**use case**（使用案例：預期輸入與輸出）。⚠️ 以下皆為設計，**尚未實作**（F4、F5 的核心行為已有模擬結果，見 §5）。

#### D1 應用程式 `sobelapp`

| 項目 | 內容 |
|---|---|
| in | A1 測試影像（8 位元灰階陣列） |
| out | 比對結果（PASS／FAIL 與不一致像素數）、RD_COUNT、WR_COUNT、硬體耗時與軟體耗時、邊緣圖輸出（印出） |
| param | `width`、`height`；測試圖選擇 |
| method | ① 取得影像 ② 呼叫 D2 算期待輸出 ③ 呼叫 C3 的 `sobel_run` ④ 逐像素比對硬體與 D2 輸出 ⑤ 呼叫 `sobel_get_counts` ⑥ 輸出結果 |
| use case | 輸入 64×64 方塊圖；期待：不一致像素數 0，RD_COUNT = WR_COUNT = 4,096 |

#### D2 軟體版 Sobel（D1 內的函式 `sobel_sw`）

| 項目 | 內容 |
|---|---|
| in | 影像、width、height |
| out | 輸出影像（邊界為 0） |
| param | 無（係數固定，飽和上限 255） |
| method | 對 row 1..H−2、col 1..W−2：算 Gx、Gy → `\|Gx\|+\|Gy\|` → 超過 255 取 255；邊界填 0 |
| use case | 輸入第 1 節手算的 3×3 視窗；期待該像素輸出 255 |

#### C3 驅動程式（含兩個函式）

**`sobel_run`**

| 項目 | 內容 |
|---|---|
| in | `src_phys`：輸入影像實體位址；`dst_phys`：輸出影像實體位址 |
| param | `width`、`height`；限制 3 ≤ width ≤ 64、height ≥ 3、src 與 dst 不重疊 |
| out | 回傳 0 成功，負值為錯誤碼；輸出影像寫在 `dst_phys` |
| method | ① 檢查參數 ② 寫 SRC_ADDR、DST_ADDR、SIZE ③ 設 INT_ENABLE=1 ④ 寫 CTRL.START=1 ⑤ 睡眠等待完成中斷（`wait_event_interruptible`）⑥ ISR 清 INT_STATUS 並喚醒 ⑦ 回傳 |
| use case | 輸入 8×8 影像，中間有垂直亮暗交界；期待：交界兩側為高值、平坦區為 0、邊界一圈為 0 |

**`sobel_get_counts`**

| 項目 | 內容 |
|---|---|
| in / param | 無 |
| out | `rd_count`、`wr_count` |
| method | 讀 RD_COUNT、WR_COUNT 兩個暫存器並回傳 |
| use case | 64×64 處理後，期待兩者皆為 4,096 |

**DMA 緩衝區：** 驅動以 `dma_alloc_coherent` 配置連續記憶體並取得實體位址傳給加速器；使用 coherent 配置可避開 CPU cache 與硬體看到不同資料的問題（⚠️ 實作時確認）。

#### F1 Slave 暫存器

| 項目 | 內容 |
|---|---|
| in | AXI4-Lite 讀寫（位址、資料）；F2 的 busy、done；F3、F6 的計數值 |
| out | start、src、dst、width、height、irq_en（給 F2、F3、F6）；`irq` |
| param | 暫存器位址對照（§1.2.1） |
| method | ① 寫入：依位址解碼，更新對應暫存器 ② INT_STATUS 為 W1C：寫 1 的位元被清 0 ③ 讀取：依位址選出暫存器內容回傳 ④ `irq` = INT_STATUS.bit0 且 INT_ENABLE.bit0 |
| use case | 寫 SIZE = 0x0040_0040；期待 width = 64、height = 64 輸出給其他方塊 |

#### F2 控制器（FSM）

| 項目 | 內容 |
|---|---|
| in | start、`wr_done`、width、height |
| out | busy、done；各方塊致能；列行計數；邊界旗標；觸發中斷旗標 |
| param | width、height |
| method | 狀態 IDLE → RUN → FINISH → IDLE（§3.4）；RUN 中以計數器追蹤目前處理位置，判斷是否為邊界 |
| use case | start = 1 後 BUSY = 1；全部 4,096 個像素寫回後 DONE = 1 並發 irq |

#### F3 Master 讀取

| 項目 | 內容 |
|---|---|
| in | 致能、src、width、height |
| out | `pixel_in`（8 位元）、`pixel_valid`；AXI AR 通道；RD_COUNT |
| param | src；⚠️ 選用：NAIVE 模式（每輸出重讀 9 像素） |
| method | 對 i = 0 … W×H−1：① 送出 ARADDR = src + i ② 等 AR 握手完成，RD_COUNT 加 1 ③ 等 R 通道資料 ④ 輸出 `pixel_in` 並拉起 `pixel_valid` |
| use case | src = 0x1000_0000、64×64；期待依序讀 4,096 個位址，RD_COUNT = 4,096 |

#### F4 Line buffer + 3×3 視窗

| 項目 | 內容 |
|---|---|
| in | `pixel_in`、`pixel_valid` |
| out | 9 個像素 `p00…p22`、`win_valid` |
| param | WIDTH（line buffer 深度，預設 64） |
| method | ① 以欄位計數 c 指向兩條 line buffer，取出上一列、上兩列同欄像素 ② 更新兩條 line buffer ③ 視窗左移一欄，新欄放入（上兩列、上一列、目前像素）④ 當列 ≥ 2 且欄 ≥ 2，`win_valid` = 1 |
| use case | 寬 4 的圖：第 11 個像素進來時湊出第一個有效視窗；寬 64：第 131 個（**模擬已驗證**） |

#### F5 Sobel 運算

| 項目 | 內容 |
|---|---|
| in | 9 個像素、`win_valid` |
| out | `edge`（8 位元）、`edge_valid` |
| param | 無（係數固定；飽和上限 255） |
| method | ① Gx = (右欄加權和) − (左欄加權和) ② Gy = (下列加權和) − (上列加權和) ③ 取絕對值相加 ④ 大於 255 則為 255 |
| use case | 視窗 10 10 90 ×3 列；期待 `edge` = 255（**模擬已驗證**） |

#### F6 Master 寫回

| 項目 | 內容 |
|---|---|
| in | `edge`、`edge_valid`、邊界旗標、dst、width、height |
| out | AXI AW、W、B 通道；`wr_done`；WR_COUNT |
| param | dst |
| method | 依光柵順序對每個輸出位置 idx：① 位址 = dst + idx ② 資料 = 邊界位置為 0，否則為 `edge` ③ 送出 AW、W，等 B 回應，WR_COUNT 加 1 ④ 全部 W×H 筆完成後拉起 `wr_done` |
| use case | 64×64；期待寫 4,096 筆（含邊界 252 筆為 0），WR_COUNT = 4,096 |

### 3.7 三張圖的對應表

| 方塊 | §2 Breakdown | §3.3 架構圖 | §3.5 流程圖 | §3.6 API |
|---|---|---|---|---|
| A1 測試影像 | ✔ | ✔ | ✔ | — |
| A2 結果檢視 | ✔ | ✔ | ✔ | — |
| B1～B3 PC 工具 | ✔ | —（離線） | —（離線） | — |
| C1、C2 | ✔ | —（背景環境） | — | — |
| C3 驅動 | ✔ | ✔ | ✔ | ✔ |
| D1 應用程式 | ✔ | ✔ | ✔ | ✔ |
| D2 軟體版 Sobel | ✔ | ✔ | ✔ | ✔ |
| E1 PS（含 GIC、DDR） | ✔ | ✔ | — | — |
| E3 Interconnect | ✔ | ✔（線上標示） | — | — |
| E4 Reset 與時脈 | ✔ | — | — | — |
| F1～F6 | ✔ | ✔ | ✔ | ✔ |

---

## 4. 程式

| 檔案 | 對應方塊 | 內容 | 狀態 |
|---|---|---|---|
| `sobel_core.vhd` | F4 + F5 | Line buffer、3×3 視窗、Sobel 運算、飽和（行為層級；**僅模擬，尚未合成**） | ✅ 已完成，已模擬 |
| `tb_sobel.vhd` | B3 | testbench：讀入影像檔、餵給核心、記錄輸出 | ✅ 已完成 |
| `run_tests.py` | B2、B3 | 獨立的 Python golden model、產生測試圖、呼叫 GHDL、逐像素比對 | ✅ 已完成 |
| `sobel_axi_slave.vhd` | F1 | AXI4-Lite Slave 與暫存器 | 尚未撰寫 |
| `sobel_ctrl.vhd` | F2 | FSM | 尚未撰寫 |
| `sobel_axi_master.vhd` | F3、F6 | AXI Master 讀寫 | 尚未撰寫 |
| `sobel.c` | C3 | 驅動程式 | 尚未撰寫 |
| `sobelapp.c` | D1、D2 | 應用程式與軟體版 Sobel | 尚未撰寫 |
| `gen_image.py` | B1 | 產生測試圖 | 尚未撰寫 |
| Block Design | E | §3.2 | 尚未建立 |

---

## 5. 驗收結果

### 5.1 結果（**全部為 GHDL 模擬，不是上板，也不是合成後模擬**）

**模擬範圍：只有 `sobel_core`（F4 + F5）。** F1、F2、F3、F6、驅動與應用程式都**還沒寫、還沒驗證**。

環境：GHDL 4.1.0，VHDL-2008。golden model 為獨立的 Python 實作（`run_tests.py`），與 VHDL 分開撰寫，逐像素比對。

| 編號 | 測試 | 影像 | 期待 vs 實際（內部像素數） | 不一致數 | 結果 |
|---|---|---|---|---|---|
| T1 | 手算驗證 | 8×8，垂直交界 10/90 | 36 vs 36；邊緣處為 255、平坦處為 0（與 §1.1 手算相符） | 0 | **PASS（模擬）** |
| T2 | 全平坦 | 8×8，每格 100 | 36 vs 36；全為 0 | 0 | **PASS（模擬）** |
| T3 | 垂直邊緣 | 16×16 | 196 vs 196 | 0 | **PASS（模擬）** |
| T4 | 水平邊緣（驗證 Gy 路徑） | 16×16 | 196 vs 196 | 0 | **PASS（模擬）** |
| T5 | 合成圖形（方塊、圓） | 64×64 | 3,844 vs 3,844 | 0 | **PASS（模擬）** |
| T8 | 隨機影像（補強覆蓋） | 64×64 | 3,844 vs 3,844；123 種不同輸出值 | 0 | **PASS（模擬）** |
| T6 | 讀取次數 | 64×64 | 餵入 4,096 像素，與 4,096 相符；**寫入次數與 NAIVE 對照尚未驗證**（F3、F6 還沒寫） | — | **部分完成（僅核心的輸入側）** |
| T7 | 真實照片 | — | — | — | **尚未執行** |

**啟動延遲（模擬量得）：** 第一個有效輸出出現在第 **131** 個輸入像素之後（64 寬），與 §1.3 的 `2 × WIDTH + 3` 相符；8 寬為 19、16 寬為 35，亦相符。

**測試有效性檢查：** 故意改壞 RTL（把 Gy 的中間權重 2 改成 1；把飽和改成溢位繞回），測試皆回報 FAIL，還原後恢復 PASS，顯示測試能抓到錯誤。

**已知限制：** T5 的合成圖只有 4 種輸出值，中間強度的覆蓋主要靠 T8（隨機圖，約 75% 像素飽和為 255）；尚未對照真實照片；尚未做合成後（post-synthesis）或時序模擬。

---

## 6. PPA

| 項目 | 結果 |
|---|---|
| Power | 尚未合成，無數據 |
| Performance | 僅有 §1.3 的理論推算與核心的啟動延遲模擬，無整體量測 |
| Area | 僅有 §2.1 的 line buffer 位元數推算，無合成報告 |
| Memory #access | 理論推算：8,192（有 line buffer）vs 38,692（無）；待 T6 完整驗證（含 NAIVE 對照） |
