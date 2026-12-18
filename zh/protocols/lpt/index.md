# LPT (Parallel Port)

LPT（Line Printer Terminal Port）自 1980 年代起常见于个人电脑并行接口，主要连接打印机等设备。本解码仅支持 EPP Mode。

**/nInit**／**/nIntr** 未勾选时**栏位启用（Enable）**该通道**栏位停用（Disable）**。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

LPT Decode Settings

- **Data0 (LSB):** 共 8 个 Data 通道；只需设置 LSB，其余由程序自动扩增。
- **/nWrite:** 标示数据传输方向。
- **/nWait:** 通知传输已完成。
- **/nDStrb:** 标示目前传输的是数据。
- **/nAStrb:** 标示目前传输的是地址。
- **/nInit:** 通知 LPT 回到兼容模式；可选。勾选时**栏位启用（Enable）**通道选择。Default 为**未勾选**。
- **/nIntr:** 中断信号；可选。勾选时**栏位启用（Enable）**通道选择。Default 为**未勾选**。
- **Report:** 报告类型选项。勾选时**栏位启用（Enable）**。Default 为**未勾选**。

## Result

LPT 解码结果
