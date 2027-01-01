# 逻辑分析仪模式

逻辑分析仪模式可让您采集并分析数字信号，具备高级触发、时序分析与总线解码等功能。

**初次使用逻辑分析仪？** 请依 [快速开始教程](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/quick-start/index.md) 逐步完成从连线到导出的完整流程。

## 主要功能

### 强大的分析工具

- 总线解码

  ______________________________________________________________________

  解码 I2C、SPI、UART、I3C 等众多协议

  [了解更多](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/bus-decode/index.md)

- 游标

  ______________________________________________________________________

  最多可放置 25 个游标，进行精确时序分析

  [了解更多](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/cursor/index.md)

- 波形统计

  ______________________________________________________________________

  测量周期、频率、脉冲宽度、延迟等

  [了解更多](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/navigate-report/#waveform-statistics)

- 时序检查（Timing Check）

  ______________________________________________________________________

  导入 CSV 时序配置文件，自动化电源序列验证

  [了解更多](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/power-sequence-validation/index.md)

### 强大的触发选项

逻辑分析仪支持多种触发类型，适用于不同的采集情境：

- 触发设置

  ______________________________________________________________________

  单级 / 多级 / 宽度 / 超时 / 外部触发

  [了解更多](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/trigger-settings/index.md)

- 协议触发

  ______________________________________________________________________

  设置协议事件的触发条件

  [了解更多](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/trigger-settings/index.md)

### 多种采集设置

- 存储模式

  ______________________________________________________________________

  存储至设备 RAM / PC RAM / PC 硬盘（Waveform Logger），以及过渡存储以支持长时间采集

  [了解更多](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/capture-settings/#storage-modes)

- 采集模式

  ______________________________________________________________________

  异步（时序分析）模式 / 同步（状态分析）模式

  [了解更多](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/advanced-capture/index.md)

### 整合功能

- 堆叠示波器

  ______________________________________________________________________

  连接支持的示波器，结合逻辑与模拟分析

  [了解更多](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/stack-oscilloscope/index.md)

- 多种导出选项

  ______________________________________________________________________

  保存为 VCD、二进制、MATLAB 或 DGW/PGV 格式

  [了解更多](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/export-data/index.md)

## 典型工作流程

### 基本信号采集与测量

1. [设置通道](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/channel-labels/index.md) 与 [触发](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/trigger-settings/index.md)
1. [采集波形](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/capture-settings/index.md)
1. [放置游标](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/cursor/index.md) 测量时序
1. [保存结果](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/export-data/index.md)

**适用场景：** 测量时钟频率、脉冲宽度或时序关系。

### 协议调试

1. 使用 [快速设置（Quick Settings）](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/quick-start/#step-2-capture-settings) 设置您的协议
1. [采集协议事务](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/capture-settings/index.md)
1. 在报告区 [查看解码结果](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/navigate-report/index.md)
1. [导出解码报告](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/export-data/#export-decode-reports) 供文档使用

**适用场景：** 调试 I2C、SPI、UART 或其他总线协议。

### 水平时序验证

1. [导入 CSV](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/power-sequence-validation/index.md) 时序规格
1. 设置 [自动测量](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/navigate-report/#waveform-statistics)
1. 采集并验证结果
1. [导出报告](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/export-data/index.md) 含 Pass/Fail 状态

**适用场景：** 生产测试、设计验证、合规测试。

### 信号完整性分析

1. 启用 [硬件毛刺滤波器](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/advanced-capture/#hardware-glitch-filter)
1. 以 [高采样率](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/capture-settings/index.md) 采集
1. 使用 [堆叠示波器](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/stack-oscilloscope/index.md) 查看模拟波形
1. 以 [软件滤波器](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/advanced-capture/#software-glitch-filter) 比较滤波前后结果

**适用场景：** 识别噪声、毛刺或信号品质问题。

## 文档结构

**快速入门**

- [了解界面](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/interface-guide/index.md)：认识 UI 组件与布局
- [快速开始教程](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/quick-start/index.md)：初学者逐步导览

**采集数据**

- [采集设置](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/capture-settings/index.md)：设置触发、内存与门限电平
- [触发设置](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/trigger-settings/index.md)：设置触发类型与条件
- [高级采集设置](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/advanced-capture/index.md)：异步/同步模式与毛刺滤波

**分析波形**

- [浏览波形数据](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/navigate-data/index.md)：浏览已采集的数据
- [通道标签](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/channel-labels/index.md)：自定义通道标签
- [游标测量](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/cursor/index.md)：以游标进行精确时序测量
- [浏览报告](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/navigate-report/index.md)：浏览分析结果

**文件操作**

- [打开与保存文件](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/file-operations/index.md)：管理波形文件与导入数据
- [导出数据](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/export-data/index.md)：导出为多种格式与批量操作

**高级功能**

- [电源序列验证](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/power-sequence-validation/index.md)：以自定义时序配置文件自动化水平时序验证
- [堆叠外部示波器](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/stack-oscilloscope/index.md)：整合外部示波器进行分析

**偏好设置**

- [环境选项](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/preferences/index.md)：环境设置集合
- [键盘快捷键](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/keyboard-shortcuts/index.md)：管理常用快捷键
