# Smart Card (ISO7816)

Smart Card 是根據 ISO 7816 規範的通訊協定，一般使用在 IC 卡或 IC 晶片卡；不同 IC 晶片的功能及應用也有不同。主要用途是識別、紀錄以及編／解碼。

**Baud Rate**／初始狀態或 Reset Timeout 與卡片不符時會解碼失敗。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

Smart Card (ISO7816) Decode Settings

- **通道設定:**
  - **CLK:** 時脈通道。勾選時**欄位啟用（Enable）**。Default 為**勾選**。
  - **DATA:** 資料傳輸之 Data 腳位（必選）。
  - **RST:** Reset 通道。勾選時**欄位啟用（Enable）**。Default 為**勾選**。
- **Baud Rate:** 鮑率（含 AUTO 自動偵測）。Default 為 **AUTO**。
- **Initial State:** 解碼起始狀態（Reset／ATR．\*／APDU．\*）。Default 為 **Reset**（等待 ATR）。
- **Reset Timeout (ETU):** Reset 逾時（ETU；T=0 WWT 規格常用 9600）。Default 為 **9600**。
- **MSB first:** 位元順序改為 MSB first。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
- **Invert:** 反相資料。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。

## Result

Smart Card (ISO7816) 解碼結果
