# MIPI DSI LP (MIPI Display Serial Interface LP Mode)

MIPI Display Serial Interface（DSI）為 MIPI 聯盟所制定用以傳輸影像訊號的通訊協定，其工作模式包含 High Speed Mode 及 Low Power Mode（LPM）。

**Dp**／**Dn**、HS 模式通道或 Advanced Decode 選項設錯會解碼失敗。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

MIPI DSI Decode Settings

- **Dp, Dn:** DSI-LP 模式的訊號通道。
- **HS Mode Channel:** 啟用 HS 模式通道設定。勾選時\*\*欄位啟用（Enable）\*\***未勾選**。
  - **Data Lane:** DSI-HS 模式下的 Data Lane 數量（1–4）。Default 為 **1**。勾選 HS Mode Channel 時**欄位啟用（Enable）**。
  - **Clock+, D0+, D1+, D2+, D3+:** DSI-HS 模式的訊號通道。依 Data Lane 於勾選 HS Mode Channel 時**欄位啟用（Enable）**。
  - **Always goes to HS Mode:** 忽略 DSI-LP 模式下 Dp 及 Dn 的狀態，一律將資料判讀為 HS-Mode。勾選時**欄位啟用（Enable）**（需先勾選 HS Mode Channel）。Default 為**未勾選**。
- **Advanced Decode:** 將資料依照 DSI 格式解碼。勾選時**欄位啟用（Enable）**。Default 為**勾選**。
- **Show DCS Command:** 將 DSI 資料中的 DCS Command 資料解碼。勾選時**欄位啟用（Enable）**（需先勾選 Advanced Decode）。Default 為**未勾選**。
- **初始傳輸方向:** Master → Slave／Slave → Master。Default 為 **Master → Slave**。
- **Invert Waveform:** 反轉波形。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。

## Result

一般解碼:

MIPI DSI LP（一般解碼）

進階顯示:

MIPI DSI LP（進階顯示）
