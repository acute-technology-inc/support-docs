# I2S (Inter-IC Sound)

I2S 协议分析设置。通道区域的产品差异请见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/settings/index.md)。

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

I2S Protocol Analyzer 设置(TravelLogic 系列)

- **设定:**
  - **模式:** 音频帧格式(I2S/Left justified/TDM/PCM)。设错会对不齐字符边界。Default 为 **I2S**。
  - **Frequnecy:** 分析采样率(画面标示用字；选项如 2 MHz/10 MHz/50 MHz)。过低可能无法正确解码高速 I2S。Default 为 **2 Mhz**(清单第 1 项)。
  - **Clock:** 资料锁存边缘(Rising Latch/Falling Latch)。设错会解码错位。Default 为 **Rising Latch**。
  - **Data Bits:** 每个样本的有效位数(1~32)。Default 为 **16**。
