# MIPI RFFE Trigger (MIPI RF Front-End Control Interface)

MIPI RFFE 触发可根据 Error Trigger（Start／End of frame、Bus Park Cycle、Parity／Frame Error），或以 **Clause Trigger** 比对 Command type、Address 与 Data。

见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/trigger/settings/index.md)、[Clause Trigger](https://acute-technology-inc.github.io/support-docs/zh/trigger/introduction/clause-trigger/index.md)。

Protocol Decode 说明：[MIPI RFFE](https://acute-technology-inc.github.io/support-docs/zh/protocols/mipi-rffe/index.md)

## Trigger Settings

MIPI RFFE Trigger Settings

- **Channel:** 设置 **SCLK**、**SDATA** 通道。
- **Error Trigger:** Start of frame／End of frame／Bus Park Cycle／Parity Error／Frame Error。勾选时**栏位启用（Enable）**。Default 皆为**未勾选**。
- **Clause Trigger:** 详见 [Clause Trigger](https://acute-technology-inc.github.io/support-docs/zh/trigger/introduction/clause-trigger/index.md)。
- **触发条件设置区:** 显示各层级条件；可设置 Command type，以**数据样式**输入 Address／Data，**XXh**／**X**＝Don't care。
