# SSI (Synchronous Serial Interface)

串行同步接口，常应用于无线通信传输。典型信号含串行时钟（SCK）、帧同步（FS）、数据发送（TD）与数据接收（RD）。传输模式可为一般模式（Normal）或网络模式（Network）。

**Mode**／**数据方向**设错会使帧判读错误。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

SSI Decode Settings

- **通道设置:** 设置待测物上各个信号端接在逻辑分析仪的通道编号。
- **模式:** 一般（Normal）或网络（Network）。Default 为 **Normal**。
- **数据方向:** 发送（Tx）或接收（Rx）。Default 为 **Tx**。
- **将无意义的数据合并:** 合并连续未知数据。仅在网络接收模式时**栏位启用（Enable）**；其余情况**栏位停用（Disable）**。Default 为**栏位停用（Disable）**。

## Result

SSI 解码结果
