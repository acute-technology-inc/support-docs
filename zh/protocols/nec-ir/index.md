# NEC IR (NEC Infrared Transmission Protocol)

NEC IR（NEC Infrared Transmission Protocol）为常见红外线遥控编码协议之一，用于遥控器与接收端之间的红外线传输。

Extended／比特顺序设错会使 Address／Command 字段解读错误。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

NEC IR Decode Settings

- **参数设置:** 设置 NEC 信号接在 LA 的通道编号。
- **选项:**
  - **启用 Extended 模式:** 启用时会将 /Address 与 Address 合并为 16-bit Address，并将 /Command 与 Command 合并为 16-bit Command。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
  - **Report 不显示 Idle:** 勾选后报告区不显示 Idle，方便观察分析结果。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
  - **高低比特互换:** 将数据由 LSB First 改为 MSB First。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
  - **Ignore glitch:** 忽略 glitch。勾选时**栏位启用（Enable）**。Default 为**未勾选**。

## Result

NEC IR 解码结果
