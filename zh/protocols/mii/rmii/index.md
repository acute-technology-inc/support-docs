# RMII (Reduced MII)

## 什么是 RMII？

### 概览

RMII（Reduced Media Independent Interface）是 MII 的减引脚版本，由一群半导体公司在 1998 年组成的联盟制定，用来解决嵌入式系统日益吃紧的引脚数。RMII 把数据路径从 4 bit 缩成 2 bit，并以单一条共用的 50 MHz 参考时钟取代分开的 TX 与 RX 时钟，引脚数因此从 MII 的 16 条降到 7 条。尽管引脚变少，RMII 仍完整支持 10/100 Mbps 的以太网运作，很适合对成本敏感的嵌入式应用。

RMII 的关键设计是那条共用的 50 MHz 参考时钟（REF_CLK）：MAC 与 PHY 的发送与接收都用它。这个时钟通常由外部振荡器产生、再分送给两颗芯片，部分 PHY 也能自己产生。2 bit 的数据路径以 50 MHz 持续运作，对 Fast Ethernet 提供 100 Mbps 的吞吐量（2 bit × 50 MHz = 100 Mbps）；10 Mbps 模式则是把每个 dibit 重复 10 次来实现。

RMII 在以微控制器为核心的以太网设计里非常普及，尤其是 ARM Cortex-M 这类引脚珍贵的嵌入式处理器。现在大多数以太网 PHY 都同时支持 MII 与 RMII，通常可用配置引脚或寄存器切换。从 16 脚减到 7 脚（少了 56%），在 PCB 布线复杂度与封装成本上都省下不少，功能却没有打折。

## 技术规格

### 数据接口

- **数据宽度**：每个方向 2 bit（dibit）
- **时钟频率**：固定 50 MHz（10 与 100 Mbps 都是）
- **引脚数**：7 条数据／控制信号（加上管理接口 2 条，共 9 条）
- **吞吐量**：10/100 Mbps
- **时钟**：TX 与 RX 共用单一条 REF_CLK

### 信号说明

**TX 信号**（MAC 到 PHY，3 条）

- **TXD[1:0]**：发送数据（2 bit 总线）
- **TX_EN**：发送使能（帧发送期间为高电平）

**RX 信号**（PHY 到 MAC，4 条）

- **RXD[1:0]**：接收数据（2 bit 总线）
- **CRS_DV**：载波检测／接收数据有效（两种功能合在一条）
- **RX_ER**：接收错误（表示 PHY 检测到错误）

**时钟**（1 条，双向）

- **REF_CLK**：50 MHz 参考时钟（通常来自外部振荡器）

**管理接口**（2 条，与 MII 相同）

- **MDC**：管理数据时钟（最高 2.5 MHz，由 MAC 提供）
- **MDIO**：管理数据 I/O（双向串行数据）

### CRS_DV 信号

CRS_DV 是 RMII 特有的设计，一条线复用两种功能：

- **接收期间**：当作 RX_DV（接收数据有效）
- **没在接收时**：当作 CRS（载波检测）
- **逻辑**：CRS_DV = RX_DV OR CRS
- 这样复用比 MII 少用一支引脚

### 时序特性

**时钟规格**

- **频率**：50 MHz ±50 ppm（容许范围很窄）
- **占空比**：50% ±5%
- **抖动**：建议小于 1 ns RMS
- **来源**：外部 50 MHz 振荡器（部分 PHY 以 25 MHz × 2 的 PLL 产生）

**数据时序**（典型值）

- **建立时间**：最少 4 ns（数据到 REF_CLK 上升沿）
- **保持时间**：最少 2 ns（REF_CLK 上升沿后数据维持）
- **时钟到输出**：最多 14 ns（PHY 驱动 RXD、CRS_DV、RX_ER 时）
- **传播延迟**：各条之间相差在 5 ns 内

**速度模式**

- **100 Mbps**：数据每个 REF_CLK 周期换一次（2 bit/周期 × 50 MHz = 100 Mbps）
- **10 Mbps**：每个 dibit 重复 10 次（把 100 Mbps 的时序拉长 10 倍）

### RMII 的好处

**引脚数减少**

- 7 条信号，MII 是 16 条（少 56%）
- 可以用更小的封装
- BOM 成本较低
- PCB 布线较单纯

**单一时钟域**

- 整个接口只有一条 50 MHz REF_CLK
- 没有跨时钟域的问题
- 时序分析较单纯
- 在 FPGA/ASIC 里比较好实现

**省电**

- I/O 数量少，功耗较低
- 只需分送一条时钟
- 适合电池供电的设备

**PCB 布线上的好处**

- 要布的线较少
- 信号完整性比较单纯
- 连接器占用面积较小
- 接地层比较好处理

## 解码器设置

用逻辑分析仪分析 RMII 时，请照以下设置：

### 信号接法

**最少配置**（只看数据，7 个通道）

- TXD[1:0]：2 个通道
- TX_EN：1 个通道
- RXD[1:0]：2 个通道
- CRS_DV：1 个通道
- RX_ER：1 个通道

**含时钟**（8 个通道，建议）

- 再加 REF_CLK：1 个通道

**含管理接口**（共 10 个通道）

- 再加 MDC 与 MDIO：2 个通道

### 采样需求

- **最低采样率**：250 MS/s（50 MHz 时钟的 5 倍）
- **建议值**：500 MS/s 到 1 GS/s，波形较干净
- **必要条件**：一定要接 REF_CLK 才能正确解码

### 解码器参数

- **Interface Type**：RMII
- **Reference Clock**：50 MHz
- **Speed**：由 dibit 的重复次数自动判定（10 或 100 Mbps）
- **Clock Edge**：上升沿（RMII 的标准）
- **Frame Format**：Ethernet II（DIX）或 IEEE 802.3
- **CRS_DV Decoding**：启用后会把 RX_DV 与 CRS 两种功能分开
- **Error Detection**：启用 RX_ER 监看
- **FCS Validation**：启用 CRC 检查

### 显示选项

- TX 与 RX 数据分开显示并附时间戳
- 显示以太网帧栏位
- 标示 TX_EN 与 CRS_DV 的作用期间
- 以 RX_ER 或 CRC 失败标示错误
- 显示 CRS_DV 的解读结果（RX_DV 或 CRS）
- 解码 MDIO 的寄存器读写
- 显示速度模式（10 或 100 Mbps）

### 触发设置

- **帧开始**：以 TX_EN 或 CRS_DV 的上升沿触发
- **特定地址**：以 TXD 或 RXD 里的 MAC 地址样式触发
- **错误事件**：以 RX_ER 拉起触发
- **MDIO 活动**：以 MDC/MDIO 的起始条件触发
- **时钟参考**：分析仪支持的话，把 REF_CLK 当外部时钟输入

### 分析要点

1. **确认 REF_CLK**
1. 必须恰好是 50 MHz（±50 ppm）
1. 检查占空比（50% ±5%）
1. 量抖动（应小于 1 ns RMS）
1. 确认每颗芯片收到的时钟都干净
1. **判断速度模式**
1. 100 Mbps：数据每个 REF_CLK 周期换一次
1. 10 Mbps：每个 dibit 重复 10 次
1. 从 RXD/TXD 的重复样式看得出来
1. **解读 CRS_DV**
1. 接收帧期间：CRS_DV = RX_DV
1. 帧之间：CRS_DV = CRS
1. 应在 preamble 第一个位元就拉起
1. 一路维持高电平到 FCS
1. **检查帧结构**
1. Preamble 的 nibble：0x5、0x5、0x5…（切成 2 bit 是 01、01、01…）
1. SFD 的 nibble：0x5、0xD
1. 之后是一般的以太网帧结构
1. **验证时序**
1. 数据相对于 REF_CLK 上升沿的建立／保持时间
1. TX_EN 与数据之间的时序
1. CRS_DV 与数据之间的时序
1. 帧间隔（IFG）：最少 96 个 bit time（100 Mbps 时为 19.2 µs）
1. **常见的波形样貌**
1. 100 Mbps：数据每个时钟都在变
1. 10 Mbps：数据看起来被「拉长」，有重复
1. 空闲：CRS_DV 为低电平，TXD 与 RXD 可能是未定义值

## 常见问题

**REF_CLK 的问题**

- **症状**：完全没有通信，PHY 没在动
- **原因**：缺少 REF_CLK 或频率不对
- **解法**：确认 50 MHz 振荡器在跑，检查 PHY 的 REF_CLK 输入

**时钟容许范围**

- **症状**：偶发错误、掉帧
- **原因**：REF_CLK 频率超出 ±50 ppm
- **解法**：用石英振荡器（不要用陶瓷振子），确认频率精度

**时序违规**

- **症状**：偶发 CRC 错误
- **原因**：建立／保持时间违规、走线过长或偏差过大
- **解法**：缩短走线、让各条等长、改善信号完整性

**速度模式搞混**

- **症状**：10 Mbps 不正常
- **原因**：MAC 没有把 dibit 重复 10 次
- **解法**：确认 MAC 的实现，检查 PHY 的速度配置

**误读 CRS_DV**

- **症状**：误判有载波，或漏掉帧
- **原因**：没搞懂 CRS_DV 是复用的
- **解法**：解码器要能分开帧期间的 RX_DV 与帧之间的 CRS

**PHY 模式选错**

- **症状**：接口完全不动
- **原因**：PHY 还在 MII 模式，不是 RMII
- **解法**：检查 PHY 的配置引脚或寄存器，确认已启用 RMII

**电源顺序**

- **症状**：有 REF_CLK 但没有通信
- **原因**：PHY 在 REF_CLK 稳定之前就上电了
- **解法**：先让 REF_CLK 稳定，再给 PHY 上电或解除复位

## 设计考量

**REF_CLK 要从哪来**

1. **外部振荡器**（最常见）
1. 专用的 50 MHz 石英振荡器
1. 分送给 MAC 与 PHY
1. 时钟品质与稳定度最好
1. 多一个零件成本
1. **由 PHY 产生**（部分 PHY 支持）
1. PHY 用 25 MHz 石英振荡器产生 50 MHz
1. 把 REF_CLK 输出给 MAC
1. 外部零件较少
1. 要先确认 PHY 支持这个模式
1. **由 MAC 产生**（少见）
1. MAC 产生 50 MHz
1. 把 REF_CLK 输出给 PHY
1. 这种做法不常见
1. 要先确认 MAC 有这个能力

**PCB 布线准则**

- REF_CLK 走线要短而直接
- 数据走线长度差异控制在 1 inch 以内
- 做阻抗控制（单端典型 50Ω）
- 远离噪声源
- 用完整的接地层
- 没用到的输入依数据手册处理

## 参考资料

- [RMII Specification v1.2](http://ebook.pldworld.com/_eBook/-Telecommunications,Networks-/TCPIP/RMII/rmii_rev12.pdf)：RMII Consortium
- [IEEE 802.3-2018](https://standards.ieee.org/standard/802_3-2018.html)：以太网标准
- [Microchip AN1120](https://ww1.microchip.com/downloads/en/Appnotes/00001120a.pdf)：RMII 设计指南
- [TI Ethernet Interface Selection Guide](https://www.ti.com/lit/an/snla207/snla207.pdf)

______________________________________________________________________

**最后更新**：2026-02-02

## 另请参阅

- [MII / RMII / RGMII / GMII — Protocol Analyzer 设置](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/mii/index.md)
