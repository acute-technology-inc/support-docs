# M-PESTI (Modular-Peripheral Sideband Tunneling Interface)

M-PESTI 是 “Modular Peripheral Sideband Tunneling Interface” 的缩写，即模块化外设边带隧道接口。它是一个知识产权（IP）内核，用于在系统启动之前进行外设的早期检测和属性收集。

M-PESTI 支持与启动端（Initiator）命令和目标端（Target）响应结构的双向通信。

Virtual Wire Byte 数量设错会导致详细解析错误。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

M-PESTI Decode Settings

- **通道设置:** 指定 M-PESTI 信号通道。
- **Virtual Wire 初始设置:**
  - **Initiator to Target:** 设置 Initiator 会发送给 Target 的 Byte 数量（不包含 Virtual Wire Command）。Default 为 **1**。
  - **Target to Initiator:** 设置 Target 回复给 Initiator 的 Byte 数量。Default 为 **1**。
- **详细报告:** 针对 Byte 的内容详细解析。勾选时**栏位启用（Enable）**。Default 为**勾选**。

## Result

M-PESTI 解码结果

详细报告

详细报告
