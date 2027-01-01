# LPC (Low pin count)

LPC（Low pin count Bus）匯流排由 Intel 制定，用以取代主機板上的 ISA bus，主要用於 Legacy I/O devices 資料傳輸。

**Data Edge** 選錯會取樣錯誤；報告欄位未勾選則該欄不顯示。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

Protocol Trigger 說明：[LPC Trigger](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/lpc/index.md)

## Decode Settings

LPC Decode Settings

- **LCLK:** LPC 資料傳輸時脈。
- **Data Edge:** 於 LCLK 上升緣或下降緣取樣資料（Rising／Falling）。Default 為 **Falling**。
- **LFRAME#:** 標示每個 Frame 傳輸週期開始，或中斷 Frame 傳輸。
- **LAD\[0-3\]:** 資料匯流排，用以傳輸命令、位址與資料。
- **Show the field in report:** 報告過濾；勾選要顯示於報告視窗的欄位。勾選時**欄位啟用（Enable）**顯示該欄。Default 各欄皆為**勾選**。

## Result

LPC 解碼結果
