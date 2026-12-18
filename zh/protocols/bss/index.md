# BSS (Bit Synchronous Single-wire)

Bit Synchronous Single-wire interface（BSS）同步单线接口，可直接链接车载引擎控制单元（ECU）。BSS 的目的是实时控制主要电气参数，例如电压调节与负载反应时间。

通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

BSS Decode Settings

- **通道设置:** 设置 BSS 信号通道。
- **详细报告 (Detail Report):** 针对 Byte 内容详细解析。勾选时**栏位启用（Enable）**。Default 为**勾选**。
- **初始设置 (Startup Setting):** Time Scale Select Bit 数值（0／1）。Default 为 **0**（Scale_3s）。
- **ChipSet:** 要解析的 Chipset。Default 为 **ST L9910**。

## Result

BSS 解码结果

详细报告：

BSS 详细报告
