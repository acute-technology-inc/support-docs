# PMBus (Power Management Bus)

PMBus（Power Management Bus）由 Artesyn 等廠商於 2005 年發佈，為電源管理通信開放標準，涵蓋資料傳輸、命令與資料格式（可「模仿」智慧電池標準）。

位址模式或 PEC 選項與裝置不符時報告會錯。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

Protocol Trigger 說明：[PMBus Trigger](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/pmbus/index.md)

## Decode Settings

PMBus Decode Settings

- **通道:**
  - **Clock Channel (SCK):** PMBus 時脈。
  - **Data Channel (SDA):** PMBus 資料。
- **Options:**
  - **8-bit addressing (Including R/W in Address):** 顯示 8-bit 位址（7-bit＋Rd／Wr）。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
  - **PEC decode:** 資料是否含 PEC。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
- **Clock Stretching:** 設定 clock stretching。勾選時**欄位啟用（Enable）**。Default 為**未勾選**（逾時文字空白）。
- **Ignore Glitch:** 忽略轉態過緩造成的雜訊。勾選時**欄位啟用（Enable）**。Default 為**勾選**，< **2** sample points。

## Result

PMBus 解碼結果
