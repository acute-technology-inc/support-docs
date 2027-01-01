# 了解界面

了解逻辑分析仪界面布局，以及各组件如何协同工作以完成信号采集与分析。 无论您是否拥有 Acute 逻辑分析仪产品，都可以依本指南操作。若您尚未拥有设备，可在软件中以演示模式（Demo Mode）运行。

## 主窗口概览

逻辑分析仪界面分为多个区域，各自在采集与分析流程中扮演特定角色。

逻辑分析仪模式的用户界面

## 界面组件

### 1. 工具栏

工具栏位于窗口顶部，提供采集设置与控制的快速访问。

**主要功能**

- [**快速设置（Quick Settings）**](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/quick-start/#step-2-capture-settings)：快速且便利的协议设置预设。

- [**采集设置（Capture Settings）**](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/capture-settings/index.md)：设置采集模式、采样率、内存深度、门限电平等。

  - 采样率：设置时序模式的内部时钟频率
  - 门限电平：设置逻辑检测的电压电平
  - 内存深度：设置采集内存使用量
  - 触发设置：设置触发类型与条件

- **开始（Start）与停止（Stop）按钮**：开始或结束采集流程。

在采集任何数据之前，请务必先检查**采集设置（Capture Settings）**。选择所需的采集模式、采样率、采集时长、端口、电压，以及其他与您测量需求相关的设置。这些选项取决于您正在测量的对象。

Note

界面可能因逻辑分析仪型号而略有不同。上图截图来自 TravelLogic 应用程序。

若要进一步了解采集设置的配置，请参阅本用户指南的 [采集设置（Capture Settings）](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/capture-settings/index.md) 章节。

### 2. 通道标签

通道标签区域显示已设置的通道、总线与协议解码器，用于标示信号以便识别。此区域位于波形区左侧。您可在此添加、删除、设置或重新排列通道顺序。

若要进一步了解通道标签的配置，请参阅本用户指南的 [通道标签（Channel Labels）](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/channel-labels/index.md) 章节。

### 3. 波形区

完成数据采集后，波形区即为显示采集数据的位置。您可使用鼠标滚轮放大或缩小波形。在视口内按住并拖动可左右平移。

**波形区显示内容**

- 数字信号转换（0/1 逻辑电平）
- 底部时间刻度
- 触发点标记（通常位于中央或用户定义位置）
- 用于测量的游标线
- 总线解码注释（若已启用）
- 注释与标记（若已添加）

若要进一步了解波形区的详细操作，请参阅本用户指南的 [浏览波形数据（Navigate the data）](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/navigate-data/index.md) 章节。

### 4. 报告窗口

在波形区下方显示分析结果。

**报告类型：**

1. **通道状态（Channel Status）**

   - 显示逻辑电平转换
   - 状态变更的时间戳
   - 数值历史记录

1. **总线解码结果（Bus Decode Results）**

   - 协议层级事务
   - 地址、数据与控制信息
   - 错误检测与标志
   - 可自定义栏位

1. **波形测量统计（Waveform Measurement Statistics）**

   - 周期与频率测量
   - 脉冲宽度分析
   - 通道间延迟
   - 边沿计数

**报告工具栏功能：**

- 切换报告类型
- 导出为 CSV/TXT
- 设置栏位
- 保存报告设置

若要进一步了解报告区的详细功能，请参阅本用户指南的 [浏览报告（Navigate the report）](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/navigate-report/index.md) 章节。

### 5. 状态栏

显示设备连接与采集状态信息。

**位置：** 窗口底部

**显示信息：**

- 设备连接状态（已连接/已断开连接）
- 设备型号与序列号
- 采集状态（空闲/运行中/已停止）
- 当前采样率
- 内存使用量

**指示灯：**

- 绿色：设备已连接且就绪
- 红色：设备已断开连接或发生错误
- 黄色：采集进行中

## 各组件如何协同工作

**工具栏 ↔ 波形区**：

- 工具栏设置决定采集与显示的内容
- 波形缩放影响可见细节，但不改变采集设置

**通道标签 ↔ 波形区**：

- 标签控制显示哪些信号
- 重新排列标签会改变波形显示顺序
- 标签设置影响解码与显示

**波形区 ↔ 报告窗口**：

- 波形中的游标可限制报告范围
- 点击报告行会高亮对应的波形位置
- 解码设置同时影响波形注释与报告内容

## 接下来？

- [快速开始（Quick Start）](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/quick-start/index.md)：工作流程入门指南

- [采集设置（Capture Settings）](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/capture-settings/index.md)：设置工具栏参数

- 导航：

  - [浏览波形数据（Navigate the data）](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/navigate-data/index.md)：波形操作详解
  - [浏览报告（Navigate the report）](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/navigate-report/index.md)：了解报告显示
