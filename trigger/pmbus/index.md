# PMBus Trigger (Power Management Bus)

PMBus trigger supports Simple Trigger frame events, **Check PEC**, Group Command, and **Clause Trigger** on Address / Command / Data. TravelBus may offer a dedicated port.

See [Settings](https://acute-technology-inc.github.io/support-docs/trigger/settings/index.md) and [Clause Trigger](https://acute-technology-inc.github.io/support-docs/trigger/introduction/clause-trigger/index.md).

## Trigger Settings

PMBus Trigger (LA)

PMBus Trigger (TravelBus; extra channel source)

TravelBus adds channel-source options for PMBus because of its I2C-oriented ports.

- **Channel:** I2C port or LA. Default is **LA** port.
- **Simple Trigger:** Start / Restart / Stop / ACK / NACK. Default: all **cleared**.
- **Check PEC:** PEC-related trigger. Default: **cleared**.
- **Group Command:** Default: **None**.
- **Clause Trigger:** See [Clause Trigger](https://acute-technology-inc.github.io/support-docs/trigger/introduction/clause-trigger/index.md).
- **State:** Enter Address, Command, Data as a **data pattern**, or leave X / **XXh**.
  - Data up to 4 bytes; unused = **XXh**. Hex ends with h, binary with b.
  - **Offset:** Any Offset / Fixed Offset.

## See also

- [PMBus — Protocol Analyzer settings](https://acute-technology-inc.github.io/support-docs/protocol-analyzer/pmbus/index.md)
