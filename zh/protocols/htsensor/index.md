# HTSensor (Humidity & Temperature sensor)

HTSensor 是一种专门用于测量和监控环境条件的传感器。它通常可以测量与环境相关的参数，如温度和湿度，并提供相应的数据给系统或设备进行处理或控制。这种传感器广泛应用于各种设备和系统中，例如智能家居、自动化系统、气候控制系统、医疗装置等。

**Model** 或时序参数与实际芯片不符时会解码失败。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

HTSensor Decode Settings

- **Data:** 设置待测物上信号端接在逻辑分析仪的通道编号。
- **芯片设置:** 设置支持的芯片型号，或由用户自定义芯片参数细节。
  - **Model:** 芯片型号（AM2120／AM2320／CHTA30／DHT11／Custom）。Default 为 **AM2120**。选 **Custom** 时时序与 Calculate Type**栏位启用（Enable）**；其他型号时相关栏位\*\*栏位停用（Disable）\*\*并载入该型号参数。
  - **Display:** 温度显示单位。Default 为 **Celsius**。
  - **Tolerance:** 容许误差百分比。Default 为 **0%**。
  - **Calculate Type:** 温湿度计算方式。Default 随 Model 载入（AM2120 为 **(High Low) / 10**）。

## Result

HTSensor 解码结果
