# 概览

Protocol Analyzer 模式实时采集并解码总线协议流量，让您立即看到协议层级的通信。

Protocol Analyzer 模式侧重协议层级分析，而非信号层级时序。它会自动解码总线事务，并以易读的报告格式呈现。

**与 Logic Analyzer 的主要差异：**

- 采集过程中实时解码协议
- 以报告为主的视图（波形显示为可选）
- 三种操作模式对应不同使用场景
- 针对高速协议采集优化

______________________________________________________________________

## 操作模式

### Protocol Analyzer

实时采集并立即显示。数据在采集时即回传 PC 实时显示。

**适合：** 快速协议调试与交互式分析

了解更多：[采集模式](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/capture-modes/#protocol-analyzer)

### Protocol Logger

采集到磁盘，不做实时处理。数据保存为 .LOG 文件，可稍后分析。

**适合：** 长时间采集与高数据率协议

了解更多：[采集模式](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/capture-modes/#protocol-logger)

### Protocol Monitor

采集到设备内存，通过触发取回数据。数据保留在设备中，直到触发或手动停止。

**适合：** 长时间监控特定事件

了解更多：[采集模式](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/capture-modes/#protocol-monitor)

______________________________________________________________________

## 快速开始

1. [选择协议并设置通道](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/protocol-settings/index.md)
1. [选择操作模式](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/capture-modes/index.md)
1. 配置[内存设置](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/operating-modes/index.md)
1. 可选：启用 [Show Waveforms](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/show-waveforms/index.md) 以查看信号层级
1. 开始采集（按 Enter）
1. 使用[搜索](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/search/index.md)查找特定事务

______________________________________________________________________

## 主要功能

### 协议支持

支持数十种协议，包括：

- I2C、SPI、UART
- CAN、LIN、I3C
- USB PD、eSPI、eMMC
- 以及更多

### 分析工具

- **实时解码：** 采集时实时查看协议数据
- **搜索功能：** 查找特定地址、数据或样式
- **统计：** 分析流量样式与错误率
- **详细视图：** 检查复杂的协议事务
- **导出：** 将报告保存为 .TXT 或 .CSV

### 集成

- **转换为 Logic Analyzer：** 切换模式做信号层级分析
- **堆叠示波器：** 结合协议与模拟分析（需启用波形）

______________________________________________________________________

## 文档章节

- [文件操作](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/file-operations/index.md) — 打开、保存与导出文件
- [键盘快捷键](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/keyboard-shortcuts/index.md) — 快捷键速查
- [采集模式](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/capture-modes/index.md) — Analyzer、Logger 与 Monitor 模式
- [协议设置](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/protocol-settings/index.md) — 设置协议参数
- [操作模式](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/operating-modes/index.md) — 内存与停止条件
- [Show Waveforms](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/show-waveforms/index.md) — 启用波形显示
- [搜索](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/search/index.md) — 查找特定协议数据
- [窗口管理](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/window-management/index.md) — 报告与导航
- [详细与统计](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/detail-statistics/index.md) — 检查与分析数据
- [光标](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/cursor/index.md) — 光标操作（需启用波形）

______________________________________________________________________

## 何时使用 Protocol Analyzer

**选择 Protocol Analyzer 模式的时机：**

- 需要查看协议事务，而非原始信号时序
- 实时解码很重要
- 处理复杂的多字节协议
- 调试协议层级问题（寻址、数据错误等）
- 采集高速协议流量

**选择 Logic Analyzer 模式的时机：**

- 需要精确的时序测量
- 关注信号完整性
- 处理非标准或自定义协议
- 调试电气问题
- 需要对信号样式做高级触发
