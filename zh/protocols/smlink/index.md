# SMLink (System Management Link)

SMLink 是 Intel 平台控制器（PCH）的系统管理链路。PCH 提供 SMLink0 与 SMLink1 两组接口，均由 Intel CSME 控制。SMLink0 主要连接集成 LAN PHY；SMLink1 连接嵌入式控制器（EC）或基板管理控制器（BMC），在集成 USB-C 的平台上则连接 USB-C PD 控制器与 re-timer，这些器件通过 PMCALERT# 通知 PCH。每组接口由时钟线（SMLCLK）与开漏数据线（SMLDATA）组成，兼容 SMBus/I2C，最高支持 1 MHz；用于 USB-C 时 Intel 建议使用 100 kHz（Intel 500 Series Chipset Family PCH Datasheet, Volume 1, 631119-007，第 25 章）。

解码内容为 SMLCLK 与 SMLDATA 上可观察到的传输：START 与 repeated START、7-bit 地址、R/W 方向、数据字节、ACK/NACK 与 STOP，并可解码低电平有效的 PMCALERT# / ALERT# 信号。数据字节以原始数值显示，不会被解析为特定器件的寄存器、byte count 或命令。

## Decode Settings

SMLink Decode Settings

| 设置                                         | 说明                                                                                                                                                                                                                                                                                                                                                               | Default         |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| **Decode active-low alert intervals**        | 将 **PMCALERT# / ALERT#** 通道作为低电平有效的 alert 解码。解码起点的电平、每次 assert（拉低）与每次 deassert 各新增一行 **Alert**；deassert 那一行会附上低电平时间（ms 与采样点数）。未勾选时不解码 alert 通道。                                                                                                                                                  | 未勾选          |
| **Validate ACK/NACK and transaction ending** | 在 **Error** 列报告以下错误： **Address NACK**：target 未对地址回 ACK。 **Unexpected data NACK**：写入的字节被 NACK，或读取时最后一个以外的字节被 NACK。 **Read ended without master NACK**：master 对最后一个读取字节回 ACK。 **Incomplete transaction (missing STOP)**：采集数据在 STOP 之前结束。 未勾选时以上错误都不报告，**ACK** 列仍会显示每一个 ACK/NACK。 | 勾选            |
| **Glitch filter**                            | 忽略 SMLCLK 与 SMLDATA 上短于 **Pulse < … samples** 所设采样点数（2～17）的脉冲。                                                                                                                                                                                                                                                                                  | 勾选，2 samples |

## Result

报表开头有两行不是总线上的传输：**Capture** 在 **Information** 列显示实测的 SMLCLK 速率，**Settings** 显示通道配置，以及 alert 解码与错误检查是否开启。之后每个地址阶段（address phase）一行 **Transfer**；以 repeated START 开始的阶段也单独占一行，并在 **Information** 列标示 `Repeated START`。

| 列              | 内容                                                                           |
| --------------- | ------------------------------------------------------------------------------ |
| **Type**        | `Capture`、`Settings`、`Transfer`、`Alert`，或 `Error`（不属于任何传输的错误） |
| **Address**     | 十六进制的 7-bit 地址，例如 `0x2C`                                             |
| **R/W**         | `Write` 或 `Read`                                                              |
| **Data**        | 该阶段全部数据字节，十六进制、以空格分隔                                       |
| **ACK**         | 地址与每个数据字节的 ACK/NACK：`Addr:A D0:A D1:N`（`A` = ACK，`N` = NACK）     |
| **Error**       | **Validate ACK/NACK and transaction ending** 检查出的错误；有内容时为红底      |
| **Information** | `Repeated START`、alert 状态与低电平时间、实测速率                             |

下图依次为：向 0x2C 写入三个字节；向 0x44 写入一个字节，接着以 repeated START 从 0x44 读取两个字节；以及一个 40 µs 的 alert 脉冲。最后一个读取字节由 master 回 NACK（`D1:N`），这是读取的正常结束方式。
