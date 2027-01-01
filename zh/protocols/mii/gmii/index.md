# GMII (Gigabit MII)

## 什么是 GMII？

### 概览

GMII（Gigabit Media Independent Interface）是 MII 的 Gigabit 以太网扩展，1998 年在 IEEE 802.3z 标准化。GMII 把 MII 的 4 bit 数据路径扩成 8 bit（一个 byte），最高时钟提高到 125 MHz 以支持 1000 Mbps（Gigabit）以太网，同时仍向下兼容 10/100 Mbps。GMII 维持与 MII 相同的架构理念 —— MAC 与 PHY 分离、接口边界清楚 —— 但吞吐量放大 10 倍。

这个接口的发送与接收路径各自独立，各 8 bit 宽，两个方向的时钟也各自独立。Gigabit 运作时，发送时钟（GTX_CLK）由 MAC 以 125 MHz 提供，接收时钟（RX_CLK）则由 PHY 从进来的数据恢复出来。这种不对称是必要的：Gigabit 速率下 PHY 必须从线上恢复时钟。10/100 Mbps 时，GMII 退回与 MII 兼容的时序，时钟为 2.5/25 MHz。

GMII 常见于 ASIC 与 FPGA 的内部连接 —— 那里引脚不受限，而且比起 RGMII 所需的双倍数据率（DDR）时序，单倍数据率（SDR）的时序更受青睐。芯片对芯片的外部连接大多已改用 RGMII 来省引脚，但在集成型设计的内部 MAC-PHY 接口、以及仿真／验证环境里，GMII 仍是标准做法。

## 技术规格

### 数据接口

- **数据宽度**：每个方向 8 bit（byte）
- **时钟频率**：125 MHz（1000 Mbps）、25 MHz（100 Mbps）、2.5 MHz（10 Mbps）
- **引脚数**：24 条数据／控制信号（加上管理接口 2 条，共 26 条）
- **吞吐量**：10/100/1000 Mbps
- **时钟**：GTX_CLK（TX）、TX_CLK、RX_CLK 各自独立

### 信号说明

**TX 信号**（MAC 到 PHY，11 条）

- **TXD[7:0]**：发送数据（8 bit 总线）
- **TX_EN**：发送使能（帧发送期间为高电平）
- **TX_ER**：发送错误（可选，用来刻意注入错误）
- **GTX_CLK**：Gigabit 发送时钟（1000 Mbps 时由 MAC 以 125 MHz 提供）
- **TX_CLK**：发送时钟（10/100 Mbps 模式时由 PHY 提供，2.5/25 MHz）

**RX 信号**（PHY 到 MAC，11 条）

- **RXD[7:0]**：接收数据（8 bit 总线）
- **RX_DV**：接收数据有效（接收到有效帧期间为高电平）
- **RX_ER**：接收错误（表示 PHY 检测到错误）
- **RX_CLK**：接收时钟（由 PHY 提供，依速度为 125/25/2.5 MHz）

**控制信号**（2 条）

- **COL**：冲突检测（半双工时使用，Gigabit 下很少见）
- **CRS**：载波检测（表示介质上有活动）

**管理接口**（2 条，与 MII 相同）

- **MDC**：管理数据时钟（最高 2.5 MHz，由 MAC 提供）
- **MDIO**：管理数据 I/O（双向串行数据）

### 时钟架构

**Gigabit 模式（1000 Mbps）**

- **GTX_CLK**：MAC 为 TX 路径提供 125 MHz
- **RX_CLK**：PHY 从接收数据恢复出 125 MHz
- **TX_CLK**：Gigabit 模式不使用（或由 PHY 以 125 MHz 驱动）
- **数据率**：8 bit × 125 MHz = 1000 Mbps

**Fast Ethernet 模式（100 Mbps）**

- **TX_CLK**：PHY 提供 25 MHz
- **RX_CLK**：PHY 提供 25 MHz
- **GTX_CLK**：不使用（或 MAC 停止驱动）
- **数据率**：8 bit × 25 MHz = 200 Mbps，但只用低 4 bit，实际为 4 × 25 MHz = 100 Mbps

**Ethernet 模式（10 Mbps）**

- **TX_CLK**：PHY 提供 2.5 MHz
- **RX_CLK**：PHY 提供 2.5 MHz
- **GTX_CLK**：不使用
- **数据率**：8 bit × 2.5 MHz = 20 Mbps，但只用低 4 bit，实际为 4 × 2.5 MHz = 10 Mbps

**注意**：10/100 模式下，有些实现只用 8 bit 总线的低 4 bit（nibble 模式），有些则用满 8 bit 但数据打包方式不同。请查各 PHY 的数据手册。

### 时序特性

**Gigabit 模式时序**

- **GTX_CLK**：125 MHz ±100 ppm
- **RX_CLK**：125 MHz（恢复出来的，可能有抖动）
- **建立时间**：最少 2 ns（数据对时钟）
- **保持时间**：最少 2 ns（时钟后数据维持）
- **时钟到输出**：最多 6 ns（PHY 驱动信号时）

**10/100 模式时序**

- **时钟频率**：2.5 MHz 或 25 MHz ±100 ppm
- **建立／保持**：典型 10 ns（比 Gigabit 宽松）
- **与 MII 时序兼容**

### 速度协商

速度通常透过自动协商决定（IEEE 802.3 Clause 28）：

1. PHY 以 MDIO 寄存器宣告自己的能力
1. 链路两端交换信息
1. 选出双方都支持的最高速度（1000/100/10 Mbps）
1. 接口依此调整时钟频率
1. MAC 按协商结果配置

## 解码器设置

用逻辑分析仪分析 GMII 时，请照以下设置：

### 信号接法

**Gigabit 最少配置**（19 个通道）

- TXD[7:0]：8 个通道
- TX_EN、GTX_CLK、TX_ER：3 个通道
- RXD[7:0]：8 个通道
- RX_DV、RX_CLK、RX_ER：3 个通道

**完整配置**（22 个通道）

- 再加 COL 与 CRS：2 个通道
- 再加 TX_CLK：1 个通道（观察 10/100 模式用）

**含管理接口**（共 24 个通道）

- 再加 MDC 与 MDIO：2 个通道

### 采样需求

**Gigabit（125 MHz）**

- **最低采样率**：625 MS/s（125 MHz 时钟的 5 倍）
- **建议值**：1–2 GS/s 才采集得稳
- **注意**：需要高速探头，并留意负载效应

**10/100 Mbps**

- **最低值**：125 MS/s
- **建议值**：250 MS/s

### 解码器参数

- **Interface Type**：GMII
- **Speed**：1000/100/10 Mbps（由时钟频率自动判定）
- **Clock Edge**：上升沿
- **Frame Format**：Ethernet II（DIX）或 IEEE 802.3
- **MDIO Decoding**：启用后可监看 PHY 的配置
- **Error Detection**：启用 TX_ER 与 RX_ER 监看
- **FCS Validation**：启用 CRC-32 检查

### 显示选项

- TX 与 RX 数据分开显示并附时间戳
- 显示以太网帧栏位（DA、SA、Type/Length、Payload、FCS）
- 标示 TX_EN 与 RX_DV 的作用期间
- 以 TX_ER、RX_ER 或 CRC 失败标示错误
- 显示速度模式（依时钟判定 1000/100/10 Mbps）
- 解码 MDIO 寄存器读写，追自动协商
- 显示冲突与载波检测事件

### 触发设置

- **帧开始**：以 TX_EN 或 RX_DV 的上升沿触发
- **特定地址**：以 MAC 地址样式触发
- **错误事件**：以 TX_ER 或 RX_ER 拉起触发
- **速度切换**：以时钟频率改变触发（看得到的话）
- **MDIO 活动**：以自动协商的序列触发
- **前置触发**：采集触发点前 10-20%，以便看到帧之前的空闲状态

### 分析要点

1. **确认时钟频率**
1. Gigabit：GTX_CLK 与 RX_CLK 为 125 MHz
1. Fast Ethernet：TX_CLK 与 RX_CLK 为 25 MHz
1. Ethernet：TX_CLK 与 RX_CLK 为 2.5 MHz
1. 实际量频率，并检查抖动
1. **检查帧结构**
1. Preamble：7 bytes 的 0x55
1. SFD：0xD5
1. 目的 MAC：6 bytes
1. 源 MAC：6 bytes
1. Type/Length：2 bytes
1. Payload：46-1500 bytes（含 VLAN tag 时为 1518）
1. FCS：4 bytes（CRC-32）
1. **验证时序**
1. 数据相对于时钟边沿的建立／保持时间
1. TX_EN 与数据之间的时序（应该把整个帧含 preamble 都包住）
1. RX_DV 与数据之间的时序
1. 帧间隔（IFG）：96 个 bit time（Gigabit 时为 96 ns，100 Mbps 时为 960 ns）
1. **监看控制信号**
1. 帧发送期间 TX_EN 应维持高电平
1. 从 preamble 到 FCS 期间 RX_DV 应维持高电平
1. Gigabit 下 COL 很少出现（半双工不常用）
1. CRS 表示检测到载波
1. **自动协商分析**
1. 解码 MDIO 寄存器 0（Control）与 1（Status）
1. 检查寄存器 4（Advertisement）与 5（Link Partner Ability）
1. 确认寄存器 9（1000BASE-T Control）有宣告 Gigabit 能力
1. 确认协商出来的速度与时钟频率一致
1. **Gigabit 专属检查**
1. MAC 给的 GTX_CLK 必须是稳定的 125 MHz
1. RX_CLK 抖动可能较大（是恢复出来的时钟）
1. 8 个数据位全都会用到（不只低 4 bit）
1. 对信号完整性的要求较高

## 常见问题

**时钟问题**

- **症状**：接不到 Gigabit，退回 100 Mbps
- **原因**：GTX_CLK 不稳或频率不对、RX_CLK 恢复失败
- **解法**：检查 GTX_CLK 来源，确认 PHY 的 PLL 锁定，检查信号完整性

**信号完整性**

- **症状**：CRC 错误、Gigabit 下链路偶发中断
- **原因**：反射、串扰、125 MHz 下带宽不足
- **解法**：改善 PCB 布线、加端接电阻、缩短走线

**速度不一致**

- **症状**：接不上或频繁错误
- **原因**：自动协商失败或被关掉、两端固定速度设得不一样
- **解法**：开启自动协商，确认 MDIO 配置，检查 PHY 寄存器

**时序违规**

- **症状**：偶发错误，Gigabit 下尤其明显
- **原因**：建立／保持时间违规、时钟到输出的延迟过大
- **解法**：检查信号完整性、缩短走线、改善布线

**Gigabit 用半双工**

- **症状**：连不上或降速运作
- **原因**：Gigabit 以太网（1000BASE-T）必须全双工
- **解法**：两端都设成全双工，不要宣告半双工能力

**探头负载效应**

- **症状**：不接探头正常，接上探头就失败
- **原因**：逻辑分析仪探头的电容对 125 MHz 信号造成负载
- **解法**：改用高阻抗的有源探头、降低探头负载，或改在带宽较低的点量

## 设计考量

**什么时候用 GMII**

**优点：**

- 单倍数据率（SDR）时序单纯，比较好实现
- 没有 DDR 时序的复杂度
- ASIC/FPGA 内部连接的标准接口
- 用逻辑分析仪比较好调试
- 成熟、大家都熟

**缺点：**

- 引脚数高（24 条信号）
- 引脚吃紧的板子不适合用它做芯片对芯片
- PCB 布线较复杂
- I/O 功耗较高

**典型应用：**

- SoC 内部的 MAC-PHY 连接
- 以 FPGA 为基础的以太网设计
- 教学与参考设计
- 引脚不受限的场合
- 仿真与验证环境

**GMII 与 RGMII 的差别：**

- GMII：24 脚、SDR、125 MHz、时序较单纯
- RGMII：12 脚、DDR、125 MHz、时序较复杂但引脚少
- 芯片对芯片的外部连接大多用 RGMII
- 内部连接或引脚不受限的设计大多用 GMII

## 参考资料

- [IEEE 802.3-2018](https://standards.ieee.org/standard/802_3-2018.html)：Clause 35（GMII 规格）
- [IEEE 802.3z](https://standards.ieee.org/standard/802_3z-1998.html)：光纤上的 Gigabit 以太网
- [IEEE 802.3ab](https://standards.ieee.org/standard/802_3ab-1999.html)：1000BASE-T（铜线上的 Gigabit）
- [Marvell GMII/RGMII Guide](https://www.marvell.com/)
- [TI Gigabit Ethernet PHY Design Guide](https://www.ti.com/lit/an/snla269/snla269.pdf)

______________________________________________________________________

**最后更新**：2026-02-02

## 另请参阅

- [MII / RMII / RGMII / GMII — Protocol Analyzer 设置](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/mii/index.md)
