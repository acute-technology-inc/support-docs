# 邏輯分析儀模式

邏輯分析儀模式可讓您擷取並分析數位訊號，具備進階觸發、時序分析與匯流排解碼等功能。

**初次使用邏輯分析儀？** 請依 [快速開始教學](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/quick-start/index.md) 逐步完成從連線到匯出的完整流程。

## 主要功能

### 強大的分析工具

- 匯流排解碼

  ______________________________________________________________________

  解碼 I2C、SPI、UART、I3C 等眾多協定

  [了解更多](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/bus-decode/index.md)

- 游標

  ______________________________________________________________________

  最多可放置 25 個游標，進行精確時序分析

  [了解更多](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/cursor/index.md)

- 波形統計

  ______________________________________________________________________

  量測週期、頻率、脈衝寬度、延遲等

  [了解更多](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/navigate-report/#waveform-statistics)

- 時序檢查（Timing Check）

  ______________________________________________________________________

  匯入 CSV 時序設定檔，自動化電源序列驗證

  [了解更多](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/power-sequence-validation/index.md)

### 強大的觸發選項

邏輯分析儀支援多種觸發類型，適用於不同的擷取情境：

- 觸發設定

  ______________________________________________________________________

  單階 / 多階 / 寬度 / 逾時 / 外部觸發

  [了解更多](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/trigger-settings/index.md)

- 協定觸發

  ______________________________________________________________________

  設定協定事件的觸發條件

  [了解更多](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/trigger-settings/index.md)

### 多種擷取設定

- 儲存模式

  ______________________________________________________________________

  儲存至裝置 RAM / PC RAM / PC 硬碟（Waveform Logger），以及過渡儲存以支援長時間擷取

  [了解更多](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/capture-settings/#storage-modes)

- 擷取模式

  ______________________________________________________________________

  非同步（時序分析）模式 / 同步（狀態分析）模式

  [了解更多](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/advanced-capture/index.md)

### 整合功能

- 堆疊示波器

  ______________________________________________________________________

  連接支援的示波器，結合邏輯與類比分析

  [了解更多](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/stack-oscilloscope/index.md)

- 多種匯出選項

  ______________________________________________________________________

  儲存為 VCD、二進位、MATLAB 或 DGW/PGV 格式

  [了解更多](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/export-data/index.md)

## 典型工作流程

### 基本訊號擷取與量測

1. [設定通道](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/channel-labels/index.md) 與 [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/trigger-settings/index.md)
1. [擷取波形](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/capture-settings/index.md)
1. [放置游標](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/cursor/index.md) 量測時序
1. [儲存結果](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/export-data/index.md)

**適用情境：** 量測時脈頻率、脈衝寬度或時序關係。

### 協定除錯

1. 使用 [快速設定（Quick Settings）](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/quick-start/#step-2-capture-settings) 設定您的協定
1. [擷取協定交易](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/capture-settings/index.md)
1. 在報告區 [檢視解碼結果](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/navigate-report/index.md)
1. [匯出解碼報告](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/export-data/#export-decode-reports) 供文件使用

**適用情境：** 除錯 I2C、SPI、UART 或其他匯流排協定。

### 水平時序驗證

1. [匯入 CSV](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/power-sequence-validation/index.md) 時序規格
1. 設定 [自動量測](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/navigate-report/#waveform-statistics)
1. 擷取並驗證結果
1. [匯出報告](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/export-data/index.md) 含 Pass/Fail 狀態

**適用情境：** 生產測試、設計驗證、合規測試。

### 訊號完整性分析

1. 啟用 [硬體毛刺濾波器](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/advanced-capture/#hardware-glitch-filter)
1. 以 [高取樣率](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/capture-settings/index.md) 擷取
1. 使用 [堆疊示波器](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/stack-oscilloscope/index.md) 檢視類比波形
1. 以 [軟體濾波器](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/advanced-capture/#software-glitch-filter) 比較濾波前後結果

**適用情境：** 識別雜訊、毛刺或訊號品質問題。

## 文件結構

**快速入門**

- [了解介面](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/interface-guide/index.md)：認識 UI 元件與版面配置
- [快速開始教學](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/quick-start/index.md)：初學者逐步導覽

**擷取訊號**

- [擷取設定](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/capture-settings/index.md)：設定觸發、記憶體與觸發準位
- [觸發設定](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/trigger-settings/index.md)：設定觸發類型與條件
- [進階擷取設定](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/advanced-capture/index.md)：非同步/同步模式與毛刺濾波

**分析波形**

- [瀏覽波形資料](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/navigate-data/index.md)：瀏覽已擷取的資料
- [通道標籤](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/channel-labels/index.md)：自訂通道標籤
- [游標量測](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/cursor/index.md)：以游標進行精確時序量測
- [瀏覽報告](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/navigate-report/index.md)：瀏覽分析結果

**檔案操作**

- [開啟與儲存檔案](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/file-operations/index.md)：管理波形檔案與匯入資料
- [匯出資料](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/export-data/index.md)：匯出為多種格式與批次操作

**進階功能**

- [電源序列驗證](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/power-sequence-validation/index.md)：以自訂時序設定檔自動化水平時序驗證
- [堆疊外部示波器](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/stack-oscilloscope/index.md)：整合外部示波器進行分析

**偏好設定**

- [環境選項](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/preferences/index.md)：環境設定集合
- [鍵盤快捷鍵](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/keyboard-shortcuts/index.md)：管理常用快捷鍵
