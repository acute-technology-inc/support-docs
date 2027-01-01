# RGMII (Reduced Gigabit MII)

## 什么是 RGMII？

### 概览

RGMII（Reduced Gigabit Media Independent Interface）是 GMII 的减引脚版本，由 HP、Intel、Marvell 等公司在 2000 年前后制定，目的是用更少的引脚提供 Gigabit 以太网连接。RGMII 把 8 bit 的单倍数据率（SDR）改成 4 bit 的双倍数据率（DDR），引脚数因此从 GMII 的 24 条降到 12 条。因为时钟的上升沿与下降沿都会采样，RGMII 在引脚砍半的同时，仍达到与 GMII 相同的 1000 Mbps 吞吐量，也因此成为芯片对芯片外接 Gigabit 以太网的事实标准。

RGMII 规格有 1.3 与 2.0 两版，主要差别在延迟的处理方式。RGMII v1.3 要求时钟与数据之间有固定的 2 ns 延迟，以确保 DDR 速率下的建立与保持时间足够。RGMII v2.0 把这个延迟改成可选且可配置，可以做在 MAC、做在 PHY、两边都做，或完全不做。这样的弹性能配合不同的 PCB 布线状况、也让时序更好优化，代价是配置变复杂 —— MAC 与 PHY 两边必须设得一致。

RGMII 已是嵌入式系统最常用的 Gigabit 以太网接口，从 Raspberry Pi、车用 ECU 到企业网络设备都看得到。相较 GMII 少一半的引脚，在封装尺寸与 PCB 布线复杂度上省下不少，但要付出的代价是 DDR 时序较难处理，而且 125 MHz 下信号完整性可能出状况。

## 技术规格

### 数据接口

- **数据宽度**：每个方向 4 bit（DDR 信号）
- **时钟频率**：1000 Mbps 为 125 MHz，100 Mbps 为 25 MHz，10 Mbps 为 2.5 MHz
- **引脚数**：12 条数据／控制信号（加上管理接口 2 条，共 14 条）
- **吞吐量**：10/100/1000 Mbps
- **时钟**：TX_CLK 与 RX_CLK 各自独立（Gigabit 时为 125 MHz 的 DDR 时钟）
- **实际数据率**：4 bit × 2 个边沿 × 125 MHz = 1000 Mbps

### 信号说明

**TX 信号**（MAC 到 PHY，6 条）

- **TXD[3:0]**：发送数据（4 bit 总线，DDR）
- **TX_CTL**：发送控制（DDR，复用 TX_EN 与 TX_ER）
- **TX_CLK**：发送时钟（Gigabit 为 125 MHz、Fast Ethernet 为 25 MHz、Ethernet 为 2.5 MHz）

**RX 信号**（PHY 到 MAC，6 条）

- **RXD[3:0]**：接收数据（4 bit 总线，DDR）
- **RX_CTL**：接收控制（DDR，复用 RX_DV 与 RX_ER）
- **RX_CLK**：接收时钟（Gigabit 为 125 MHz、Fast Ethernet 为 25 MHz、Ethernet 为 2.5 MHz）

**管理接口**（2 条，与 MII/GMII 相同）

- **MDC**：管理数据时钟（最高 2.5 MHz，由 MAC 提供）
- **MDIO**：管理数据 I/O（双向串行数据）

### DDR 信号

**双倍数据率的运作方式**

RGMII 在时钟的上升沿与下降沿都传数据：

**上升沿：**

- TXD[3:0] 或 RXD[3:0]：一个 byte 的低 nibble
- TX_CTL 或 RX_CTL：TX_EN 或 RX_DV

**下降沿：**

- TXD[3:0] 或 RXD[3:0]：一个 byte 的高 nibble
- TX_CTL 或 RX_CTL：TX_EN XOR TX_ER，或 RX_DV XOR RX_ER

**控制信号的编码**

TX_CTL 与 RX_CTL 把控制信息复用在一条线上：

**TX_CTL：**

- 上升沿：TX_EN
- 下降沿：TX_EN XOR TX_ER
- 还原方式：TX_ER = TX_EN（上升沿）XOR TX_CTL（下降沿）

**RX_CTL：**

- 上升沿：RX_DV
- 下降沿：RX_DV XOR RX_ER
- 还原方式：RX_ER = RX_DV（上升沿）XOR RX_CTL（下降沿）

这样编码就能传错误信息，不必多拉一支引脚。

### 时序与延迟

**RGMII v1.3（固定延迟）**

- **要求的延迟**：2.0 ns ±0.5 ns（时钟对数据）
- **做在哪**：通常在 PHY（把延迟加在 RX_CLK、TX_CLK 上）
- **目的**：让数据落在时钟视窗的中间
- **配置**：PHY 通常自动或固定

**RGMII v2.0（可配置延迟）**

- **延迟选项**：0 ns、2 ns 或自订
- **做在哪**：MAC、PHY 或两边都可以
- **配置方式**：透过 MDIO 寄存器或配置引脚
- **弹性**：可针对个别设计优化

**延迟模式：**

1. **两边都不延迟**：MAC 与 PHY 两侧的时钟与数据都对齐
1. 适用于 PCB 走线本身就提供了延迟的情况
1. 需要仔细设计 PCB
1. **PHY 延迟**：PHY 对 RX_CLK（有时也对 TX_CLK）加约 2 ns 延迟
1. 最常见的配置
1. 很多 PHY 的默认值
1. 对 MAC 的要求较低
1. **MAC 延迟**：MAC 在发送前先加延迟
1. 较少见
1. 需要 MAC 支持
1. **两边都延迟**：MAC 与 PHY 都加
1. 很少见，可能延迟过多

**典型时序值（125 MHz 下）：**

- **时钟周期**：8 ns
- **建立时间**：最少 1.0 ns
- **保持时间**：最少 1.0 ns
- **数据有效视窗**：2 ns（延迟设对时会落在中间）
- **时钟到输出**：最多 1.5 ns

### 速度模式

**1000 Mbps（Gigabit）**

- 时钟：125 MHz
- DDR：两个边沿都用
- 数据率：4 bit × 2 个边沿 × 125 MHz = 1000 Mbps

**100 Mbps（Fast Ethernet）**

- 时钟：25 MHz
- DDR：两个边沿都用
- 数据率：4 bit × 2 个边沿 × 25 MHz = 200 Mbps
- （只用到一半，以对上 100 Mbps 以太网）

**10 Mbps（Ethernet）**

- 时钟：2.5 MHz
- DDR：两个边沿都用
- 数据率：4 bit × 2 个边沿 × 2.5 MHz = 20 Mbps
- （只用到一半，以对上 10 Mbps 以太网）

## 解码器设置

用逻辑分析仪分析 RGMII 时，请照以下设置：

### 信号接法

**最少配置**（12 个通道）

- TXD[3:0]：4 个通道
- TX_CTL、TX_CLK：2 个通道
- RXD[3:0]：4 个通道
- RX_CTL、RX_CLK：2 个通道

**含管理接口**（共 14 个通道）

- 再加 MDC 与 MDIO：2 个通道

### 采样需求

**Gigabit（125 MHz DDR）**

- **最低采样率**：2 GS/s（125 MHz 时钟的 8 倍，已把 DDR 算进去）
- **建议值**：2.5–5 GS/s 才采集得稳
- **必要条件**：要能应付 250 MHz 的实际数据率（125 MHz × 2 个边沿）
- **探头带宽**：最低 500 MHz，最好 1 GHz

**10/100 Mbps**

- **最低值**：250 MS/s
- **建议值**：500 MS/s

### 解码器参数

- **Interface Type**：RGMII
- **DDR Mode**：启用（正确解码的关键）
- **Speed**：1000/100/10 Mbps（由时钟频率自动判定）
- **Clock Edges**：上升沿与下降沿都要
- **Delay Mode**：已知的话就指定（影响时序分析）
- **Frame Format**：Ethernet II（DIX）或 IEEE 802.3
- **Control Decoding**：启用后会把 TX_CTL 与 RX_CTL 解复用
- **Error Detection**：启用（从 CTL 的 XOR 编码还原）
- **FCS Validation**：启用 CRC-32 检查

### 显示选项

- 显示 TX 与 RX 数据，并把 DDR 的两个 nibble 并回 byte
- 显示以太网帧栏位
- 标示 TX_CTL 与 RX_CTL，并附解出来的 TX_EN/TX_ER 与 RX_DV/RX_ER
- 分开显示两个时钟边沿各自取到的数据
- 以还原出来的 TX_ER/RX_ER 或 CRC 失败标示错误
- 显示速度模式（1000/100/10 Mbps）
- 显示时序关系（时钟到数据的延迟）
- 解码 MDIO 里的延迟配置

### 触发设置

- **帧开始**：以 TX_CTL 或 RX_CTL 的转态（TX_EN/RX_DV）触发
- **特定地址**：以 MAC 地址样式触发（DDR 下较难）
- **错误事件**：以 CTL 信号里的错误指示触发
- **时钟边沿**：可以用特定的时钟边沿样式触发
- **前置触发**：一定要留（20-30%），才看得到空闲状态与时钟对齐关系

### 分析要点

1. **确认时钟频率**
1. Gigabit：TX_CLK 与 RX_CLK 为 125 MHz
1. Fast Ethernet：25 MHz
1. Ethernet：2.5 MHz
1. 检查抖动（Gigabit 下应小于 1 ns）
1. **把 DDR 数据并回 byte**
1. 上升沿：每个 byte 的低 nibble
1. 下降沿：每个 byte 的高 nibble
1. 并法：byte =（下降沿 \<< 4）| 上升沿
1. 例：上升沿 = 0x5、下降沿 = 0x5 → byte = 0x55（preamble）
1. **解控制信号**
1. TX_EN = 上升沿的 TX_CTL
1. TX_ER = TX_CTL（上升沿）XOR TX_CTL（下降沿）
1. RX_DV 与 RX_ER 同理
1. 确认错误检测的 XOR 逻辑对得起来
1. **时序分析**
1. 量时钟到数据的延迟（v1.3 或设了延迟的话应该约 2 ns）
1. 检查建立与保持时间（各最少 1 ns）
1. 确认数据落在时钟视窗中间
1. 注意 Gigabit 速率下的时序违规
1. **信号完整性**
1. 检查振铃、过冲、下冲
1. 确认上升／下降时间（125 MHz 下典型小于 1 ns）
1. 注意数据线之间的串扰
1. 监看时钟品质（抖动、占空比）
1. **帧结构**
1. Preamble：重复的 0x55（以 nibble 看是 0x5、0x5）
1. SFD：0xD5（以 nibble 看是 0x5、0xD）
1. 之后是一般的以太网帧
1. 整个 preamble 与帧期间 TX_CTL/RX_CTL 维持高电平
1. **延迟配置**
1. 查 MDIO 寄存器里的延迟配置
1. 确认 MAC 与 PHY 两边设得一致
1. 常见错误：两边的延迟配置不一致

## 常见问题

**时序违规**

- **症状**：偶发 CRC 错误、Gigabit 下掉帧
- **原因**：延迟配置不当造成建立／保持时间违规
- **解法**：设对延迟模式（通常是 PHY 延迟约 2 ns），用示波器确认

**延迟设错**

- **症状**：Gigabit 接不上，100 Mbps 正常
- **原因**：两边都加延迟、两边都没加，或延迟量不对
- **解法**：把延迟设对（通常是启用 PHY 的 RX/TX 延迟），查数据手册

**信号完整性**

- **症状**：线拉长或温度到极端时错误变多
- **原因**：反射、串扰、125 MHz DDR 下带宽不足
- **解法**：改善 PCB 布线（阻抗控制、等长、接地层）

**DDR 采样错误**

- **症状**：解码器显示的是乱码
- **原因**：逻辑分析仪采样率太低，或没有取两个边沿
- **解法**：采样率提高到 2 GS/s 以上，并在解码器启用 DDR 模式

**时钟偏移**

- **症状**：偶发错误、时序很边缘
- **原因**：时钟与数据走线之间偏移过大
- **解法**：走线长度差异控制在 0.5 inch 以内，减少 via，布线要正确

**探头负载**

- **症状**：不接探头正常，接上探头就失败
- **原因**：探头电容对 125 MHz 的 DDR 信号造成负载
- **解法**：改用高阻抗的有源探头（小于 1 pF），测量时小心

**模式搞混**

- **症状**：连不上或只能到 100 Mbps
- **原因**：PHY 还在 MII/GMII 模式，不是 RGMII
- **解法**：检查 PHY 的模式选择引脚或寄存器

## 设计准则

**PCB 布线的建议做法**

1. **走线**
1. 时钟走线（TX_CLK、RX_CLK）用差分对
1. 数据走线长度差异控制在 ±0.5 inch 以内
1. 单端信号做 50Ω 阻抗
1. 减少 via、残桩与不连续处
1. **时钟对数据的偏移**
1. 不用延迟模式时，时钟走线可以稍长一点
1. 不用 PHY 延迟时，留约 2 ns 的自然偏移
1. 或用 PHY 延迟去补布线的不足
1. **信号完整性**
1. 以完整的接地层为参考
1. RGMII 不要走在噪声源附近
1. 依数据手册做好端接
1. 做阻抗控制
1. **延迟配置策略**
1. **建议**：启用 PHY 的 RX 与 TX 延迟（v2.0 的 PHY）
1. 对 MAC 的要求较低
1. 提供约 2 ns 延迟，让数据落在中间
1. 配置方式请查 PHY 的数据手册

## RGMII 与 GMII 的取舍

| 项目     | GMII               | RGMII            |
| -------- | ------------------ | ---------------- |
| 引脚     | 24                 | 12               |
| 数据率   | SDR                | DDR              |
| 复杂度   | 单纯               | 较复杂           |
| 时序     | 宽松               | 吃紧（DDR）      |
| PCB 布线 | 复杂（引脚多）     | 较单纯（引脚少） |
| 调试     | 较容易             | 较难（DDR）      |
| 成本     | 较高（引脚／封装） | 较低             |
| 适用场合 | 内部／FPGA         | 芯片对芯片外接   |

## 参考资料

- [RGMII Specification v2.0](http://www.hp.com/rnd/pdfs/RGMIIv2_0_final_hp.pdf)：HP/Marvell 官方规格
- [RGMII Specification v1.3](http://www.hp.com/rnd/pdfs/RGMIIv1_3.pdf)：最初的规格
- [IEEE 802.3-2018](https://standards.ieee.org/standard/802_3-2018.html)：以太网标准
- [TI RGMII Design Guide](https://www.ti.com/lit/an/snla269/snla269.pdf)
- [Microchip RGMII Interface Guide](https://ww1.microchip.com/downloads/en/Appnotes/00002260A.pdf)

______________________________________________________________________

**最后更新**：2026-02-02

## 另请参阅

- [MII / RMII / RGMII / GMII — Protocol Analyzer 设置](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/mii/index.md)
