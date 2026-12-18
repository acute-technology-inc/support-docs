# USB PD 3 (USB Power Delivery)

USB PD（Power Delivery）采用 BMC（Biphase Mark Coding），用于笔记本／平板／手机／移动电源等 Type-C 装置供电或充电，最大功率可达 240 W。

CC 通道或 VDM 配置文件错误会影响解码与厂商自定义消息显示。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

Protocol Trigger 说明：[USB Power Delivery Trigger](https://acute-technology-inc.github.io/support-docs/zh/trigger/usb-pd/index.md)

## Decode Settings

USB PD Decode Settings

- **通道设置:** 选择 Configuration Channel（CC）的 \*\*CC1\*\*／\*\*CC2\*\*。
- **VDM:** 勾选即**栏位启用（Enable）** Vendor Defined Message，读取配置文件中 Structured VDM 的 SVID／Command；可编辑／刷新。格式见下与图。

VDM 配置文件格式

- VDM 最多 32 个（##VDM1～##VDM32）；列首 `##XXX` 为关键字，请勿在他处使用。每个 VDM 由 Header 与对应 VDO 组成。
- Header 以两个 `#Header` 包住 SVID／Command。例：`Bits<31:16>,8087,Intel Vendor-defined message`；`Bits<4:0>,10,DISCOVER_BUTTONS`。
- VDO 以 `#VDO 1`、`#VDO 2`… 包住响应位说明。其他 Command（如 1Ch）可另开 ##VDM 块。
- **波形显示 5b 数值:** 勾选时**栏位启用（Enable）**由 4b 切换为 5b。Default 为**未勾选**。
- **Details Report:** 对 Data Obj(s) 做更详细的 bit 解析。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
- **Preamble 32b:** Default 为**未勾选**。

## Result

USB PD 解码结果
