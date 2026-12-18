# Trigger support

Protocol Trigger (bus trigger) starts the capture on a protocol-level event: a frame, an address or data pattern, an error, or a timing violation, rather than a raw signal edge.

The analyzers can trigger on the protocols listed below. A protocol that is not on this list has a Decode & settings page but no Trigger & settings page, and cannot currently be triggered on.

- How triggering works: [Pre/Post/Delay trigger and Pass Count](https://acute-technology-inc.github.io/support-docs/trigger/introduction/index.md).
- Building conditions: [Clause Trigger](https://acute-technology-inc.github.io/support-docs/trigger/introduction/clause-trigger/index.md) and [Parallel Clause Trigger](https://acute-technology-inc.github.io/support-docs/trigger/introduction/parallel-clause-trigger/index.md).
- Shared rules: [Trigger settings reference](https://acute-technology-inc.github.io/support-docs/trigger/settings/index.md) covers channel assignment, `XXh` / `X` don't-care values, and the field enable/disable convention.

## Protocols with a trigger page

| Protocol                  | Trigger settings                                                                                      | Decode settings                                                                                 |
| ------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| 10BASE-T1S                | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/10base-t1s/index.md)            | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/10base-t1s/index.md)     |
| BiSS-C                    | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/biss-c/index.md)                | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/biss-c/index.md)         |
| CAN FD                    | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/can-fd/index.md)                | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/can-fd/index.md)         |
| DALI                      | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/dali/index.md)                  | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/dali/index.md)           |
| DisplayPort AUX           | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/dp-auxch/index.md)              | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/dp-auxch/index.md)       |
| eSPI                      | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/espi/index.md)                  | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/espi/index.md)           |
| HID over I2C              | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/hid-over-i2c/index.md)          | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/hid-over-i2c/index.md)   |
| HyperBus                  | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/hyperbus/index.md)              | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/hyperbus/index.md)       |
| I2C                       | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/i2c/index.md)                   | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/i2c/index.md)            |
| I2S                       | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/i2s/index.md)                   | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/i2s/index.md)            |
| LIN                       | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/lin/index.md)                   | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/lin/index.md)            |
| LPC                       | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/lpc/index.md)                   | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/lpc/index.md)            |
| MDIO                      | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/mdio/index.md)                  | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/mdio/index.md)           |
| MII / RMII / RGMII / GMII | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/mii/index.md)                   | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/mii/index.md)            |
| Mini / Micro LED          | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/mini-micro-led/index.md)        | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/mini-micro-led/index.md) |
| MIPI I3C                  | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/mipi-i3c/index.md)              | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/mipi-i3c/index.md)       |
| MIPI RFFE                 | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/mipi-rffe/index.md)             | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/mipi-rffe/index.md)      |
| MIPI SPMI                 | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/mipi-spmi/index.md)             | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/mipi-spmi/index.md)      |
| MMC / eMMC                | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/mmc-emmc/index.md)              | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/mmc-emmc/index.md)       |
| SD / eMMC (data)          | [Data trigger](https://acute-technology-inc.github.io/support-docs/trigger/mmc-emmc-data/index.md)    | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/mmc-emmc/index.md)       |
| Modbus                    | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/modbus/index.md)                | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/modbus/index.md)         |
| NAND Flash                | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/nand-flash/index.md)            | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/nand-flash/index.md)     |
| PMBus                     | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/pmbus/index.md)                 | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/pmbus/index.md)          |
| PROFIBUS                  | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/profibus/index.md)              | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/profibus/index.md)       |
| SENT                      | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/sent/index.md)                  | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/sent/index.md)           |
| Serial Flash / SPI NAND   | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/serial-flash-spi-nand/index.md) | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/serial-flash/index.md)   |
| SMBus                     | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/smbus/index.md)                 | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/smbus/index.md)          |
| SPI                       | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/spi/index.md)                   | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/spi/index.md)            |
| UART                      | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/uart/index.md)                  | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/uart/index.md)           |
| USB 1.1                   | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/usb1-1/index.md)                | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/usb1-1/index.md)         |
| USB Power Delivery        | [Trigger](https://acute-technology-inc.github.io/support-docs/trigger/usb-pd/index.md)                | [Decode](https://acute-technology-inc.github.io/support-docs/protocols/usb-pd/index.md)         |
