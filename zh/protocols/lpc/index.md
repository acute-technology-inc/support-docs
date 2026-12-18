# LPC (Low pin count)

LPC（Low pin count Bus）总线由 Intel 制定，用以取代主板上的 ISA bus，主要用于 Legacy I/O devices 数据传输。

**Data Edge** 选错会采样错误；报告字段未勾选则该栏不显示。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

Protocol Trigger 说明：[LPC Trigger](https://acute-technology-inc.github.io/support-docs/zh/trigger/lpc/index.md)

## Decode Settings

LPC Decode Settings

- **LCLK:** LPC 数据传输时钟。
- **Data Edge:** 于 LCLK 上升沿或下降沿采样数据（Rising／Falling）。Default 为 **Falling**。
- **LFRAME#:** 标示每个 Frame 传输周期开始，或中断 Frame 传输。
- **LAD\[0-3\]:** 数据总线，用以传输命令、地址与数据。
- **Show the field in report:** 报告过滤；勾选要显示于报告窗口的字段。勾选时**栏位启用（Enable）**显示该栏。Default 各栏皆为**勾选**。

## Result

LPC 解码结果
