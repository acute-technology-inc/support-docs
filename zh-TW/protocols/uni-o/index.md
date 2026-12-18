# UNI/O

由 Microchip 制定，主要應用於 EEPROM。UNI/O 因應嵌入式系統小型化與 I/O 腳位精簡需求，採曼徹斯特（Manchester Encoding）編碼，傳輸速率約 10 kbps–100 kbps。

位址寬度或誤差容許設錯會解碼失敗。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

UNI/O Decode Settings

- **通道設定:** 設定 UNI/O（SCIO）訊號通道。
- **裝置位址寬度:** 8 Bits 或 12 Bits。Default 為 **8 Bits**。
- **允許誤差設定:** 輸入／輸出邊緣抖動容許。Default 為輸入 **10%**、輸出 **25%**。
- **報告設定:** 報告區資料欄數（8／16）。Default 為 **8 columns**。

## Result

UNI/O 解碼結果
