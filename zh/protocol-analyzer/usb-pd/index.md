# USB PD (USB Power Delivery)

USB PD 协议分析设置。通道区域的产品差异请见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/settings/index.md)。

## Supported Models

### TravelBus

TB1000 仅于 Plus 系列支持, TB2000/TB3000 仅于 B 系列支持

### LA3000/LA4000

LA3000 除了 F 系列外都支持, LA4000 全系列都支持

### TravelLogic

TL3000/TL4000 全系列都支持

### BusFinder

BF6000 仅于 B 系列支持, BF7000 全系列都支持

### Protocol Exerciser

PX2816B 支持

### MSO2000/3000

MSO1000/MSO2000 16 通道机种支持, MSO3000 全系列都支持

### TravelScope 3000

TS3000 全系列都支持

## Settings

USB PD Protocol Analyzer 设置(TravelLogic 系列)

- **设定:**
  - **Data Rate:** USB PD BMC 比特率，单位 Kbps。设错会解码错位。Default 为 **600** Kbps。
  - **VDM:** 启用 Vendor Defined Message(VDM)自定义解码清单。勾选后 **Edit...**/**更新列表** 栏位启用(Enable)；未勾选时**栏位停用(Disable)**。Default 为**未勾选**。
  - **Edit...**: 编辑 VDM 清单(仅 VDM 勾选时可用)。
  - **更新列表**: 重新加载 VDM 清单(仅 VDM 勾选时可用)。
