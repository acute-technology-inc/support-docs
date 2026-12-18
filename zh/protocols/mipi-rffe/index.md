# MIPI RFFE 3 (MIPI RF Front-End Control Interface)

MIPI RFFE（RF Front-End Control Interface）是一种专门针对当前及未来移动无线系统在射频（RF）前端控制设备的总线接口规范。

**SCLK**／**SDATA** 接错会解码失败。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

Protocol Trigger 说明：[MIPI RFFE Trigger](https://acute-technology-inc.github.io/support-docs/zh/trigger/mipi-rffe/index.md)

## Decode Settings

MIPI RFFE Decode Settings

- **通道设置:** 设置 SCLK 及 SDATA 的信号通道。
- **Operation:** 可以设置为 Read 或 sRead。（Default 按钮不重置此字段。）
- **User Define Slave ID:** 可以添加自定义的 Slave ID。勾选时**栏位启用（Enable）**。（Default 按钮不重置此字段。）
- **Only Display Raw Data in Data Column:** 数据列仅显示原始数据。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
- **Save Protocol Data for Acute Data Generator (.PDT):** 将解析结果转存为 .PDT 文件供 Acute Data Generator 使用。勾选时**栏位启用（Enable）**。Default 为**未勾选**。

## Result

MIPI RFFE 解码结果
