# MCTP over SMBus/I2C (Management Component Transport Protocol over SMBus/I2C)

MCTP（Management Component Transport Protocol）over SMBus/I²C 是 DMTF 制定的管理通信协议，允许管理控制器（如 BMC、EC、NIC）通过 SMBus 或 I²C 通信，用于设备监控、远程管理、电源与散热控制等，常见于服务器、嵌入式系统与硬件监控。

SMBus 与 I²C 使用相同的电气总线与相同的 MCTP 绑定，因此由同一组解码覆盖；无论总线标示为 SMBus 或 I²C，都选用此解码。

MCTP 为传输层无关协议，可在 PCIe、I²C、SMBus、I3C、UART、Ethernet 等接口运行。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

MCTP over SMBus/I2C Decode Settings

- **Channel:** 指定 SCL／SDA 接在逻辑分析仪的通道。
- **Destination Address Configuration:** 设置器件地址及其对应通信协议（可打开地址表；Default 会还原规格Default 地址阶梯）。
- **Advanced Decode Setting:** 显示原始 data 的详细含义。各协议勾选时**栏位启用（Enable）**进阶解码。Default：Control／PLDM／NCSI／Ethernet／SPDM 为**未勾选**。
  - Control／PLDM／NCSI／Ethernet／NVME／SPDM／Vendor PCI／Vendor IANA
- **SPDM Startup Setting:** SPDM 启动参数。Default：Signature (S) **256**、HashCnt (H) **2**、Ext-AsymCnt (A) **1**、Ext-HashCnt (E) **1**。

## Result

MCTP over SMBus/I2C 解码结果

**Error 栏：** 列出封包的错误，多个错误以逗号隔开；同样的错误在波形区以红色显示。

| 文字        | 含义                                                             |
| ----------- | ---------------------------------------------------------------- |
| `NACK`      | 地址或数据没有被接受                                             |
| `PEC`       | 封包校验码与计算值不同                                           |
| `No PEC`    | 封包在 PEC 之前结束                                              |
| `ByteCount` | Byte Count 字段与实际字节数不同                                  |
| `CMD code`  | 命令码不是 0Fh                                                   |
| `SlaveAddr` | 源地址字节的 bit 0 不是 1                                        |
| `HeaderVer` | 头部版本不是 1                                                   |
| `PktSeq`    | 封包序号不是同一条消息的下一号                                   |
| `No SOM`    | 后续封包找不到所属的消息：同一组 EID、TO、Msg Tag 的消息已经结束 |
| `MIC`       | NVMe-MI 消息的完整性校验码错误                                   |

- 采集在封包结束前停止时，PEC 栏显示 `(no STOP)`，这不算错误。
- 消息中有封包损坏而没有重发，或缺少封包时，不检查该消息的 MIC。
- 地址表里的地址都当成 MCTP 器件解码。其他种类的器件用到其中的地址时，它的传输会显示错误，请把该地址从表中移除。
