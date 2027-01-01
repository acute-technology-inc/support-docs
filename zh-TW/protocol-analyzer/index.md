# 概覽

Protocol Analyzer 模式即時擷取並解碼匯流排協定流量，讓您立即看到協定層級的通訊。

Protocol Analyzer 模式著重協定層級分析，而非訊號層級時序。它會自動解碼匯流排交易，並以易讀的報告格式呈現。

**與 Logic Analyzer 的主要差異：**

- 擷取過程中即時解碼協定
- 以報告為主的檢視（波形顯示為選用）
- 三種操作模式對應不同使用情境
- 針對高速協定擷取最佳化

______________________________________________________________________

## 操作模式

### Protocol Analyzer

即時擷取並立即顯示。資料在擷取時即回傳 PC 即時顯示。

**適合：** 快速協定除錯與互動式分析

深入了解：[擷取模式](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/capture-modes/#protocol-analyzer)

### Protocol Logger

擷取到磁碟，不做即時處理。資料儲存為 .LOG 檔，可稍後分析。

**適合：** 長時間擷取與高資料率協定

深入了解：[擷取模式](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/capture-modes/#protocol-logger)

### Protocol Monitor

擷取到裝置記憶體，透過觸發取回資料。資料保留在裝置中，直到觸發或手動停止。

**適合：** 長時間監控特定事件

深入了解：[擷取模式](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/capture-modes/#protocol-monitor)

______________________________________________________________________

## 快速開始

1. [選擇協定並設定通道](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/protocol-settings/index.md)
1. [選擇操作模式](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/capture-modes/index.md)
1. 設定[記憶體設定](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/operating-modes/index.md)
1. 選用：啟用 [Show Waveforms](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/show-waveforms/index.md) 以檢視訊號層級
1. 開始擷取（按 Enter）
1. 使用[搜尋](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/search/index.md)尋找特定交易

______________________________________________________________________

## 主要功能

### 協定支援

支援數十種協定，包括：

- I2C、SPI、UART
- CAN、LIN、I3C
- USB PD、eSPI、eMMC
- 以及更多

### 分析工具

- **即時解碼：** 擷取時即時檢視協定資料
- **搜尋功能：** 尋找特定位址、資料或樣式
- **統計：** 分析流量樣式與錯誤率
- **詳細檢視：** 檢視複雜的協定交易
- **匯出：** 將報告儲存為 .TXT 或 .CSV

### 整合

- **轉換為 Logic Analyzer：** 切換模式做訊號層級分析
- **堆疊示波器：** 結合協定與類比分析（需啟用波形）

______________________________________________________________________

## 文件章節

- [檔案操作](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/file-operations/index.md) — 開啟、儲存與匯出檔案
- [鍵盤快捷鍵](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/keyboard-shortcuts/index.md) — 快捷鍵速查
- [擷取模式](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/capture-modes/index.md) — Analyzer、Logger 與 Monitor 模式
- [協定設定](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/protocol-settings/index.md) — 設定協定參數
- [操作模式](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/operating-modes/index.md) — 記憶體與停止條件
- [Show Waveforms](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/show-waveforms/index.md) — 啟用波形顯示
- [搜尋](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/search/index.md) — 尋找特定協定資料
- [視窗管理](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/window-management/index.md) — 報告與導覽
- [詳細與統計](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/detail-statistics/index.md) — 檢視與分析資料
- [游標](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/cursor/index.md) — 游標操作（需啟用波形）

______________________________________________________________________

## 何時使用 Protocol Analyzer

**選擇 Protocol Analyzer 模式的時機：**

- 需要檢視協定交易，而非原始訊號時序
- 即時解碼很重要
- 處理複雜的多位元組協定
- 除錯協定層級問題（定址、資料錯誤等）
- 擷取高速協定流量

**選擇 Logic Analyzer 模式的時機：**

- 需要精確的時序量測
- 關注訊號完整性
- 處理非標準或自訂協定
- 除錯電氣問題
- 需要對訊號樣式做進階觸發
