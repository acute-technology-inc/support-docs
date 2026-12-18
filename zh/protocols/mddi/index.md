# MDDI (Mobile Display Digital Interface)

Mobile Display Digital Interface（MDDI）是高通在 2004 年针对移动式穿戴装置发表的显示屏通讯协议，相较于传统通讯模式为高速且低功耗的方案，主要应用于手机中作为 CPU 和显示屏之间的通信。数据源根据 VESA Mobile Display Digital Interface Standard Version 1.2，目前仅支持 Type I 的传输模式解码分析。

**STB**／**D0+/-** 接错或 D0 来源选错会解码失败。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

MDDI Decode Settings

- **通道设置:**
  - **MDDI STB:** MDDI Strobe 通道。
  - **MDDI D0+/-:** MDDI Data 0 通道。可选择数据来自 D0+ 或 D0−。Default 为 **MDDI D0 +**。

## Result

MDDI 解码结果
