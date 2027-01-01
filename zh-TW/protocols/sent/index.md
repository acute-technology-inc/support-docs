# SENT (Single Edge Nibble Transmission)

SENT（Single Edge Nibble Transmission）為車用電子常用通訊協定，用於感測器與 ECU 之間的資料傳輸（例如輪速、位置感測器等），可在有限頻寬下維持高精確度傳送。

**Clock Tick**／**Tolerance**／**# of Nibbles**／**SENT Version** 或 **Message** 格式與裝置不符時會解碼失敗。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

Protocol Trigger 說明：[SENT Trigger](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/sent/index.md)

## Decode Settings

SENT Decode Settings

- **Channel:** 指定 SENT 資料訊號通道。
- **Startup:** 解碼前的啟動／時序與格式設定。
  - **Clock Tick:** Tick 時間（µs）。Default 為 **3 us**。
  - **Tolerance:** Tick 容許誤差（%）。Default 為 **20%**。
  - **# of Nibbles:** Data nibble 數量（1–8）。Default 為 **6**。
  - **Polarity:** Idle Low／Idle High。Default 為 **Idle High**。
  - **SENT Version:** 2008／2010／2016。Default 為 **2010/2016**。選 2008 時 Pause／CRC 欄位停用（Disable）。
  - **Pause:** OFF／ON（SENT 2010／2016）。Default 為 **OFF**。
  - **Message:** Fast Channel／Short Channel／Enhanced Serial。Default 為 **Fast Channel**。
  - **CRC:** Legacy／Recommended（SENT 2010／2016）。Default 為 **Recommended**。
