# MIPI RFFE 3 (MIPI RF Front-End Control Interface)

MIPI RFFE（RF Front-End Control Interface）是一種專門針對當前及未來行動無線系統在射頻（RF）前端控制設備的匯流排介面規範。

**SCLK**／**SDATA** 接錯會解碼失敗。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

Protocol Trigger 說明：[MIPI RFFE Trigger](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/mipi-rffe/index.md)

## Decode Settings

MIPI RFFE Decode Settings

- **通道設定:** 設定 SCLK 及 SDATA 的訊號通道。
- **Operation:** 可設定為 Read 或 sRead。（Default 按鈕不重設此欄位。）
- **User Define Slave ID:** 可以新增自定義的 Slave ID。勾選時**欄位啟用（Enable）**。（Default 按鈕不重設此欄位。）
- **Only Display Raw Data in Data Column:** 資料欄僅顯示原始資料。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
- **Save Protocol Data for Acute Data Generator (.PDT):** 將解析結果轉存為 .PDT 檔供 Acute Data Generator 使用。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。

## Result

MIPI RFFE 解碼結果
