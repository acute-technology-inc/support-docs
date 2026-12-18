# APML (Advanced Platform Management Link)

APML（Advanced Platform Management Link）总线通讯协议由 AMD 所制定，是一种频外（out-of-band）的电源管理与系统可靠度机制；此技术在 6 核心 Opteron 处理器平台才具备。

通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

APML Decode Settings

- **通道设置:** 设置待测物上各信号端（CLK／Data）接在逻辑分析仪的通道编号。
- **8-bit addressing (Include R/W in Address):** 显示 8 位宽度地址（7 位地址加上 1 位 Rd／Wr）。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
- **PEC:** Packet Error Check。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
- **Ignore Glitch:** 分析时忽略因跳变过缓所造成的噪声。勾选时**栏位启用（Enable）**。Default 为**未勾选**。

## Result

APML 解码结果
