# UNI/O

由 Microchip 制定，主要应用于 EEPROM。UNI/O 因应嵌入式系统小型化与 I/O 引脚精简需求，采用曼彻斯特（Manchester Encoding）编码，传输速率约 10 kbps–100 kbps。

地址宽度或误差容许设错会解码失败。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

UNI/O Decode Settings

- **通道设置:** 设置 UNI/O（SCIO）信号通道。
- **设备地址宽度:** 8 Bits 或 12 Bits。Default 为 **8 Bits**。
- **允许误差设置:** 输入／输出边沿抖动容许。Default 为输入 **10%**、输出 **25%**。
- **报告设置:** 报告区数据栏数（8／16）。Default 为 **8 columns**。

## Result

UNI/O 解码结果
