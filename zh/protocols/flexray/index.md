# FlexRay

FlexRay 是车内网络标准(ISO 17458),有 A、B 两个通道,每个通道最高 10 Mbps。帧在静态段(每个时隙固定属于一个节点)与动态段(节点按需发送)中传送。本解码测量的是 FlexRay 控制器与收发器(transceiver)之间的通信层信号:**TxD + TxEN**,或 **RxD**(可加 **RxEN**)。

## Decode Settings

FlexRay Decode Settings

| 设置                   | 说明                                                                                                                                                                                                                                                                                                    | 默认                     |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------ |
| **解码模式**(通道设置) | **Communication Data (TxD):** 两个通道,测量收发器的 **TxD** 与 **TxEN**(TxEN 为低电平时发送帧)。 **Communication Data (RxD):** 测量收发器的 **RxD**,一个通道;勾选 **RxEN** 时,第二个通道接 RxEN。                                                                                                       | Communication Data (RxD) |
| **RxEN**               | 仅 RxD 模式。勾选后加入 RxEN 通道。                                                                                                                                                                                                                                                                     | 不勾选                   |
| **自动侦测 Data Rate** | 由信号测量位速率。取消勾选时可选 2.5 / 5 / 10 Mbps,或输入 1 至 20 Mbps。                                                                                                                                                                                                                                | 勾选(手动值 10 Mbps)     |
| **FlexRay Channel**    | 24-bit 帧 CRC 使用哪个通道的初值:**Channel A**(0xFEDCBA)、**Channel B**(0xABCDEF)或 **Auto**。选 **Auto** 时每一帧两种初值都检查,Information 栏会在第一个通过的帧、以及通道改变时显示 `CRC Channel A (auto)` 或 `CRC Channel B (auto)`。固定选择的通道与总线不符时,每一帧都会显示 `Trailer CRC Error`。 | Auto                     |
| **波形中显示刻度**     | 在解码波形上显示位刻度。                                                                                                                                                                                                                                                                                | 不勾选                   |

## Report

每一帧从新的一行开始;Payload 超过 8 bytes 时接续在下一行,每行 8 bytes。

| 栏位             | 内容                                                                                |
| ---------------- | ----------------------------------------------------------------------------------- |
| **RPNCS**        | 五个指示位,依次为 Reserved、Payload preamble、Null frame、Sync frame、Startup frame |
| **Frame Id**     | 11-bit 帧 ID                                                                        |
| **Pay Len**      | Payload 长度,单位为 2-byte word                                                     |
| **HCRC(h)**      | 11-bit 帧头 CRC                                                                     |
| **Cyc Cnt**      | 周期计数,0 至 63                                                                    |
| **D0..D7**       | Payload 数据,按 label 选定的数值格式显示                                            |
| **CRC(h)**       | 24-bit 帧 CRC,位于该帧的最后一行                                                    |
| **DTS**          | 帧以 Dynamic Trailing Sequence 结束(动态段)时显示 `X`                               |
| **ASCII(D0-D7)** | 该行 Payload 数据的文字显示                                                         |
| **Information**  | 错误信息与注记,见下表                                                               |

| Information                                     | 意义                                                                            |
| ----------------------------------------------- | ------------------------------------------------------------------------------- |
| `Unable to detect TSS`                          | 帧开头的低电平长度不在 3 至 15 bits 之间                                        |
| `Unable to detect FSS`                          | TSS 之后没有 Frame Start Sequence                                               |
| `Unable to detect BSS`                          | 缺少 Byte Start Sequence,帧在该 byte 中止                                       |
| `Unable to detect FES`                          | 帧在 CRC 与 Frame End Sequence 收完之前就结束                                   |
| `Header CRC Error`                              | 帧头 CRC 不符                                                                   |
| `Trailer CRC Error`                             | 帧 CRC 与所选的 FlexRay Channel 不符                                            |
| `CRC Channel A (auto)` / `CRC Channel B (auto)` | FlexRay Channel 为 Auto 时,CRC 通过的通道。显示在第一个这样的帧、以及通道改变时 |

## Result

FlexRay Communication Data(RxD),10 Mbps,FlexRay Channel 设为 Auto。

FlexRay Communication Data(RxD)
