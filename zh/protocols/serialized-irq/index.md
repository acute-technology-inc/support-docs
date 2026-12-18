# Serialized IRQ

Serialized IRQ／Data 是以 PCI-Clock 与 IRQSER 两线组成、用以传递中断状态的通讯协议。一个 IRQSER Cycle 基本上包含三个部分：Start、IRQ／Data 与 Stop Frame。运作模式区分为 Continuous mode 与 Quiet mode；Continuous mode 下 Start Frame 来源不受限，Quiet mode 下只有 Host 能产生 Start Frame 信号。

通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

Serialized IRQ Decode Settings

- **CLOCK:** PCI Clock 信号通道。
- **IRQSER:** IRQSER 信号通道。
- **Normal:** 将同一个 Frame 的信号展开在同一行。Default 为选取此模式。
  - **Show repeat frame:** 显示重复信号。勾选时**字段启用（Enable）**（仅 Normal 模式可用）。Default 为**未勾选**（隐藏重复信号）。
- **Advance:** 将一个 Frame 中所有 IRQ／Data 信号摊开在不同行。
- **High Active:** 调整数值判断条件为 High Active。勾选时**字段启用（Enable）**。Default 为**未勾选**。

Normal：隐藏重复信号（Default）

Normal：显示重复信号

Advance：IRQ／Data 分列显示

## Result

Normal mode（隐藏重复信号）：

Normal mode（隐藏重复信号）

Normal mode（显示重复信号）：

Normal mode（显示重复信号）

Advance mode：

Advance mode
