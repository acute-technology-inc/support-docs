# HID over I2C (Human Interface Device over I2C)

HID over I2C 協定分析設定。通道區域的產品差異請見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/settings/index.md)。

## Supported Models

### TravelBus

TB1000/TB2000/TB3000 除了 F 系列外都支援

### LA3000/LA4000

LA3000 僅於 B/Plus 系列支援, LA4000 全系列都支援

### TravelLogic

TL3000 僅於 B 系列支援, TL4000 全系列都支援

### BusFinder

BF6000 僅於 B 系列支援, BF7000 全系列都支援

### Protocol Exerciser

PX2816B 支援

### MSO2000/3000

MSO1000/MSO2000 16 通道機種支援, MSO3000 全系列都支援

### TravelScope 3000

TS3000 全系列都支援

## Settings

HID over I2C Protocol Analyzer 設定(TravelLogic 系列)

- **設定:**
  - **7-bit addressing:** 位址模式(7-bit addressing/8-bit addressing (Include R/W in Address)/10-bit addressing)。設錯會解錯 HID 從屬位址。Default 為 **7-bit addressing**。
