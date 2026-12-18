# PECI 3.0 (Platform Environment Control Interface)

PECI（Platform Environment Control Interface）是由英特尔（Intel）开发的总线，应用于硬件监测控制芯片，包括电压、温度、系统异常等监测。

报告模式与 SYNC 选项影响报告细节。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

PECI Decode Settings

- **通道设置:** Data：PECI 数据通道。
- **报告格式:** 一般／进阶模式；进阶模式会显示较仔细的信息。Default 为 **一般**。
- **Do not detect SYNC frame:** 不侦测 SYNC frame。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
- **Do not compare SYNC packets:** 不比对 SYNC packets。勾选时**栏位启用（Enable）**。Default 为**未勾选**。

## Result

一般模式下的报告显示

一般模式下的报告显示

进阶模式下的报告显示

进阶模式下的报告显示
