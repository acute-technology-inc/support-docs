# PECI 3.0 (Platform Environment Control Interface)

PECI（Platform Environment Control Interface）是由英特爾（Intel）所開發的匯流排，應用在硬體監測控制晶片，包括電壓、溫度、系統異常等監測。

報告模式與 SYNC 選項影響報告細節。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

PECI Decode Settings

- **通道設定:** Data：PECI 資料通道。
- **報告格式:** 一般／進階模式；進階模式會顯示較仔細的資訊。Default 為 **一般**。
- **Do not detect SYNC frame:** 不偵測 SYNC frame。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
- **Do not compare SYNC packets:** 不比對 SYNC packets。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。

## Result

一般模式下的報告顯示

一般模式下的報告顯示

進階模式下的報告顯示

進階模式下的報告顯示
