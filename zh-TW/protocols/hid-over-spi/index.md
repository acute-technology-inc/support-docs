# HID over SPI

HID Over SPI（Human Interface Device Over SPI）主要應用在 Windows 8、ARM 的平台架構上；由於 HID Over SPI 比 HID Over I2C 腳位數更多，因此帶寬更多、頻率速率更高、延遲更低。

通道指派錯誤會導致無法正確解碼。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

HID over SPI Decode Settings

- **通道設定:** 設定待測物上各個訊號端接在邏輯分析儀的通道編號（CS、CLK、MOSI、MISO）。

## Result

HID over SPI 解碼結果
