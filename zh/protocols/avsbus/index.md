# AVSBus (Adaptive Voltage Scaling Bus)

AVSBus（Adaptive Voltage Scaling Bus）为电源管理用串行总线（常见于 PMBus Part III），用于自适应电压调节；解码可选 MData／SData 与 Spec Ver。

通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

AVSBus Decode Settings

- **通道设置:** 设置 CLK／MOSI／MISO 接在逻辑分析仪的通道编号。
- **AVSBus:** 解码数据类型（MData／SData）。Default 为 **MData**。
- **Spec Ver:** 规范版本（1.3／1.3.1／1.4／2.0）。Default 为 **1.4**。
- **Detail Report:** 在报告区显示详细信息。勾选时**栏位启用（Enable）**。Default 为**勾选**。

## Result

AVSBus 解码结果
