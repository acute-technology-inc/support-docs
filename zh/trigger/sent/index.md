# SENT Trigger (Single Edge Nibble Transmission)

SENT 触发可根据 Simple Trigger（Enhanced／Fast／Short Start）、Error Trigger（CRC／Pause／Sync 等），或以 **Clause Trigger** 比对 Slow／Fast Channel **数据样式**。

见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/trigger/settings/index.md)；语句式触发见 [Clause Trigger](https://acute-technology-inc.github.io/support-docs/zh/trigger/introduction/clause-trigger/index.md)。

Protocol Decode 说明：[SENT](https://acute-technology-inc.github.io/support-docs/zh/protocols/sent/index.md)

## Trigger Settings

- **通道:** 设置 SENT 通道。AUX 勾选时\*\*栏位启用（Enable）\*\***未勾选**。
- **Startup:** Tick／Nibble 数／SENT 版本／CRC 版本／Pause／Message Format。Default：Tick 索引 **0**；Nibble 数索引 **5**；SENT 版本索引 **1**；CRC 版本索引 **1**；Pause 索引 **0**；Message Format 索引 **0**。
- **Simple Trigger:** Enhanced／Fast／Short Start。勾选时**栏位启用（Enable）**。Default 皆为**未勾选**。
- **Error Trigger:** Enhanced／Fast／Short CRC、Pause、Sync Error。勾选时**栏位启用（Enable）**。Default 皆为**未勾选**。
- **Clause Trigger:** 详见 [Clause Trigger](https://acute-technology-inc.github.io/support-docs/zh/trigger/introduction/clause-trigger/index.md)。
- **触发条件设置区:** 可设 Slow Channel 的 Message ID／Data，或 Fast Channel 细项。Slow Channel 仅在 Message 为 Short／Enhance 时有效；Fast Channel 仅在 Message 为 Fast 时有效。未用填 **X**／**XXh**。
