# DMX512 (Digital Multiplex)

DMX512 由 USITT（美国剧院技术协会）发展，用于从控制台控制调光器；按 EIA/TIA-485 标准控制舞台灯具。

**Baud Rate** 设错会解码失败；可先用 **自动检测波特率**。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

DMX512 Decode Settings

- **通道设置:** 指定待测物上的信号端接在逻辑分析仪的通道。
- **自动检测波特率:** 自动检测波特率。勾选时**栏位启用（Enable）**，手动波特率**栏位停用（Disable）**。Default 为**勾选**。未勾选时\*\*栏位启用（Enable）\*\*可自行设置波特率；Default 手动值为 **250000**。

## Result

报告区结果以灰度显示，数值越大灰度颜色越浅。

DMX512 解码结果（灰度）
