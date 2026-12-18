# MCTP over I3C (Management Component Transport Protocol over I3C)

MCTP（Management Component Transport Protocol）over I3C 允许系统管理控制器（如 BMC、EC、NIC、GPU）通过 I3C 总线通信；相较 MCTP over I2C，具较高速率、较低功耗与较灵活的设备管理。

MCTP 为传输层无关协议，可在 PCIe、I2C、I3C、UART、Ethernet 等物理层运行。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

MCTP over I3C Decode Settings

- **Channel:** 指定 SCL／SDA 接在逻辑分析仪的通道。
- **Destination Address Configuration:** 设置器件地址及其对应通信协议（可打开地址表；Default 会还原规格Default 地址阶梯）。
- **Advanced Decode Setting:** 显示原始 data 的详细含义。各协议勾选时**栏位启用（Enable）**进阶解码。Default：Control／PLDM／NCSI／Ethernet／SPDM 为**未勾选**。
  - Control／PLDM／NCSI／Ethernet／NVME／SPDM／Vendor PCI／Vendor IANA
- **SPDM Startup Setting:** SPDM 启动参数。Default：Signature (S) **256**、HashCnt (H) **2**、Ext-AsymCnt (A) **1**、Ext-HashCnt (E) **1**。

## Result

MCTP over I3C 解码结果
