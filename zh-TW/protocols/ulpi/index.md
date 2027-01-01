# ULPI (UTMI+ Low Pin Interface)

ULPI（UTMI+ Low Pin Interface）是 UTMI 的低接腳版本。UTMI（USB 2.0 Transceiver Macrocell Interface）用於 USB controller 與 USB PHY 通訊；相對於 ULPI，UTMI 控制訊號較多，並支援 8-bit／16-bit 資料介面。

**Decode** 模式（ULPI／USB）選錯會解讀不符。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

ULPI Decode Settings

- **通道設定:** 設定 ULPI 通道；可用 Quick Setting 快速設定 Data pin。Quick Setting Default 為**勾選**（啟用）。
- **Decode:** 解碼方式可選 ULPI／USB（模擬時序）。Default 為 **ULPI**。

## Result

ULPI：

ULPI 解碼結果

USB：

ULPI USB（模擬時序）解碼結果
