# SWIM (Single Wire Interface Module)

SWIM 为 STM8 8-bit MCU 的调试单线通信协议。CPU 运行时，SWIM 允许对 RAM 与外设寄存器进行非侵入式读／写访问以便调试。

通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

SWIM Decode Settings

- **Swim pin:** 设置 Swim 通道。
- **Rst pin:** 设置 Reset 通道。
- **显示格式:** 波形区显示方式（Byte／Bit）。Default 为 **Byte**。
- **Detail Report:** 显示更详细解析。勾选时**栏位启用（Enable）**。Default 为**勾选**。

## Result

一般结果：

SWIM 解码结果

详细结果（Detail Report）：

SWIM Detail Report
