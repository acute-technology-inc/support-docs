# MII (Media Independent Interface)

## 什么是 MII？

### 概览

MII（Media Independent Interface）是 IEEE 802.3 定义的第一个标准接口，用来把以太网 MAC 控制器接到 PHY 收发器。它在 1995 年随 Fast Ethernet（100BASE-TX）一起推出，让 MAC 与 PHY 两层清楚分开，硬件架构因此更有弹性。这个接口在每个方向（TX 与 RX）都使用 4 bit 宽的数据路径，时钟各自独立，支持 10 Mbps 与 100 Mbps。后续的 MAC-PHY 接口（RMII、GMII、RGMII）都建立在 MII 之上。

MII 规格不只定义数据接口，也定义了用来配置与监看 PHY 的管理接口（MDC/MDIO）。这个管理接口定义在 IEEE 802.3 Clause 22，现在已是所有以太网 PHY 变体的共通标准。MII 的并行架构实现直接、也容易调试，代价是引脚数比后来那些减少引脚的变体多。

在 10/100 的应用上，MII 有部分已被引脚较少的 RMII 取代，但在 FPGA/ASIC 实现里仍然常见：内部布线不受限，而且较单纯的非 DDR 时序比较好处理。由于运作方式直白，MII 也常出现在教学场合与参考设计中。

## 技术规格

### 数据接口

- **数据宽度**：每个方向 4 bit（nibble）
- **时钟频率**：100 Mbps 为 25 MHz，10 Mbps 为 2.5 MHz
- **引脚数**：16 条数据／控制信号（管理接口另加 2 条）
- **吞吐量**：10/100 Mbps
- **时钟**：TX_CLK 与 RX_CLK 各自独立

### 信号说明

**TX 信号**（MAC 到 PHY，7 条）

- **TXD[3:0]**：发送数据（4 bit 总线）
- **TX_EN**：发送使能（帧发送期间为高电平）
- **TX_CLK**：发送时钟（由 PHY 提供，25 MHz 或 2.5 MHz）
- **TX_ER**：发送错误（可选，用来刻意注入错误）

**RX 信号**（PHY 到 MAC，9 条）

- **RXD[3:0]**：接收数据（4 bit 总线）
- **RX_DV**：接收数据有效（接收到有效帧期间为高电平）
- **RX_CLK**：接收时钟（由 PHY 提供，25 MHz 或 2.5 MHz）
- **RX_ER**：接收错误（表示 PHY 检测到错误）
- **COL**：冲突检测（半双工时使用）
- **CRS**：载波检测（表示介质上有活动）

**管理接口**（2 条，所有变体共用）

- **MDC**：管理数据时钟（最高 2.5 MHz，由 MAC 提供）
- **MDIO**：管理数据 I/O（双向串行数据）

### 时序特性

**时钟规格**

- **100 Mbps 模式**：TX_CLK 与 RX_CLK 为 25 MHz
- **10 Mbps 模式**：TX_CLK 与 RX_CLK 为 2.5 MHz
- **占空比**：典型 40-60%
- **抖动**：最大 ±5%

**数据时序**（典型值）

- **建立时间**：最少 10 ns（数据对时钟）
- **保持时间**：最少 10 ns（时钟后数据维持）
- **时钟到输出**：典型 5-25 ns（PHY 驱动信号时）
- **传播延迟**：同一器件上 TX_CLK 与 RX_CLK 相差在 10 ns 内

**信号转换**

- 数据在各自时钟的上升沿有效
- TX_EN 界定帧发送的起迄
- RX_DV 表示接收到的数据有效
- 所有信号都与各自的时钟同步

## 解码器设置

用逻辑分析仪分析 MII 时，请照以下设置：

### 信号接法

**最少配置**（只看数据，14 个通道）

- TXD[3:0]：4 个通道
- TX_EN、TX_CLK、TX_ER：3 个通道
- RXD[3:0]：4 个通道
- RX_DV、RX_CLK、RX_ER：3 个通道

**完整配置**（加上冲突／载波，16 个通道）

- 再加 COL 与 CRS：2 个通道

**含管理接口**（共 18 个通道）

- 再加 MDC 与 MDIO：2 个通道

### 采样需求

- **最低采样率**：100 MS/s（25 MHz 时钟的 4 倍）
- **建议值**：200-250 MS/s，波形较干净
- **10 Mbps 时**：最低 25 MS/s，建议 50 MS/s

### 解码器参数

- **Interface Type**：MII
- **Speed**：10 Mbps 或 100 Mbps（通常由时钟频率自动判定）
- **Clock Edge**：上升沿（MII 的标准）
- **Frame Format**：Ethernet II（DIX）或 IEEE 802.3
- **MDIO Decoding**：有接管理信号时启用
- **Error Detection**：启用 TX_ER 与 RX_ER 监看
- **FCS Validation**：启用 CRC 检查

### 显示选项

- TX 与 RX 数据分开显示并附时间戳
- 显示以太网帧栏位（preamble、地址、type/length、payload、FCS）
- 标示 TX_EN 与 RX_DV 的作用期间
- 以 TX_ER、RX_ER 或 CRC 失败标示错误
- 显示 COL 与 CRS 事件，供半双工分析
- 解码 MDIO 的寄存器读写

### 触发设置

- **帧开始**：以 TX_EN 或 RX_DV 的上升沿触发
- **特定地址**：以 TXD 或 RXD 里的 MAC 地址样式触发
- **错误事件**：以 TX_ER 或 RX_ER 拉起触发
- **冲突**：以 COL 拉起触发（半双工调试）
- **MDIO 活动**：以 MDC/MDIO 的起始条件触发
- **前置触发**：采集触发点前 10-20%，以便看到空闲状态

### 分析要点

1. **确认时钟频率**
1. 100 Mbps 模式为 25 MHz
1. 10 Mbps 模式为 2.5 MHz
1. 检查时钟的稳定度与抖动
1. **检查帧结构**
1. Preamble：7 bytes 的 0x55
1. SFD（Start Frame Delimiter）：0xD5
1. 目的 MAC：6 bytes
1. 源 MAC：6 bytes
1. Type/Length：2 bytes
1. Payload：46-1500 bytes
1. FCS（CRC-32）：4 bytes
1. **验证时序**
1. 数据相对于时钟边沿的建立／保持时间
1. TX_EN 与数据之间的时序
1. RX_DV 与数据之间的时序
1. 帧间隔（IFG）：最少 96 个 bit time（100 Mbps 时为 9.6 µs）
1. **监看控制信号**
1. 整个帧期间 TX_EN 应维持高电平
1. 从 preamble 到 FCS 期间 RX_DV 应维持高电平
1. COL 表示半双工下发生冲突
1. CRS 表示检测到载波
1. **MDIO 事务**
1. 监看 PHY 寄存器的配置
1. 检查自动协商的结果
1. 确认链路状态
1. 读取 PHY 能力

## 常见问题

**时钟问题**

- **症状**：完全没有通信，或数据是乱的
- **原因**：缺少 TX_CLK 或 RX_CLK、频率不对
- **解法**：确认 PHY 已供电并完成配置，检查晶振

**时序违规**

- **症状**：偶发错误、CRC 失败
- **原因**：建立／保持时间违规、走线过长
- **解法**：改善 PCB 布线、缩短走线、检查信号完整性

**帧错误**

- **症状**：RX_ER 被拉起、FCS 错误
- **原因**：PHY 检测到编码错误、信号质量不佳
- **解法**：检查线材、接头与 PHY 配置

**半双工冲突**

- **症状**：COL 经常被拉起
- **原因**：多个设备同时发送
- **解法**：确认两端的双工设置一致，考虑改用全双工

**没有链路**

- **症状**：CRS 一直没有拉起，收不到 RX 数据
- **原因**：PHY 检测不到载波、线材问题、双工设置不一致
- **解法**：检查线材，用 MDIO 确认 PHY 的链路状态，检查自动协商

**MDIO 通信失败**

- **症状**：PHY 对读写没有响应
- **原因**：PHY 地址不对、MDC 频率太高
- **解法**：确认 PHY 地址的管脚配置，降低 MDC 频率

## 参考资料

- [IEEE 802.3-2018](https://standards.ieee.org/standard/802_3-2018.html)：Clause 22（MII 规格）
- [Fast Ethernet MII Tutorial](https://www.ieee802.org/3/tutorial/mar02/ge_phys_ser_1_0302.pdf)
- [TI Ethernet PHY Design Guide](https://www.ti.com/lit/an/snla207/snla207.pdf)
- [MII Timing Diagrams](https://www.analog.com/en/technical-articles/mii-rmii-interface-for-ethernet.html)

______________________________________________________________________

**最后更新**：2026-02-02

## 另请参阅

- [MII / RMII / RGMII / GMII — Protocol Analyzer 设置](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/mii/index.md)
