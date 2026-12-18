# 以太网 MAC-PHY 接口

## 概览

MII（Media Independent Interface）、RMII（Reduced MII）、RGMII（Reduced Gigabit MII）与 GMII（Gigabit MII）是一组标准接口，用来把以太网的 MAC（Media Access Control）控制器接到 PHY（Physical Layer）收发器。这些接口最早定义于 IEEE 802.3，提供一套标准化的方式，把 MAC 逻辑（通常集成在 SoC、微控制器或 FPGA 里）与实际负责以太网线上电气信号的 PHY 芯片分开。有了这层分隔，不同的 PHY 就能搭配各种 MAC 实现，不必为每个组合另做集成。

每个变体在引脚数、时钟频率、实现复杂度与成本之间各有取舍。这一系列接口的演进，反映了以太网速度不断提高，以及持续降低系统成本与复杂度的需求：

- **[MII](https://acute-technology-inc.github.io/support-docs/zh/protocols/mii/mii/index.md)** - 最初的 10/100 Mbps 接口（1995）
- **[RMII](https://acute-technology-inc.github.io/support-docs/zh/protocols/mii/rmii/index.md)** - 减少引脚数的 MII 版本
- **[GMII](https://acute-technology-inc.github.io/support-docs/zh/protocols/mii/gmii/index.md)** - MII 的 Gigabit 扩展
- **[RGMII](https://acute-technology-inc.github.io/support-docs/zh/protocols/mii/rgmii/index.md)** - 减少引脚数的 Gigabit 接口

## 主要特性

- **标准化接口**：IEEE 定义的规格确保广泛兼容
- **MAC 与 PHY 分离**：清楚的架构边界，设计更有弹性
- **支持多种速度**：自动协商与速度调整（10/100/1000 Mbps）
- **双向通信**：TX 与 RX 数据路径各自独立
- **管理接口**：MDC/MDIO 边带信号可配置 PHY（IEEE 802.3 Clause 22/45）
- **引脚数选择**：依变体而定，从 7 脚（RMII）到 24 脚（GMII）
- **时钟弹性**：多种时钟模式（由 MAC 或 PHY 提供）
- **错误通报**：RX/TX 错误各有专属信号
- **业界标准**：所有主要的以太网 PHY 与 MAC 厂商都支持

## 变体比较

| 接口  | 数据宽度  | 时钟频率       | 引脚数 | 速度             | 年份 |
| ----- | --------- | -------------- | ------ | ---------------- | ---- |
| MII   | 4-bit     | 2.5/25 MHz     | 16     | 10/100 Mbps      | 1995 |
| RMII  | 2-bit     | 50 MHz         | 7      | 10/100 Mbps      | 1998 |
| GMII  | 8-bit     | 2.5/25/125 MHz | 24     | 10/100/1000 Mbps | 1998 |
| RGMII | 4-bit DDR | 125 MHz        | 12     | 10/100/1000 Mbps | 2000 |

## 常见应用

**嵌入式系统**

- 以微控制器为核心的以太网设备（常用 RMII）
- IoT 网关与边缘计算设备
- 工业控制与自动化系统
- 单板计算机（Raspberry Pi、BeagleBone）

**网络基础设施**

- 以太网交换机与路由器
- 网络接口卡（NIC）
- 媒体转换器
- PoE（Power over Ethernet）设备

**消费电子**

- 智能电视与机顶盒
- 游戏主机
- 家庭自动化集线器
- 网络附加存储（NAS）

**车载**

- 车载信息娱乐系统
- ADAS（先进驾驶辅助系统）
- 车载以太网网关
- 远程信息处理控制单元

**工业／商用**

- 工厂自动化设备
- 楼宇管理系统
- 安防与监控系统
- POS 终端

**测试与测量**

- 网络分析仪
- 流量发生器
- 协议分析仪
- 嵌入式测试设备

## 怎么选接口

**在这些情况用 MII：**

- 需要 10/100 Mbps，而且设计要简单
- PCB 空间与引脚不是瓶颈
- 需要兼容既有设计
- 分开的 TX/RX 时钟有好处

**在这些情况用 RMII：**

- 引脚数受限
- 10/100 Mbps 就够
- 嵌入式微控制器应用
- 共用时钟可以简化设计

**在这些情况用 GMII：**

- 需要 Gigabit 以太网
- 引脚数不受限
- 偏好单纯的 SDR 设计
- FPGA/ASIC 内部实现

**在这些情况用 RGMII：**

- 需要 Gigabit，而且引脚要少
- 可以接受较复杂的 PCB 布线
- MAC 与 PHY 都支持 DDR
- Gigabit 接口最常见的选择

## 协议文档

点下面的链接看各变体的详细说明：

- **[MII（Media Independent Interface）](https://acute-technology-inc.github.io/support-docs/zh/protocols/mii/mii/index.md)** - 最初的 10/100 Mbps 标准
- **[RMII（Reduced MII）](https://acute-technology-inc.github.io/support-docs/zh/protocols/mii/rmii/index.md)** - 低引脚数的 10/100 Mbps
- **[GMII（Gigabit MII）](https://acute-technology-inc.github.io/support-docs/zh/protocols/mii/gmii/index.md)** - Gigabit 以太网标准
- **[RGMII（Reduced Gigabit MII）](https://acute-technology-inc.github.io/support-docs/zh/protocols/mii/rgmii/index.md)** - 低引脚数的 Gigabit

## 参考资料

- [IEEE 802.3 Standard](https://standards.ieee.org/standard/802_3-2018.html)：以太网标准
- [RMII Specification v1.2](http://ebook.pldworld.com/_eBook/-Telecommunications,Networks-/TCPIP/RMII/rmii_rev12.pdf)：RMII Consortium
- [RGMII Specification v2.0](http://www.hp.com/rnd/pdfs/RGMIIv2_0_final_hp.pdf)：HP/Marvell
- [MII Management Interface Guide](https://www.ieee802.org/3/tutorial/mar02/ge_phys_ser_1_0302.pdf)：MDC/MDIO
- [Microchip Ethernet PHY Guide](https://www.microchip.com/)：应用笔记与时序图

______________________________________________________________________

**最后更新**：2026-02-02

## 另请参阅

- [MII / RMII / RGMII / GMII — Protocol Analyzer 设置](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/mii/index.md)
