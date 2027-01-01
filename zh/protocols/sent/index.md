# SENT (Single Edge Nibble Transmission)

SENT（Single Edge Nibble Transmission）为车用电子常用通讯协议，用于传感器与 ECU 之间的数据传输（例如轮速、位置传感器等），可在有限带宽下维持高精度传送。

**Clock Tick**／**Tolerance**／**# of Nibbles**／**SENT Version** 或 **Message** 格式与装置不符时会译码失败。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

Protocol Trigger 说明：[SENT Trigger](https://acute-technology-inc.github.io/support-docs/zh/trigger/sent/index.md)

## Decode Settings

SENT Decode Settings

- **Channel:** 指定 SENT 数据信号通道。
- **Startup:** 译码前的启动／时序与格式设置。
  - **Clock Tick:** Tick 时间（µs）。Default 为 **3 us**。
  - **Tolerance:** Tick 容许误差（%）。Default 为 **20%**。
  - **# of Nibbles:** Data nibble 数量（1–8）。Default 为 **6**。
  - **Polarity:** Idle Low／Idle High。Default 为 **Idle High**。
  - **SENT Version:** 2008／2010／2016。Default 为 **2010/2016**。选 2008 时 Pause／CRC 字段停用（Disable）。
  - **Pause:** OFF／ON（SENT 2010／2016）。Default 为 **OFF**。
  - **Message:** Fast Channel／Short Channel／Enhanced Serial。Default 为 **Fast Channel**。
  - **CRC:** Legacy／Recommended（SENT 2010／2016）。Default 为 **Recommended**。
