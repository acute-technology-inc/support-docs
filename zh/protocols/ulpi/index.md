# ULPI (UTMI+ Low Pin Interface)

ULPI（UTMI+ Low Pin Interface）是 UTMI 的低引脚版本。UTMI（USB 2.0 Transceiver Macrocell Interface）用于 USB controller 与 USB PHY 通信；相对于 ULPI，UTMI 控制信号较多，并支持 8-bit／16-bit 数据接口。

**Decode** 模式（ULPI／USB）选错会解读不符。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

ULPI Decode Settings

- **通道设置:** 设置 ULPI 通道；可用 Quick Setting 快速设置 Data pin。Quick Setting Default 为**勾选**（启用）。
- **Decode:** 解码方式可选 ULPI／USB（模拟时序）。Default 为 **ULPI**。

## Result

ULPI：

ULPI 解码结果

USB：

ULPI USB（模拟时序）解码结果
