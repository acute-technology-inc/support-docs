# 了解介面

了解邏輯分析儀介面配置，以及各元件如何協同運作以完成訊號擷取與分析。 無論您是否擁有 Acute 邏輯分析儀產品，都可以依本指南操作。若您尚未擁有裝置，可在軟體中以示演模式（Demo Mode）執行。

## 主視窗概覽

邏輯分析儀介面分為數個區域，各自在擷取與分析流程中扮演特定角色。

邏輯分析儀模式的使用者介面

## 介面元件

### 1. 工具列

工具列位於視窗頂部，提供擷取設定與控制的快速存取。

**主要功能**

- [**快速設定（Quick Settings）**](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/quick-start/#step-2-capture-settings)：快速且便利的協定設定預設。

- [**擷取設定（Capture Settings）**](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/capture-settings/index.md)：設定擷取模式、取樣率、記憶體深度、觸發準位等。

  - 取樣率：設定時序模式的內部時脈頻率
  - 觸發準位：設定邏輯偵測的電壓位準
  - 記憶體深度：設定擷取記憶體使用量
  - 觸發設定：設定觸發類型與條件

- **開始（Start）與停止（Stop）按鈕**：開始或結束擷取流程。

在擷取任何資料之前，請務必先檢查**擷取設定（Capture Settings）**。選擇所需的擷取模式、取樣率、擷取時間、連接埠、電壓，以及其他與您量測需求相關的設定。這些選項取決於您正在量測的對象。

Note

介面可能因邏輯分析儀型號而略有不同。上圖截圖來自 TravelLogic 應用程式。

若要進一步了解擷取設定的配置，請參閱本使用手冊的 [擷取設定（Capture Settings）](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/capture-settings/index.md) 章節。

### 2. 通道標籤

通道標籤區域顯示已設定的通道、匯流排與協定解碼器，用於標示訊號以便識別。此區域位於波形區左側。您可在此新增、刪除、設定或重新排列通道順序。

若要進一步了解通道標籤的配置，請參閱本使用手冊的 [通道標籤（Channel Labels）](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/channel-labels/index.md) 章節。

### 3. 波形區

完成資料擷取後，波形區即為顯示擷取資料的位置。您可使用滑鼠滾輪放大或縮小波形。在檢視區內按住並拖曳可左右平移。

**波形區顯示內容**

- 數位訊號轉換（0/1 邏輯位準）
- 底部時間刻度
- 觸發點標記（通常位於中央或使用者定義位置）
- 用於量測的游標線
- 匯流排解碼註解（若已啟用）
- 註解與標記（若已新增）

若要進一步了解波形區的詳細操作，請參閱本使用手冊的 [瀏覽波形資料（Navigate the data）](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/navigate-data/index.md) 章節。

### 4. 報告視窗

在波形區下方顯示分析結果。

**報告類型：**

1. **通道狀態（Channel Status）**

   - 顯示邏輯位準轉換
   - 狀態變更的時間戳記
   - 數值歷史紀錄

1. **匯流排解碼結果（Bus Decode Results）**

   - 協定層級交易
   - 位址、資料與控制資訊
   - 錯誤偵測與旗標
   - 可自訂欄位

1. **波形量測統計（Waveform Measurement Statistics）**

   - 週期與頻率量測
   - 脈衝寬度分析
   - 通道間延遲
   - 邊緣計數

**報告工具列功能：**

- 切換報告類型
- 匯出為 CSV/TXT
- 設定欄位
- 儲存報告設定

若要進一步了解報告區的詳細功能，請參閱本使用手冊的 [瀏覽報告（Navigate the report）](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/navigate-report/index.md) 章節。

### 5. 狀態列

顯示裝置連線與擷取狀態資訊。

**位置：** 視窗底部

**顯示資訊：**

- 裝置連線狀態（已連線/已中斷連線）
- 裝置型號與序號
- 擷取狀態（閒置/執行中/已停止）
- 目前取樣率
- 記憶體使用量

**指示燈：**

- 綠色：裝置已連線且就緒
- 紅色：裝置已中斷連線或發生錯誤
- 黃色：擷取進行中

## 各元件如何協同運作

**工具列 ↔ 波形區**：

- 工具列設定決定擷取與顯示的內容
- 波形縮放影響可見細節，但不改變擷取設定

**通道標籤 ↔ 波形區**：

- 標籤控制顯示哪些訊號
- 重新排列標籤會改變波形顯示順序
- 標籤設定影響解碼與顯示

**波形區 ↔ 報告視窗**：

- 波形中的游標可限制報告範圍
- 點選報告列會反白對應的波形位置
- 解碼設定同時影響波形註解與報告內容

## 接下來？

- [快速開始（Quick Start）](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/quick-start/index.md)：工作流程入門指南

- [擷取設定（Capture Settings）](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/capture-settings/index.md)：設定工具列參數

- 導覽：

  - [瀏覽波形資料（Navigate the data）](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/navigate-data/index.md)：波形操作詳解
  - [瀏覽報告（Navigate the report）](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/navigate-report/index.md)：了解報告顯示
