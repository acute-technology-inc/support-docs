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

**Error 栏：** 列出封包的错误，多个错误以逗号隔开；同样的错误在波形区以红色显示。

| 文字           | 含义                                                             |
| -------------- | ---------------------------------------------------------------- |
| `NACK`         | 地址或数据没有被接受                                             |
| `T-bit parity` | 写入时 T 位的奇偶校验错误                                        |
| `PEC`          | 封包校验码与计算值不同                                           |
| `No PEC`       | 封包在 PEC 之前结束                                              |
| `HeaderVer`    | 头部版本不是 1                                                   |
| `PktSeq`       | 封包序号不是同一条消息的下一号                                   |
| `No SOM`       | 后续封包找不到所属的消息：同一组 EID、TO、Msg Tag 的消息已经结束 |
| `MIC`          | NVMe-MI 消息的完整性校验码错误                                   |
| `IBI MDB`      | 带内中断的必要数据字节不是 AEh                                   |

- 采集在封包结束前停止时，PEC 栏显示 `(no STOP)`，这不算错误。
- 消息中有封包损坏而没有重发，或缺少封包时，不检查该消息的 MIC。
- 地址表里的地址都当成 MCTP 器件解码。其他种类的器件用到其中的地址时，它的传输会显示错误，请把该地址从表中移除。
- 读取时设备因为没有封包可发而不接受地址，MsgType 栏显示 `NACK`，这不算错误。
