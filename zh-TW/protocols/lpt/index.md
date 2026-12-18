# LPT (Parallel Port)

LPT（Line Printer Terminal Port）自 1980 年代起常見於個人電腦並列介面，主要連接印表機等設備。本解碼僅支援 EPP Mode。

**/nInit**／**/nIntr** 未勾選時**欄位啟用（Enable）**該通道**欄位停用（Disable）**。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

LPT Decode Settings

- **Data0 (LSB):** 共 8 個 Data 通道；只需設定 LSB，其餘由程式自動擴增。
- **/nWrite:** 標示資料傳輸方向。
- **/nWait:** 通知傳輸已完成。
- **/nDStrb:** 標示目前傳輸的是資料。
- **/nAStrb:** 標示目前傳輸的是位址。
- **/nInit:** 通知 LPT 回到相容模式；可選用。勾選時**欄位啟用（Enable）**通道選擇。Default 為**未勾選**。
- **/nIntr:** 中斷訊號；可選用。勾選時**欄位啟用（Enable）**通道選擇。Default 為**未勾選**。
- **Report:** 報告類型選項。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。

## Result

LPT 解碼結果
