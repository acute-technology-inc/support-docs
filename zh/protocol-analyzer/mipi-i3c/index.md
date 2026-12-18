# MIPI I3C (MIPI I3C)

MIPI I3C 协议分析设置。通道区域的产品差异请见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/settings/index.md)。

更多应用、连接与量测说明请见 [Protocol Solution — MIPI I3C](https://acute-technology-inc.github.io/support-docs/zh/solutions/mipi-i3c/index.md)。

## Supported Models

### TravelBus

TB3000 全系列都支持

### LA3000/LA4000

LA3000/LA4000 全系列都支持

### TravelLogic

TL3000 仅于 B 系列支持, TL4000 全系列都支持

### BusFinder

BF6000 仅于 B 系列支持, BF7000 全系列都支持

### Protocol Exerciser

PX2816B 支持

### MSO2000/3000

MSO1000/MSO2000/MSO3000 全系列都支持

### TravelScope 3000

TS3000 全系列都支持

## Settings

MIPI I3C Protocol Analyzer 设置(TravelLogic 系列)

- **设定:**
  - **Startup Mode:** 设定撷取起始模式(例如 I3C SDR Mode)。
  - **Static Address:** 勾选要关注的 I3C Static Address(可全选/全清)。
- **触发设定:**
  - **触发条件:** 分 SDR Error、HDR-DDR Error、Packet 等页签；**I3C Packet** 齿轮开启 **MIPI I3C Trigger Settings**。
    - **Address:** Value、ACK、R/W(XXh/--- 表示任意值(Don't care))。
    - **Common Command Code / Transition Bit:** CCC 与 Transition Bit。
    - **Data:** Any Offset/Fixed Offset，以及资料字节条件。
    - **Default:** 还原默认触发条件。 在 **Packet → I3C Packet** 旁按齿轮开启此视窗: 可设定 Address(Value/ACK/R/W)、CCC/Transition Bit 与 Data；XXh/--- 表示任意值(Don't care)。

MIPI I3C: MIPI I3C Trigger Settings(I3C Packet)
