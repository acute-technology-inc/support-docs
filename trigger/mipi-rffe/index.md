# MIPI RFFE Trigger (MIPI RF Front-End Control Interface)

MIPI RFFE trigger supports Error Trigger (Start / End of frame, Bus Park Cycle, Parity / Frame Error) and **Clause Trigger** pattern match on Command type, Address, and Data.

See [Settings](https://acute-technology-inc.github.io/support-docs/trigger/settings/index.md) and [Clause Trigger](https://acute-technology-inc.github.io/support-docs/trigger/introduction/clause-trigger/index.md).

## Trigger Settings

MIPI RFFE Trigger Settings

- **Channel:** Assign **SCLK** and **SDATA**.
- **Error Trigger:** Start of frame / End of frame / Bus Park Cycle / Parity Error / Frame Error. Field enabled (Enable) when selected. Default: all **cleared**.
- **Clause Trigger:** See [Clause Trigger](https://acute-technology-inc.github.io/support-docs/trigger/introduction/clause-trigger/index.md).
- **State:** Per-level conditions; set Command type and enter Address / Data as a **data pattern**; **XXh** / **X** = Don't care.

## See also

- [MIPI RFFE — Protocol Analyzer settings](https://acute-technology-inc.github.io/support-docs/protocol-analyzer/mipi-rffe/index.md)
