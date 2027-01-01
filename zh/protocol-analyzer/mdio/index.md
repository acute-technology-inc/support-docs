# MDIO (Management Data Input/Output)

MDIO 协议分析设置。通道区域的产品差异请见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/settings/index.md)。

## Supported Models

### TravelBus

TB1000/TB2000/TB3000 除了 F 系列外都支持

### LA3000/LA4000

LA3000/LA4000 仅于 B 系列支持

### TravelLogic

TL3000/TL4000 仅于 B 系列支持

### BusFinder

BF6000 仅于 B 系列支持, BF7000 全系列都支持

### Protocol Exerciser

PX2816B 支持

### MSO2000/3000

| MSO2008E | MSO2116E | MSO2116B | MSO2216B | MSO2216B+ | MSO2416B+ |
| -------- | -------- | -------- | -------- | --------- | --------- |
|          |          | ●        | ●        | ●         | ●         |

| MSO2216M+ | MSO2116E+ | MSO2116B+ |
| --------- | --------- | --------- |
| ●         |           | ●         |

MSO3000 全系列都支持

### TravelScope 3000

TS3000 全系列都支持

## Settings

MDIO Protocol Analyzer 设置(TravelLogic 系列)

- **设定:**
  - **Bypass TA (Turnaround) error:** 略过 Turnaround 阶段错误检查(部分 PHY 不严格遵守 TA 时可勾选)。Default 为**勾选**。
  - **Preamble Bits:** 前导位(Preamble)长度。Default 为 **32**。
  - **采样率:** MDIO 分析采样率(50 MHz/200 MHz)。主画面 Default **不重设**此项；新建协定预设为 **50 MHz**。
