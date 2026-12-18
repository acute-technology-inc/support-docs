# EDID (Extended Display Identification Data)

EDID（Extended Display Identification Data）以 I2C 为基础，经 DDC 线传输显示器识别信息；HDMI、DVI、VGA 等接口均支持此协议。

**Address Mode** 或 **SCL**／**SDA** 设错会解码失败。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

EDID Decode Settings

- **SCL:** 指定 I2C 时钟（SCL）通道。
- **SDA:** 指定 I2C 数据（SDA）通道。
- **Address Mode:**
  - **7-Bit Addressing:** 显示 7-bit 地址。
  - **8-Bit Addressing (Include R/W in address):** 将 R／W 并入地址，以 8-bit 显示。Default 为选取此模式。
- **Ignore glitch:** 忽略因缓慢转态产生的毛刺。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
- **Statistics Mode:** 按寄存器地址顺序汇总所有数据帧至报告。勾选时**栏位启用（Enable）**。Default 为**未勾选**。

## Result

EDID 解码结果
