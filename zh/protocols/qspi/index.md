# QSPI (Queued Serial Peripheral Interface)

QSPI 为 SPI 的增强版，增强 DATA 传输量；QSPI 的数据线为双向，并采用并行传输。

**CS**、**Latch Edge**、**Bus Width** 或位序设错会解码失败。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

QSPI Decode Settings

- **通道设置:**
  - **CS:** Chip select。启用后于 CS 有效边沿开始采集。勾选时**栏位启用（Enable）**。Default 为**勾选**，**Low Active**。
  - **CLK:** DUT 的 Clock 通道。
  - **D0–D7:** 数据通道（数量依 Bus Width）。
- **Mode:** CMD+ADDR／CMD／DATA。Default 为 **CMD+ADDR**。
- **Significant Bit (D0)／CMD MSB:** 数据（与 CMD）排列为 MSB 或 LSB。以 Bus Width = 4 MSB 为例：D0 D1 D2 D3…；LSB：D3 D2 D1 D0…。Default 为 **MSB**。
- **Latch Edge:** Rising／Falling／Both。Default 为 **Rising**。
- **Bus Width:** 数据线 1／2／4／8。Default 为 **4**。
- **Report Column:** 报告区 8／16 列。Default 为 **8**。
- **Image Restoration:** 将解析波形另存为图片，可额外读取配置文件。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
- **User Define Format:** 用户自定义解析格式，可额外读取配置文件。勾选时**栏位启用（Enable）**。Default 为**未勾选**。Image Restoration 与 User Define Format 不可同时启用。

## Result

QSPI 解码结果
