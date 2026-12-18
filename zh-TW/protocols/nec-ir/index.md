# NEC IR (NEC Infrared Transmission Protocol)

NEC IR（NEC Infrared Transmission Protocol）為常見紅外線遙控編碼協定之一，用於遙控器與接收端之間的紅外線傳輸。

Extended／位元順序設錯會使 Address／Command 欄位解讀錯誤。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

NEC IR Decode Settings

- **參數設定:** 設定 NEC 訊號接在 LA 的通道編號。
- **選項:**
  - **啟用 Extended 模式:** 啟用時會將 /Address 與 Address 合併為 16-bit Address，並將 /Command 與 Command 合併為 16-bit Command。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
  - **Report 不顯示 Idle:** 勾選後報告區不顯示 Idle，方便觀察分析結果。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
  - **高低位元互換:** 將資料由 LSB First 改為 MSB First。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
  - **Ignore glitch:** 忽略 glitch。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。

## Result

NEC IR 解碼結果
