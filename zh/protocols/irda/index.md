# IrDA (Infrared Data Association)

IrDA（Infrared Data Association）于 1993 年由 HP、IBM、Sharp、SONY 等 50 家厂商在美国建立标准的红外光无线传输，为点对点的传输方式。

**Mode** 或传输速率设错会解码失败。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

IrDA Decode Settings

- **参数设置:** 设置待测物上信号端接在逻辑分析仪的通道编号。
- **波形反转 (Invert Waveform):** 将波形进行反转后再解码。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
- **模式 (Mode):**
  - **SIR:** 切换成 SIR 模式后，输入传输速率即完成设置。此时 SIR 速率**栏位启用（Enable）**、HDLC 速率**栏位停用（Disable）**。
  - **HDLC:** 切换成 HDLC 模式后，输入传输速率即完成设置。此时 HDLC 速率**栏位启用（Enable）**、SIR 速率**栏位停用（Disable）**。
  - **4PPM (FIR):** Default 为选取此模式。此时 SIR／HDLC 速率栏位皆**栏位停用（Disable）**。

## Result

IrDA 解码结果
