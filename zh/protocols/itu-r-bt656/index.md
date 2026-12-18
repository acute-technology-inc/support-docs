# ITU-R BT.656 (CCIR656)

ITU-R BT.656（CCIR656）由国际电信联盟无线电通信组（ITU-R）制定，为影像视频信号数据格式。采用 YUV 颜色编码（亮度与两组色差），相较 RGB 带宽较小。

**Data Bits** 或通道指派与来源不符时会解码失败。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

ITU-R BT.656 Decode Settings

- **通道设置:** 设置待测物上各个信号端接在逻辑分析仪的通道编号。
- **Data Bits:** Data 通道数量（8／10）。Default 为 **8**。选 8-bit 时 D8／D9**栏位停用（Disable）**；选 10-bit 时 D8／D9**栏位启用（Enable）**。
- **Save Raw Data:** 将分析结果存成 .bin 文件。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
