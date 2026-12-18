# LED_CTRL (LED Driver TM1814)

數位 LED 控制器匯流排，可由 MCU 發送此類訊號給 LED 控制器，控制單一或區塊 LEDs。

**Model**／時序（T0／T1／Reset）或 **Bit Size** 設錯會解碼失敗；非 Custom 時時序相關欄位常為**欄位停用（Disable）**。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

LED_CTRL Decode Settings

- **Channel (Data):** 指定 LED 資料訊號通道。
- **Waveform Display:** 波形區以數值或顏色顯示解碼。
  - **value:** 以數值顯示。Default 為選取此模式。
  - **color:** 以 RGB 顏色顯示。
- **Chip Setting:**
  - **Model:** 晶片型號（Custom、TM1814、WS2811、WS2812、RT7905、HZ0028）。選非 Custom 時，T0／T1／Reset／Bit Size 多為\*\*欄位停用（Disable）\*\*並套用該型號Default 。Default 為 **Custom**。
  - **時序（Idle high）:** 波形為 Idle high。低準位時間介於 T0 Min–T0 Max 解為 0；介於 T1 Min–T1 Max 解為 1。Custom Default：T0 Min **300** µs、T0 Max **400** µs、T1 Min **600** µs、T1 Max **1000** µs。
  - **Reset:** 維持高準位超過設定時間則重置為 Start bit（Reset High／Reset Low）。Custom Default：**Reset High**，**200** µs。
  - **Bit Size:** 24-Bit（RGB）／32-Bit（WRGB）／48-Bit。Default 為 **24-Bit**。
  - **RGB Order:** RGB 位元組順序。Default 索引為 **0**。
  - **Display:** Value／Percentage（與波形顯示連動）。Default 為 **Value**。

## Result

LED_CTRL 解碼結果
