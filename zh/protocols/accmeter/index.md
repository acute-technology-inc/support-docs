# AccMeter (Accelerometer)

Accelerometer（AccMeter）总线分析提供 SPI 通信接口加速度计解码，可进一步计算平均并绘制走势曲线图方便观测。

通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

AccMeter Decode Settings

- **通道设置:**
  - **CS:** Chip Select 通道。
  - **CLK:** Clock 通道。
  - **SDI:** Data 输入脚位。
  - **SDO:** Data 输出脚位。
- **触发沿设置:**
  - **CS:** Chip Select 有效电平（Active Low／Active High）。Default 为 **Active Low**。
  - **SDI:** 在 Clock 的 Rising／Falling 采集数据。Default 为 **Rising**。
  - **SDO:** 在 Clock 的 Rising／Falling 采集数据。Default 为 **Rising**。
- **型号:** 选择加速度计 IC 型号。Default 为 **LIS2DH**。
- **初始 Full-Scale:** 解码开始时的 Full-Scale。Default 为该型号第一个选项（LIS2DH 为 **2**）。
- **显示设置:**
  - **曲线图 (Plot):** 以时间与加速度值绘制曲线。勾选时**栏位启用（Enable）** X／Y／Z。Default 为**未勾选**（X／Y／Z Default 为 勾选）。
  - **高级解码:** 开启地址、数值换算。勾选时**栏位启用（Enable）**平均值相关字段。Default 为**勾选**。
  - **计算平均值:** 开启平均统计（范围 ±255 笔）。勾选时**栏位启用（Enable）**。Default 为**未勾选**。

## Result

标准解码功能：

AccMeter 标准解码

高级解码＋曲线图绘制：

AccMeter 高级解码与曲线图
