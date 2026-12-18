# Profibus (Profibus)

Profibus 协议分析设置。通道区域的产品差异请见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/settings/index.md)。

## Supported Models

### TravelBus

TB1000/TB2000/TB3000 仅于 B 系列支持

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

Profibus Protocol Analyzer 设置(TravelLogic 系列)

- **设定:**
  - **Baud Rate:** Profibus 波特率(单位 bps)。设错会整段解码错乱；可从清单选择。Default 为 **9600**。
  - **Start bit is Low**/**Start bit is High:** 起始位准位极性。设错会把帧界判反。Default 为 **Start bit is Low**。
