# 文件操作

从各种来源打开、保存及导入波形文件。

## 基本文件操作

### 打开文件

从磁盘加载先前保存的波形文件。

支持格式：

- TravelLogic 波形文件 (\*.TLW)
- 逻辑分析仪波形文件 (\*.LAW)

### 保存文件

以现有文件名将当前采集结果保存至磁盘。

### 另存为

以新文件名保存，并可选择指定存储范围。

**主要格式：**

- **TravelLogic 文件 (\*.TLW)** — 原生格式，保留所有设置

**其他格式：** 若要导出为其他格式，请参阅 [导出数据](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/export-data/index.md)。

### 全部保存

一次将所有打开的逻辑分析仪与协议分析仪窗口保存至文件。

**使用场景：** 在一次操作中快速保存来自不同窗口的多笔采集结果。

______________________________________________________________________

## 导入数据

### 导入 CSV

将以文本格式存储的数字或模拟数据转换为 TLW 格式，以便查看与分析。

**位置：** 工具栏 → 文件（File）→ 导入 CSV（Import CSV）

**要求：** 必须连接硬件设备。

**支持格式：**

#### 1. Agilent LA Module CSV 文本文件

从 Agilent LA 软件导出 Module CSV 文本文件格式。

**从 Agilent 软件导出：**

- 打开 .Ala 文件
- 工具栏 → 文件（File）→ 导出（Export...）
- 选择 Module CSV Text File 格式

#### 2. Tektronix TLA 数据交换格式

从 TLA 软件导出 Data Exchange Format。

**从 TLA 软件导出：**

- 单击 文件（File）→ 导出数据（Export Data...）
- 选择 TLA Data Exchange Format

#### 3. LA 文本文件

导入可自定义格式设置的通用文本文件。

**需配置的项目：**

- 分隔字符
- 数据起始行（用作通道标签名称）
- 时间字段格式

#### 4. DSO 文本文件

从支持的设备导入示波器波形数据。

**支持设备：**

- BF6264B、BF7000 系列、BF7264 Pro
- LA3068B、LA3134B、LA4068B、LA4136B
- TL3134B、TL3234B+、TL4131B、TL4234B

**功能：**

- 可选择多个文件导入
- 可为各文件设置个别数据处理模式
- 从前 10 行自动检测采样率／间隔与触发位置

**单位指定：**

必须指定电压测量的基本单位：

**以 mV 为例（默认）：**

- 数据值：1357
- 解读为：1.357V

**以 μV 为例：**

- 数据值：135790
- 解读为：0.13579V

**差分信号模式：**

- 正负通道设置必须一致
- 正负通道数量必须相等

#### 5. 自定义格式

按所需格式排列数据，以导入其他逻辑分析仪的波形。

______________________________________________________________________

## 文件格式参考

### 支持的文件格式

**打开：**

- \*.TLW（TravelLogic Waveform）：原生格式，保留完整设置
- \*.LAW（Logic Analyzer Waveform）：旧版格式

**保存：**

- \*.TLW（TravelLogic Waveform）：建议格式

**导入：**

- Agilent LA Module CSV
- Tektronix TLA Data Exchange Format
- 通用 LA 文本文件
- DSO 文本文件
- 自定义格式文件

**导出：** 关于 VCD、MATLAB、二进制及其他导出格式，请参阅 [导出数据](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/export-data/index.md)。

______________________________________________________________________

## 提示与最佳实践

### 整理文件

- 使用含日期的描述性文件名（例如 `i2c_sensor_2026-03-10.tlw`）
- 保存参考波形以便比对
- 使用 .TLW 格式保留解码设置与波形

### 从其他分析仪导入

- 确认采样率与时基兼容性
- 导入前验证通道映射
- 先以小型文件测试以确认格式
- 导入 CSV 时必须连接硬件设备

### 文件兼容性

- .TLW 文件保留所有设置与解码配置
- 使用「全部保存」可快速备份多个打开窗口
- 可打开旧版 .LAW 文件，但建议另存为 .TLW

______________________________________________________________________

## 相关主题

- [导出数据](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/export-data/index.md)：将波形与报告导出为多种格式
- [偏好设置](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/preferences/index.md)：设置工作目录与自动保存行为
- [浏览波形数据](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/navigate-data/index.md)：保存与还原通道标签配置
