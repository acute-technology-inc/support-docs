# 触发支持

协议触发（总线触发）会在协议层级的事件发生时开始采集：一个帧、一组地址或数据样式、一个错误，或一次时序违规，而非原始信号的边沿。

分析仪可对下列协议进行触发。不在此列表上的协议有 解码与设置 页面，但没有 触发与设置 页面，目前无法对其触发。

- 触发如何运作：[前置／后置／延迟触发与 Pass Count](https://acute-technology-inc.github.io/support-docs/zh/trigger/introduction/index.md)。
- 建立条件：[Clause Trigger](https://acute-technology-inc.github.io/support-docs/zh/trigger/introduction/clause-trigger/index.md) 与 [Parallel Clause Trigger](https://acute-technology-inc.github.io/support-docs/zh/trigger/introduction/parallel-clause-trigger/index.md)。
- 共通规则：[触发设置参考](https://acute-technology-inc.github.io/support-docs/zh/trigger/settings/index.md) 涵盖通道指派、`XXh` / `X` 无关值，以及字段启用／停用惯例。

## 具备触发页面的协议

| 协议                      | 触发设置                                                                                              | 解码设置                                                                                         |
| ------------------------- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| 10BASE-T1S                | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/10base-t1s/index.md)            | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/10base-t1s/index.md)     |
| BiSS-C                    | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/biss-c/index.md)                | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/biss-c/index.md)         |
| CAN FD                    | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/can-fd/index.md)                | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/can-fd/index.md)         |
| DALI                      | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/dali/index.md)                  | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/dali/index.md)           |
| DisplayPort AUX           | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/dp-auxch/index.md)              | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/dp-auxch/index.md)       |
| eSPI                      | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/espi/index.md)                  | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/espi/index.md)           |
| HID over I2C              | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/hid-over-i2c/index.md)          | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/hid-over-i2c/index.md)   |
| HyperBus                  | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/hyperbus/index.md)              | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/hyperbus/index.md)       |
| I2C                       | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/i2c/index.md)                   | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/i2c/index.md)            |
| I2S                       | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/i2s/index.md)                   | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/i2s/index.md)            |
| LIN                       | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/lin/index.md)                   | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/lin/index.md)            |
| LPC                       | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/lpc/index.md)                   | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/lpc/index.md)            |
| MDIO                      | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/mdio/index.md)                  | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/mdio/index.md)           |
| MII / RMII / RGMII / GMII | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/mii/index.md)                   | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/mii/index.md)            |
| Mini / Micro LED          | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/mini-micro-led/index.md)        | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/mini-micro-led/index.md) |
| MIPI I3C                  | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/mipi-i3c/index.md)              | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/mipi-i3c/index.md)       |
| MIPI RFFE                 | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/mipi-rffe/index.md)             | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/mipi-rffe/index.md)      |
| MIPI SPMI                 | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/mipi-spmi/index.md)             | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/mipi-spmi/index.md)      |
| MMC / eMMC                | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/mmc-emmc/index.md)              | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/mmc-emmc/index.md)       |
| SD / eMMC（数据）         | [数据触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/mmc-emmc-data/index.md)     | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/mmc-emmc/index.md)       |
| Modbus                    | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/modbus/index.md)                | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/modbus/index.md)         |
| NAND Flash                | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/nand-flash/index.md)            | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/nand-flash/index.md)     |
| PMBus                     | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/pmbus/index.md)                 | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/pmbus/index.md)          |
| PROFIBUS                  | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/profibus/index.md)              | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/profibus/index.md)       |
| SENT                      | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/sent/index.md)                  | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/sent/index.md)           |
| Serial Flash / SPI NAND   | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/serial-flash-spi-nand/index.md) | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/serial-flash/index.md)   |
| SMBus                     | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/smbus/index.md)                 | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/smbus/index.md)          |
| SPI                       | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/spi/index.md)                   | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/spi/index.md)            |
| UART                      | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/uart/index.md)                  | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/uart/index.md)           |
| USB 1.1                   | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/usb1-1/index.md)                | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/usb1-1/index.md)         |
| USB Power Delivery        | [触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/usb-pd/index.md)                | [解码](https://acute-technology-inc.github.io/support-docs/zh/protocols/usb-pd/index.md)         |
