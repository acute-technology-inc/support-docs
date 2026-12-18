# ST7669

ST7669 由 Sitronix（矽創）研發，主要應用於 LCD 螢幕模組。

**類別** 選錯時 A0／LCD SI 通道可用性與解碼結果會不符。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

ST7669 Decode Settings

- **類別:** 介面型別。Default 為 **8-bit Serial Interface**。
  - 8-bit Serial Interface（A0 **欄位啟用（Enable）**；LCD SI **欄位停用（Disable）**）
  - 8-bit Serial Interface + LCD SI（A0／LCD SI 皆**欄位啟用（Enable）**）
  - 9-bit Serial Interface（A0／LCD SI 皆**欄位停用（Disable）**）
  - 9-bit Serial Interface + LCD SI（A0 **欄位停用（Disable）**；LCD SI **欄位啟用（Enable）**）
- **Chip Select Channel (/CS):** CS 通道。
- **Clock Channel (SCL):** Clock 通道。
- **Serial Data Input (MPU SI):** MPU 資料輸入通道。
- **Serial Data Input (LCD SI):** LCD 資料輸入通道（依類別啟用）。
- **A0:** A0 通道（依類別啟用）。

## Result

ST7669 解碼結果
