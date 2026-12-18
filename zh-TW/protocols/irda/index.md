# IrDA (Infrared Data Association)

IrDA（Infrared Data Association）於 1993 年由 HP、IBM、Sharp、SONY 等 50 家廠商在美國建立標準的紅外光無線傳輸，為點對點的傳輸方式。

**Mode** 或傳輸速率設錯會解碼失敗。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

IrDA Decode Settings

- **參數設定:** 設定待測物上訊號端接在邏輯分析儀的通道編號。
- **波形反轉 (Invert Waveform):** 將波形進行反轉後再解碼。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
- **模式 (Mode):**
  - **SIR:** 切換成 SIR 模式後，輸入傳輸速率即完成設定。此時 SIR 速率**欄位啟用（Enable）**、HDLC 速率**欄位停用（Disable）**。
  - **HDLC:** 切換成 HDLC 模式後，輸入傳輸速率即完成設定。此時 HDLC 速率**欄位啟用（Enable）**、SIR 速率**欄位停用（Disable）**。
  - **4PPM (FIR):** Default 為選取此模式。此時 SIR／HDLC 速率欄位皆**欄位停用（Disable）**。

## Result

IrDA 解碼結果
