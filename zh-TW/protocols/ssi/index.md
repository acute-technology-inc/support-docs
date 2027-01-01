# SSI (Synchronous Serial Interface)

串列同步介面，常應用於無線通訊傳輸。典型訊號含串列時脈（SCK）、封包同步（FS）、資料傳送（TD）與資料接收（RD）。傳輸模式可為一般模式（Normal）或網路模式（Network）。

**Mode**／**資料方向**設錯會使訊框判讀錯誤。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

SSI Decode Settings

- **通道設定:** 設定待測物上各個訊號端接在邏輯分析儀的通道編號。
- **模式:** 一般（Normal）或網路（Network）。Default 為 **Normal**。
- **資料方向:** 傳送（Tx）或接收（Rx）。Default 為 **Tx**。
- **將無意義的資料合併:** 合併連續未知資料。僅在網路接收模式時**欄位啟用（Enable）**；其餘情況**欄位停用（Disable）**。Default 為**欄位停用（Disable）**。

## Result

SSI 解碼結果
