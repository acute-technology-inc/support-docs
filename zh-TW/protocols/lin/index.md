# LIN 2.2 (Local Interconnect Network)

LIN（Local Interconnect Network）為車用低成本單線串列匯流排，常用於車門、車窗等低速週邊；與 CAN 互補。

**Baud Rate** 或 **Checksum**／版本選錯會解碼失敗；**Auto** 可自動偵測鮑率。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

Protocol Trigger 說明：[LIN Trigger](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/lin/index.md)

## Decode Settings

LIN Decode Settings

- **LA Channel:** 指定 LIN 訊號通道。
- **Show scale in the waveform:** 依 Baud Rate 在波形顯示 bit 刻度。勾選時**欄位啟用（Enable）**。Default 為**勾選**。
- **Import LDF File:** 導入 LIN Description File（LDF）。勾選時**欄位啟用（Enable）**並可 Add 檔案。Default 為**未勾選**。
- **Version:** LIN 規範版本。LIN 2.0 之後才支援增強型 Checksum。Default 為 **LIN 2.2／2.1**。
- **Baud Rate:** 鮑率（含 Auto）。Default 為 **9600**。
- **Checksum:** Classic／Enhanced。Default 為 **Classic**。

## Result

LIN 解碼結果

匯入 LDF 後可顯示訊號描述對應：

導入 LDF
