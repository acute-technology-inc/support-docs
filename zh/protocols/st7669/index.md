# ST7669

ST7669 由 Sitronix（硅创）研发，主要应用于 LCD 屏幕模块。

**类别** 选错时 A0／LCD SI 通道可用性与解码结果会不符。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

ST7669 Decode Settings

- **类别:** 接口类型。Default 为 **8-bit Serial Interface**。
  - 8-bit Serial Interface（A0 **栏位启用（Enable）**；LCD SI **栏位停用（Disable）**）
  - 8-bit Serial Interface + LCD SI（A0／LCD SI 皆**栏位启用（Enable）**）
  - 9-bit Serial Interface（A0／LCD SI 皆**栏位停用（Disable）**）
  - 9-bit Serial Interface + LCD SI（A0 **栏位停用（Disable）**；LCD SI **栏位启用（Enable）**）
- **Chip Select Channel (/CS):** CS 通道。
- **Clock Channel (SCL):** Clock 通道。
- **Serial Data Input (MPU SI):** MPU 数据输入通道。
- **Serial Data Input (LCD SI):** LCD 数据输入通道（依类别启用）。
- **A0:** A0 通道（依类别启用）。

## Result

ST7669 解码结果
