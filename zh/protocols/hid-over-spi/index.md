# HID over SPI

HID Over SPI（Human Interface Device Over SPI）主要应用在 Windows 8、ARM 的平台架构上；由于 HID Over SPI 比 HID Over I2C 引脚数更多，因此带宽更大、频率速率更高、延迟更低。

通道指派错误会导致无法正确解码。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

HID over SPI Decode Settings

- **通道设置:** 设置待测物上各个信号端接在逻辑分析仪的通道编号（CS、CLK、MOSI、MISO）。

## Result

HID over SPI 解码结果
