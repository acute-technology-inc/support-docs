# HID over I2C (Human Interface Device over I2C)

HID over I2C 协议分析设置。通道区域的产品差异请见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/settings/index.md)。

## Supported Models

### TravelBus

TB1000/TB2000/TB3000 除了 F 系列外都支持

### LA3000/LA4000

LA3000 仅于 B/Plus 系列支持, LA4000 全系列都支持

### TravelLogic

TL3000 仅于 B 系列支持, TL4000 全系列都支持

### BusFinder

BF6000 仅于 B 系列支持, BF7000 全系列都支持

### Protocol Exerciser

PX2816B 支持

### MSO2000/3000

MSO1000/MSO2000 16 通道机种支持, MSO3000 全系列都支持

### TravelScope 3000

TS3000 全系列都支持

## Settings

HID over I2C Protocol Analyzer 设置(TravelLogic 系列)

- **设定:**
  - **7-bit addressing:** 地址模式(7-bit addressing/8-bit addressing (Include R/W in Address)/10-bit addressing)。设错会解错 HID 从属地址。Default 为 **7-bit addressing**。
