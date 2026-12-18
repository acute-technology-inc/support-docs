# IPMB (Intelligent Platform Management Bus)

IPMB 是在平台内各智能设备之间传递 IPMI 消息的管理总线，连接的设备包括 BMC、电源供应器控制器、前面板控制器与背板控制器。Intel 在 IPMB Communications Protocol Specification v1.0 把它定义为 I2C 的子集：100 kbps、**只用 Master Write 事务**、每笔事务只有一个 slave 地址、不使用 Repeated START。

一条消息就是一笔 I2C 写入事务，从 START 到 STOP。线上的第一个 byte 是 I2C 地址 byte，所以它是这条消息的**目的端**。

|        | Request                 | Response                             |
| ------ | ----------------------- | ------------------------------------ |
| Byte 1 | rsSA（响应端地址）      | rqSA（请求端地址）                   |
| Byte 2 | netFn（偶数）/ rsLUN    | netFn（奇数）/ rqLUN                 |
| Byte 3 | chk1                    | chk1                                 |
| Byte 4 | rqSA                    | rsSA                                 |
| Byte 5 | rqSeq / rqLUN           | rqSeq / rsLUN                        |
| Byte 6 | Command                 | Command                              |
| Byte 7 | Data（0 个或多个 byte） | Completion Code                      |
| 之后   | chk2                    | Data（0 个或多个 byte），然后是 chk2 |

- netFn 是 byte 2 的高 6 bit，LUN 是低 2 bit。netFn 为**偶数**是 request，**奇数**是 response。
- **chk1** 涵盖地址 byte 与 byte 2。**chk2** 涵盖 chk1 之后到它自己之前的全部 byte，所以**不包含**两个地址。两者都是 byte 总和的 2's complement：被涵盖的范围加上校验码，总和为 0。
- Command 名称、NetFn 名称与 Completion Code 来自 IPMI v2.0，IPMB 1.0 把它们的定义交给 IPMI。
- **Broadcast** 消息（用于 Broadcast Get Device ID）前面多一个 general call 地址 `00h`，其后的第一个 byte 才是响应端的地址。

## 解码设置

解码设置

| 设置                   | 作用                                                                                                                                                                                                                 | 默认       |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| **SCL**、**SDA**       | 两条 I2C 信号。                                                                                                                                                                                                      | CH 0、CH 1 |
| **Flag out-of-spec**   | 一条消息从 START 到 STOP 超过 20 ms（IPMB 1.0 Table 4-1 的 T1）时，在 **Information** 列以故障报告。实测的 SCL 速率高于 100 kHz 时，在报表表头加一行说明；它是说明、不是错误，因为更快的总线上的流量也可能完全正常。 | 勾选       |
| **Show I2C bus layer** | 在波形区把底层的 I2C 方块（START、Repeated START、acknowledge、STOP）画在 IPMB 方块旁边。                                                                                                                            | 勾选       |
| **Show R/W field**     | 地址改以 7-bit 数值加 R/W bit 显示，不显示 8-bit byte。例如 byte `56h` 显示为 `2Bh W`。只改变显示。                                                                                                                  | 未勾选     |
| **Write / Address**    | 地址方块的颜色。NetFn、Seq、Command、Completion Code 与 Data 的颜色在它旁边设置。                                                                                                                                    | 依字段     |

- label 的显示类型（Hex、Dec、Oct、Bin、ASCII）应用在每一个数值上，波形区与报表都一样。地址带进制后缀：hex 是 `h`、八进制是 `o`、二进制是 `b`；十进制与 ASCII 没有后缀。
- 波形区校验码区块的颜色是固定的：相符为绿色，不符为红色。
- **Read**（地址 byte 的最低位为 1）以红色画出。IPMB 只用写入，所以总线上出现读取就不是 IPMB 消息。这个颜色不能更改。

## 解码结果

Request 与 Response —— 一行一条消息

每份报表开头的几行在描述这次解码：

| 行   | 示例                               | 含义                                                                                                                                   |
| ---- | ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | `SCL Clock: 100 kHz (measured)`    | 从采集文件自己的边沿量出的时钟速率。`none - no full byte` 表示采集文件里没有完整的 byte 可以量。Live 期间显示 `not measured in live`。 |
| 2    | `IPMB 1.0 frame / IPMI v2.0 names` | 帧格式与名称所依据的文档。                                                                                                             |
| 接着 | `Above 100 kHz (IPMB 1.0 1.11)`    | 只有在勾选 **Flag out-of-spec** 且实测速率高于 100 kHz 时才出现。                                                                      |

每条消息是一行：

| 列                   | 内容                                                                                                                                                                                                                                                                                           |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Type**             | `Request`、`Response`、`Broadcast`，或不是 IPMB 消息的事务 `Non-IPMB`。                                                                                                                                                                                                                        |
| **Dest**、**Source** | 消息的目的端与来源端，进制依 label 的显示类型，后面接各自的 LUN：`56h:0`。目的端的 LUN 是 netFn byte 的低 2 bit，来源端的是 Seq byte 的低 2 bit。                                                                                                                                              |
| **NetFn**            | netFn 的值与名称，例如 `06h Application`。                                                                                                                                                                                                                                                     |
| **Seq**              | 请求端的序号。重发时 Seq 不变。                                                                                                                                                                                                                                                                |
| **Command**          | 命令码与名称，例如 `01h Get Device ID`。不在 IPMI Table G-1 的码（OEM 与较新的码）只显示数值。表中名称后面括号里的别名或附注（例如「(a.k.a. 'Event Message')」、「(optional)」）不显示。                                                                                                       |
| **Completion**       | Completion Code 与它的含义，只有 Response 才有。非 0 的码是响应端的答复，不会被报成错误。                                                                                                                                                                                                      |
| **Data**             | payload。较长的 payload 接续到下一行；每行的 byte 数依进制而定（hex 为 8）。                                                                                                                                                                                                                   |
| **Information**      | 故障写在最前面，整格变红：地址或 byte 未被 acknowledge、消息超过 20 ms、校验码不符（`chk1 mismatch`、`chk2 mismatch`）。说明接在 `;` 后面：事务为什么是 Non-IPMB、提前结束的消息、不在表上的命令、保留的 netFn、广播。例如 `Byte NACK by target; Msg ends before chk2`。只有说明的行不是红色。 |

校验码不符、没有人 acknowledge 的地址、以及一次读取

### 什么算是 IPMB 消息

IPMB 只用写入事务，而且其他 I2C 设备可以共用同一条总线，所以每一笔事务都要分类：

| 事务                              | Type                           | 说明                                                                      |
| --------------------------------- | ------------------------------ | ------------------------------------------------------------------------- |
| 地址之后有 6 个以上 byte 的写入   | Request / Response / Broadcast | 判定校验码，不符时在 **Information** 以故障显示。                         |
| 2 到 5 个 byte、chk1 验得过的写入 | Request / Response             | `Msg ends before chk2`。不是故障：采集被截断不是总线故障。                |
| 2 到 5 个 byte、chk1 验不过的写入 | Non-IPMB                       | `Not IPMB: short - chk1 fails`。                                          |
| 只有一个数据 byte 的写入          | Non-IPMB                       | `Not IPMB: 1 data byte`。                                                 |
| 没有任何数据 byte 的写入          | Non-IPMB                       | `Addr only - no data bytes`。                                             |
| 读取，或含 Repeated START 的事务  | Non-IPMB                       | `Not IPMB: Rd (IPMB is Wr only)` / `Not IPMB: repeated START`。不是故障。 |

Non-IPMB 那一行的 byte 显示在 **Data**。读取另外以红色的 **Dest** 格标示。

### 波形区的方块

| 方块                       | 内容                                                                   |
| -------------------------- | ---------------------------------------------------------------------- |
| `Dest:`、`Addr:`、`Bcast:` | 地址 byte。消息用 `Dest`，Non-IPMB 事务用 `Addr`，广播前缀用 `Bcast`。 |
| `NetFn:`、`Seq:`           | netFn byte 与 Seq byte 的高 6 bit。                                    |
| `LUN:`                     | 同一个 byte 的低 2 bit，自成一个方块。                                 |
| `Src:`                     | rqSA 或 rsSA。                                                         |
| `Cmd:`、`CC:`              | 命令码与 Completion Code。                                             |
| `CHK1:`、`CHK2:`           | 校验码，绿色或红色。                                                   |
| 只有数值                   | 数据 byte。                                                            |

### SCL 与 SDA 接反时

两支探头接反的采集文件会解不出任何东西。报表会说明这件事，并指出要改什么：

```
SCL Clock: none - no full byte
SCL/SDA swapped? SDA edges > 2x
Swap SCL and SDA in Ch settings
```

解码不会自己对调通道。这条说明只在完全没有解出任何 byte、而且数据线的边沿数超过时钟线两倍时才会出现。

### 限制

| 项目                                           | 行为                                                                |
| ---------------------------------------------- | ------------------------------------------------------------------- |
| Live                                           | 一条消息在它的 STOP 到达时解码一次，之后不再修正。不测量 SCL 速率。 |
| Bridge 消息（netFn `02h`/`03h`）               | Send Message 的 payload 以数据显示；里面包的消息不解码。            |
| Group Extension（netFn `2Ch`/`2Dh`）           | 命令以数值显示；不解读 group code。                                 |
| Request 与 Response 的配对、响应时间、Seq 重发 | 不报告。                                                            |
