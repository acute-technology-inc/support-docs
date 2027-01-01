# LIN (Local Interconnect Network)

LIN 协议分析设置。通道区域的产品差异请见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/settings/index.md)。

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

LIN Protocol Analyzer 设置(TravelLogic 系列)

- **设定:**
  - **Baud Rate:** 波特率(单位 bps)。设错会整段解码错乱；可从清单选择，部分画面另有波形辅助侦测波特率。Default 为 **9600**。
  - **Checksum:** 校验方式。**Normal**(经典校验)/**Enhanced**(加强校验，含 protected ID)。设错可能出现 Checksum 错误。Default 为 **Normal**。
  - **Polarity:** 输入极性(Low input/High input)。设错会把位准判反。Default 为 **Low input**。
  - **LIN 版本:** LIN 规格版本(V1.3/V2.2)。Default 为 **V2.2**。
