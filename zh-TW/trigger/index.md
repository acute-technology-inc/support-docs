# 觸發支援

協定觸發（匯流排觸發）會在協定層級的事件發生時開始擷取：一個訊框、一組位址或資料樣式、一個錯誤，或一次時序違規，而非原始訊號的邊緣。

分析儀可對下列協定進行觸發。不在此清單上的協定有 解碼與設定 頁面，但沒有 觸發與設定 頁面，目前無法對其觸發。

- 觸發如何運作：[前置／後置／延遲觸發與 Pass Count](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/introduction/index.md)。
- 建立條件：[Clause Trigger](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/introduction/clause-trigger/index.md) 與 [Parallel Clause Trigger](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/introduction/parallel-clause-trigger/index.md)。
- 共通規則：[觸發設定參考](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/settings/index.md) 涵蓋通道指派、`XXh` / `X` 不理會值，以及欄位啟用／停用慣例。

## 具備觸發頁面的協定

| 協定                      | 觸發設定                                                                                                 | 解碼設定                                                                                            |
| ------------------------- | -------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| 10BASE-T1S                | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/10base-t1s/index.md)            | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/10base-t1s/index.md)     |
| BiSS-C                    | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/biss-c/index.md)                | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/biss-c/index.md)         |
| CAN FD                    | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/can-fd/index.md)                | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/can-fd/index.md)         |
| DALI                      | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/dali/index.md)                  | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/dali/index.md)           |
| DisplayPort AUX           | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/dp-auxch/index.md)              | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/dp-auxch/index.md)       |
| eSPI                      | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/espi/index.md)                  | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/espi/index.md)           |
| HID over I2C              | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/hid-over-i2c/index.md)          | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/hid-over-i2c/index.md)   |
| HyperBus                  | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/hyperbus/index.md)              | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/hyperbus/index.md)       |
| I2C                       | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/i2c/index.md)                   | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/i2c/index.md)            |
| I2S                       | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/i2s/index.md)                   | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/i2s/index.md)            |
| LIN                       | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/lin/index.md)                   | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/lin/index.md)            |
| LPC                       | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/lpc/index.md)                   | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/lpc/index.md)            |
| MDIO                      | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/mdio/index.md)                  | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/mdio/index.md)           |
| MII / RMII / RGMII / GMII | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/mii/index.md)                   | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/mii/index.md)            |
| Mini / Micro LED          | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/mini-micro-led/index.md)        | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/mini-micro-led/index.md) |
| MIPI I3C                  | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/mipi-i3c/index.md)              | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/mipi-i3c/index.md)       |
| MIPI RFFE                 | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/mipi-rffe/index.md)             | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/mipi-rffe/index.md)      |
| MIPI SPMI                 | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/mipi-spmi/index.md)             | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/mipi-spmi/index.md)      |
| MMC / eMMC                | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/mmc-emmc/index.md)              | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/mmc-emmc/index.md)       |
| SD / eMMC（資料）         | [資料觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/mmc-emmc-data/index.md)     | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/mmc-emmc/index.md)       |
| Modbus                    | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/modbus/index.md)                | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/modbus/index.md)         |
| NAND Flash                | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/nand-flash/index.md)            | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/nand-flash/index.md)     |
| PMBus                     | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/pmbus/index.md)                 | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/pmbus/index.md)          |
| PROFIBUS                  | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/profibus/index.md)              | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/profibus/index.md)       |
| SENT                      | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/sent/index.md)                  | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/sent/index.md)           |
| Serial Flash / SPI NAND   | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/serial-flash-spi-nand/index.md) | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/serial-flash/index.md)   |
| SMBus                     | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/smbus/index.md)                 | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/smbus/index.md)          |
| SPI                       | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/spi/index.md)                   | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/spi/index.md)            |
| UART                      | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/uart/index.md)                  | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/uart/index.md)           |
| USB 1.1                   | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/usb1-1/index.md)                | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/usb1-1/index.md)         |
| USB Power Delivery        | [觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/usb-pd/index.md)                | [解碼](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/usb-pd/index.md)         |
