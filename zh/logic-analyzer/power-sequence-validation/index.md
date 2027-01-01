# 电源序列验证

Note

此功能不支持 [TravelBus 系列](https://www.acute.com.tw/en/product/217) 产品。

## 概览

在前面的章节中，我们介绍了[波形统计](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/navigate-report/#waveform-statistics)与[游标](https://acute-technology-inc.github.io/support-docs/zh/logic-analyzer/cursor/index.md)，供您对采集的数据进行测量分析。这两项工具可应用于调试中的各种场景。

这在现代电子系统中非常重要。一些使用案例如：

- 主板上的电源开/关序列验证
- 重复的测量序列
- 设计验证

在本章节中，我们将说明如何进一步为这些测量加入限制条件，以确保时序符合要求，并确保逐步对元件供电与断电的电源序列正确，避免造成损坏。

## 逐步操作流程

1. 在工具栏的\*\*高级采集（Adv. Capture）**选项卡中找到**时序检查（Timing Check）\*\*按钮，点击以打开时序检查对话框。
1. 选择要使用的配置文件（.csv）。
1. 选择要进入的模式：\*\*时序检查（Timing Check）\*\*或 **H/W Strap**。
1. 设置完成后，点击\*\*开始（Start）\*\*按钮开始采集。
1. 完成后，软件会分析结果并显示每项测量的 Pass/Fail 状态。

下方为时序检查报告的示例画面：

## 配置文件格式

以下说明如何构建配置文件。配置文件为 CSV 格式，由多个区段组成，各区段定义所需的采集设置。

**配置文件格式要求**

- 每个区段开头为字段名称
- 以逗号分隔数值
- 每个区段结尾以分号（;）结束
- 双斜线（//）后的注释会被忽略

有效格式示例：

```
[SampleRate]
200MHz
;
```

```
[DigitalSampleRate]
25MHz
;
```

若需要示例配置文件供参考，请联系我们：[service@acute.com.tw](mailto:service@acute.com.tw)。

## 设置速查表

### SampleRate

输入采样率数值，单位：**MHz**、**KHz**、**Hz**。

示例：

```
[SampleRate]
200MHz
;
```

Note

可使用的最大采样率范围会受通道数量与触发类型影响。最小采样率不可低于 **100 kHz**。

若设置了 `SampleRate`，`AnalogSampleRate` 与 `DigitalSampleRate` 将会设为相同数值。

### AnalogSampleRate

Note

此设置仅适用于[混合信号示波器（Mixed-Signal Oscilloscope）](https://www.acute.com.tw/en/product/214)系列。

输入模拟采样率数值，单位：**MHz**、**KHz**、**Hz**。

示例：

```
[AnalogSampleRate]
100MHz
;
```

### DigitalSampleRate

输入数字采样率数值，单位：**MHz**、**KHz**、**Hz**。

示例：

```
[DigitalSampleRate]
100MHz
;
```

### ChannelNumber

Note

此设置仅适用于 [TravelLogic](https://www.acute.com.tw/en/product/218) 系列。

Note

可用通道数量会依采样率以及是否启用/禁用过渡存储模式而有所不同。

指定要使用的通道数量。

| 采样率          | LA 非过渡模式   | LA 过渡模式     |
| --------------- | --------------- | --------------- |
| 2 GHz           | 0:3（4 通道）   | 0:2（3 通道）   |
| 1 GHz           | 0:7（8 通道）   | 0:5（6 通道）   |
| 500 MHz         | 0:15（16 通道） | 0:11（12 通道） |
| 250 MHz, 200MHz | 0:31（32 通道） | 0:23（24 通道） |

示例：

```
[ChannelNumber]
24
;
```

### RecordLength

设置录制内存深度。单位：**MB**、**Mb**。

最大录制内存深度依不同型号而异。数值不可低于 16 Mb。

示例：

```
[RecordLength]
100Mb
;
```

### TransitionalMode

启用或禁用过渡存储模式。

设为 **1** 以启用过渡存储模式，**0** 以禁用。

示例：

```
[TransitionalMode]
1 // 过渡存储模式 ON
;
```

Note

使用[混合信号示波器（Mixed-Signal Oscilloscope）](https://www.acute.com.tw/en/product/214)系列的模拟通道时，此设置会被忽略。

### Threshold

设置逻辑电平检测的门限电平。单位：**mV** 或 **V**。

[TravelLogic](https://www.acute.com.tw/en/product/218) 系列的门限电平范围为 ±5V。

[混合信号示波器（Mixed-Signal Oscilloscope）](https://www.acute.com.tw/en/product/214) 系列的门限电平范围为 ±20V。

示例：

```
[Threshold]
1.6V // Ch 00-07
1.5V // Ch 08-15
1.2V // Ch 16-23 or secondary for Ch00-07
2.5V // Ch 24-31 or secondary for Ch08-15
;
```

Note

TravelLogic 系列启用施密特电路功能时，Channel 16-31 将变为次要参考门限电平。混合信号示波器系列不受影响。

### UseSchmittCircuit

[TravelLogic](https://www.acute.com.tw/en/product/218) 系列设为 **1** 以启用施密特电路功能，**0** 以禁用。这会影响电压电平参数的意义，且可用通道数上限将降至 16 通道。

[混合信号示波器（Mixed-Signal Oscilloscope）](https://www.acute.com.tw/en/product/214) 系列使用此参数启用硬件施密特电路迟滞功能，可用通道数不受影响。

示例：

```
[UseSchmittCircuit]
1 // 输入 1 以启用施密特电路
;
```

### Hysteresis

Note

此参数仅适用于[混合信号示波器（Mixed-Signal Oscilloscope）](https://www.acute.com.tw/en/product/214)系列。

启用或禁用硬件施密特电路迟滞功能。设为 **1** 以启用，**0** 以禁用。

示例：

```
[Hysteresis]
1 // 输入 1 以启用硬件施密特电路迟滞功能
;
```

### Channel

通道设置及其属性。各字段定义如下：

1. 通道选择：`CH0`（数字通道 0）、`CH(A)0`（模拟通道 0）
1. 标签名称：最多 31 个英数字符
1. 模式（*选填*）：*TimingCheck*、*HwStrap* 或 *TimingCheck+HwStrap*

| 模式                | 说明                                    |
| ------------------- | --------------------------------------- |
| TimingCheck         | 通道仅用于时序检查，在 H/W Strap 中隐藏 |
| HwStrap             | 通道仅用于硬件 Strap，在时序检查中隐藏  |
| TimingCheck+HwStrap | 两种模式皆可用                          |

1. 预期最大电压（*选填*）：模拟通道使用，单位：**mV**、**V**
1. 预期最小电压（*选填*）：模拟通道使用，单位：**mV**、**V**

示例（数字通道）：

```
[Channel]
CH20, MyData0, HwStrap
CH22, MyData1, TimingCheck
CH24, MyData2, TimingCheck+HwStrap
;
```

示例（模拟通道）：

```
[Channel]
// (Analog Channel settings. ONLY for Mixed-Signal Oscilloscope series)
CH(A)1, VCC (1.8V) //Analog CH1, Using the default voltage division and offset
CH(A)2, VDD (1.5V) //Analog CH2, Using the default voltage division and offset
CH(A)3, AAA, TimingCheck, 1.5V // Analog CH3, Set up the max voltage division
CH(A)4, BBB,, 1.0V // Analog CH4, Set up the max voltage division
CH(A)5, CCC,, 2.0V, 1.0V // Analog CH5, Set up the max & min voltage division
;
```

Tip

此区段可接受多行输入。

### AnalogChannel

Note

此区段仅适用于[混合信号示波器（Mixed-Signal Oscilloscope）](https://www.acute.com.tw/en/product/214)系列。

设置模拟通道及其属性。各字段定义如下：

1. 通道选择：`CH(A)0`（模拟通道 0）。MSO3000 系列请使用 `DSO CH1` 表示模拟通道 1。

1. 标签名称：最多 31 个英数字符

1. 电压档位：

   单位：**V**、**mV**

1. 电压偏移：

   单位：**V**、**mV**

1. （*选填*）探头衰减

   Note

   仅适用于 MSO3000 系列。

1. （*选填*）带宽限制：单位：**FULL**、**20MHz**、**100MHz**

   Note

   仅适用于 MSO3000 系列。

1. （*选填*）耦合：单位：**DC**、**AC**

   Note

   仅适用于 MSO3000 系列。

示例：

```
[AnalogChannel] // MSO3K settings sample
// Analog CH1, display name is MyVolt1, voltage division 1V, voltage offset +1.0 division, x10 probe attenuation, FULL bandwidth, DC coupling
DSO CH1, MyVolt1, 1V, 1.0, 10, FULL, DC

// Analog CH4, display name is MyVolt2, voltage division 500mV, voltage offset -3.0 division, x1 probe attenuation, bandwidth limited to 20MHz, AC coupling
DSO CH4, MyVolt2, 500mV, -3.0, 1, 20MHz, AC
;

[AnalogChannel] // MSO2K settings sample
CH(A)3, MyVolt5, 1V, 1.0 //Analog CH3, display name is MyVolt5, voltage division 1V, voltage offset +1.0 division
;
```

### Trigger

单行输入，定义触发条件。各字段定义如下：

1. 触发通道标签：参照 `Channel` 中定义的标签

1. 触发类型：

   - `CHANNEL_LOW`
   - `CHANNEL_HIGH`
   - `CHANNEL_ANY`
   - `CHANNEL_RISING`
   - `CHANNEL_FALLING`
   - `CHANNEL_CHANGING`
   - `ANALOG_CH_RISING`（仅适用于混合信号示波器系列）
   - `ANALOG_CH_FALLING`（仅适用于混合信号示波器系列）

1. 模式（*选填*）：*TimingCheck*、*HwStrap* 或 *TimingCheck+HwStrap*

1. 电压（*选填*）：模拟通道使用，单位：**mV**、**V**

示例：

MyData2 通道标签（对应 [`Channel`](#channel) 中的设置）在 HwStrap 模式下上升时触发

```
[Trigger] 
MyData1, CHANNEL_RISING, HwStrap
;
```

MyData2 通道标签（对应 [`Channel`](#channel) 中的设置）在 TimingCheck 模式下上升时触发

```
[Trigger] 
MyData2, CHANNEL_RISING, TimingCheck
;
```

模拟通道上升（VCC (1.8V)）

```
[Trigger] //Analog Trigger (Only for MSO series)
// Triggered when Analog Ch1 rising equal or more than 1.5V
VCC (1.8V), ANALOG_CH_RISING, TimingCheck, 1.5V
;
```

### TriggerPosition

设置内存中的触发点位置。单位：**%**。

示例：

```
[TriggerPosition]
20% // 将触发位置设为 20%
;
```

### RangeStart

使用游标参考设置测量起始位置。

可接受值：**CursorA** 至 **CursorZ**。

示例：

```
[RangeStart]
CursorS // 测量从 Cursor S 开始
;
```

### RangeEnd

使用游标参考设置测量结束位置。

可接受值：**CursorA** 至 **CursorZ**。

示例：

```
[RangeEnd]
CursorE // 测量在 Cursor E 结束
;
```

### TimingCheck

多行输入，定义时序测量与规格。各字段定义如下：

1. 规格名称：仅供显示

1. 规格说明：仅供显示

1. 目标 CH A：参照 [`Channel`](#channel) 中定义的通道标签

1. 目标 CH B：参照 [`Channel`](#channel) 中定义的通道标签

1. 时序检查类型：

   - `CHA_RISE_TO_CHB_RISE`：第一个 CH A 上升沿至第一个 CH B 上升沿
   - `CHA_RISE_TO_CHB_FALL`：第一个 CH A 上升沿至第一个 CH B 下降沿
   - `CHA_FALL_TO_CHB_RISE`：第一个 CH A 下降沿至第一个 CH B 上升沿
   - `CHA_FALL_TO_CHB_FALL`：第一个 CH A 下降沿至第一个 CH B 下降沿
   - `CHA_RISE_TO_NEXT_CHB_RISE`：第一个 CH A 上升沿之后的下一个 CH B 上升沿
   - `CHA_RISE_TO_NEXT_CHB_FALL`：第一个 CH A 上升沿之后的下一个 CH B 下降沿
   - `CHA_FALL_TO_NEXT_CHB_RISE`：第一个 CH A 下降沿之后的下一个 CH B 上升沿
   - `CHA_FALL_TO_NEXT_CHB_FALL`：第一个 CH A 下降沿之后的下一个 CH B 下降沿
   - `CHA_RISE_TO_PREV_CHB_RISE`：第一个 CH A 上升沿至前一个 CH B 上升沿
   - `CHA_RISE_TO_PREV_CHB_FALL`：第一个 CH A 上升沿至前一个 CH B 下降沿
   - `CHA_FALL_TO_PREV_CHB_RISE`：第一个 CH A 下降沿至前一个 CH B 上升沿
   - `CHA_FALL_TO_PREV_CHB_FALL`：第一个 CH A 下降沿至前一个 CH B 下降沿
   - `CHA_RISE_TO_FAREST_CHB_RISE`
   - `CHA_RISE_TO_FAREST_CHB_FALL`
   - `CHA_FALL_TO_FAREST_CHB_RISE`
   - `CHA_FALL_TO_FAREST_CHB_FALL`
   - `CHA_HIGH_TIME`
   - `CHA_LOW_TIME`
   - `CHA_HIGH_PULSE_COUNT`
   - `CHA_LOW_PULSE_COUNT`
   - `CHA_RISE_EDGE_COUNT`
   - `CHA_FALL_EDGE_COUNT`
   - `CHA_EDGE_COUNT`

   以下测量仅适用于[混合信号示波器（Mixed-Signal Oscilloscope）](https://www.acute.com.tw/en/product/214)系列。

   - `CHA_SLEW_RATE`
   - `CHA_V_MAX`
   - `CHA_V_MIN`
   - `CHA_V_PP`
   - `CHA_V_HIGH`
   - `CHA_V_LOW`
   - `CHA_V_AMPLITUDE`
   - `CHA_V_MEAN`
   - `CHA_RISE_TIME`
   - `CHA_FALL_TIME`

1. 下限：

   时间测量单位：**ns**、**us**、**ms**、**s**

   电压测量单位：**mV**、**V**

   转换速率测量单位：**mV/us**、**mV/ms**、**V/us**、**V/ms**

   `X` 表示无限制。

1. 上限：

   时间测量单位：**ns**、**us**、**ms**、**s**

   电压测量单位：**mV**、**V**

   转换速率测量单位：**mV/us**、**mV/ms**、**V/us**、**V/ms**

   `X` 表示无限制。

1. （*选填*）CH A 参考电压

   模拟通道使用，单位：**mV**、**V**

   示例：90% 表示参考通道电压的 90%。

   示例：1.5V 表示直接设置参考电压。

   电压测量[锚定到参考通道边沿](#ref-anchor)时，这一字段改为 **Delay**：从参考边沿起延迟多久开始测量，单位：**ps**、**ns**、**us**、**ms**、**s**，可为负值。不写单位时视为 ps。

1. （*选填*）CH B 参考电压

   模拟通道使用，单位：**mV**、**V**

   示例：90% 表示参考通道电压的 90%。

   示例：1.5V 表示直接设置参考电压。

   电压测量锚定时，这一字段是模拟参考通道判定边沿的电压，省略时为 `50%`。数字参考通道不使用。

1. （*选填*）CH A 通过次数

   忽略条件符合的前 N 次。电压测量锚定时不使用。

1. （*选填*）CH B 通过次数

   忽略条件符合的前 N 次。

   电压测量锚定时，表示跳过几个符合条件的参考边沿：`0`（或省略）为第 1 个边沿，`1` 为第 2 个。

1. （*选填*）Ref Edge

   电压测量锚定时，参考边沿的方向：

   | Ref Edge           | 说明                           |
   | ------------------ | ------------------------------ |
   | `CHANNEL_RISING`   | 上升沿                         |
   | `CHANNEL_FALLING`  | 下降沿                         |
   | `CHANNEL_CHANGING` | 上升或下降沿（省略时的默认值） |

   `ANALOG_CH_RISING`、`ANALOG_CH_FALLING` 与 `CHANNEL_RISING`、`CHANNEL_FALLING` 相同。

1. （*选填*）Span

   电压测量锚定时，测量窗口的长度，从“参考边沿 + Delay”起算，必须大于 0。单位：**ps**、**ns**、**us**、**ms**、**s**。不写单位时视为 ps，例如 `1000` 是 1 ns。

第 12、13 字段可以整个省略，只有 11 个字段的配置文件照常可用。电压测量的第 13 字段必须留空或填写合法的时间，填写其他文字（例如旧文件写在第 11 字段后面的备注）会导致导入失败；其他行第 12、13 字段的文字会被忽略，导入后提示。最后一个字段后面接注释时，`//` 前面请留一个空格。

Note

电压测量锚定需要混合信号示波器软件 2.2.3 或更高版本。旧版本（例如 2.2.0）打开 13 个字段的配置文件不会报错，而是忽略第 12、13 字段、改为测量整个范围，数值看起来正常，但不是锚定窗口的结果。使用了锚定测量的波形文件（.MSW），旧版本打开时读不到 Timing 设置（显示 `No Valid Timing or H/W Strap Setting!`），波形本身照常打开。

示例：

```
[TimingCheck]
Spec_00, Desc_00, MyData0, MyData1, CHA_RISE_TO_CHB_RISE, 1ns, 10ms
Spec_01, Desc_01, MyData1, MyData2, CHA_FALL_TO_CHB_RISE, X, 100ms
Spec_02, Desc_02, MyData2, MyData3, CHA_FALL_TO_CHB_FALL, 100us, X
;
```

模拟通道示例（仅限混合信号示波器系列）

```
[TimingCheck]
Spec_00, Desc_00, VDD (1.5V), VCC (1.8V), CHA_RISE_TO_CHB_RISE, 10ms, 20ms, 90%, 90%, 0, 0
Spec_01, Desc_01, VDD (1.5V), VCC (1.8V), CHA_RISE_TO_CHB_RISE, 1ms, 5ms, 80%, 80%, 0, 0
Spec_02, Desc_02, CH0 (3.3V), CH0 (3.3V), CHA_SLEW_RATE, 20mV/ms, 50mV/us // Rising
Spec_03, Desc_03, CH0 (3.3V), CH0 (3.3V), CHA_SLEW_RATE, 50mV/ms, 20mV/us // Falling
Spec_04, Desc_04, CH0 (3.3V),, CHA_V_HIGH, 500mV, 600mV // Voltage High 
Spec_05, Desc_05, CH0 (3.3V),, CHA_RISE_TIME, 50ms, 100ms // Rise Time
;
```

#### 电压测量锚定到参考通道边沿

电压测量（`CHA_V_MAX`、`CHA_V_MIN`、`CHA_V_PP`、`CHA_V_HIGH`、`CHA_V_LOW`、`CHA_V_AMPLITUDE`、`CHA_V_MEAN`）可以只测量参考通道某个边沿之后的一段时间。目标 CH A 是要测量电压的模拟通道，目标 CH B 是参考通道（模拟或数字均可）。

测量窗口为：参考边沿 + Delay 起，长度 Span。

**何时启用**

电压测量只要填了 Span（第 13 字段）、Ref Edge（第 12 字段），或第 8 字段填的是时间，就以锚定窗口测量。三者都没有时，按原来的方式测量整个范围。

- 启用时 Span 必填，未填或不大于 0 时导入失败，并指出是哪一行。
- 第 8 字段（Delay）省略或为 `0` 时，Delay 为 0；填电压或百分比时导入失败。
- 填了目标 CH B 时：
  - Ref Edge 省略时为 `CHANNEL_CHANGING`，CH B 参考电压省略时为 `50%`。导入完成后会提示使用了默认值的行。参考通道是数字通道时，提示中也会列出 CH B 参考电压，但不会用到。
  - Ref Edge 填 `CHANNEL_LOW`、`CHANNEL_HIGH`、`CHANNEL_ANY` 时导入失败，因为它们不是边沿。
- 未填目标 CH B 时：窗口从测量范围的起点 + Delay 开始；填了 Ref Edge 会被忽略，导入后提示。
- 非电压测量填了 Ref Edge 或 Span 时会忽略，导入后提示；非电压测量的第 8 字段填时间时导入失败。

Warning

Ref Edge 为 `CHANNEL_CHANGING` 时，CH B 通过次数同时计算上升沿与下降沿。例如 CH B 通过次数为 `2` 是第 3 个边沿，不是第 3 个上升沿。规格只关注单一方向时，请填 `CHANNEL_RISING` 或 `CHANNEL_FALLING`。分析完成后，报告的 Label B Ref Edge 栏会显示实际使用的方向，Rule B 栏的括号内会显示换算出的电压，可以用来确认默认值是否符合预期。

**参考边沿的判定**

- 模拟参考通道：以 CH B 参考电压为中心，上下各取幅值的 5% 作为迟滞带，信号完整穿越迟滞带才算一个边沿。幅值是测量范围内参考通道的最高电压减最低电压。
  - CH B 参考电压须与参考通道的最高、最低电压各相差至少幅值的 5%。例如 0 V 到 3.3 V 的参考通道，CH B 参考电压要在约 0.17 V 到 3.13 V 之间。
  - 参考通道在测量范围内没有电平变化时，视为没有边沿。
- 数字参考通道：使用采集时的门限电平，每次 0／1 变化就是一个边沿，不使用 CH B 参考电压。

**测量范围与窗口**

- [`RangeStart`](#rangestart) 与 [`RangeEnd`](#rangeend) 限定参考边沿的搜索范围。
- 测量窗口必须完整落在测量范围内，也必须在目标 CH A 的模拟波形内，且窗口内至少有 1 个采样点（`CHA_V_MEAN` 至少 2 个）。

**结果无效时的显示**

结果无效时，报告的 Value 栏显示原因，Pass/Fail 栏显示 `---`，在报告总览中算作 Fail。

| 显示                           | 原因                                                                                                                                                          |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--- (Ref label not found)`    | 目标 CH B 不是这次采集中的通道                                                                                                                                |
| `--- (Ref edge not found)`     | 范围内符合条件的参考边沿不足（CH B 通过次数 + 1）个；或参考通道在范围内没有电平变化；或（模拟参考通道）CH B 参考电压与参考通道最高或最低电压相差不到幅值的 5% |
| `--- (Window out of range)`    | 参考边沿 + Delay + Span 超出测量范围（包括 Delay 为负值时超出起点），或不在目标 CH A 的模拟波形内，或窗口内采样点不足                                         |
| `--- (Ref edge not supported)` | 参考通道在本次采集中没有模拟波形，或 CH B 参考电压填写的是电压值、但缺少换算所需的探头数据（很少见）                                                          |

示例（仅限混合信号示波器系列）：

```
[TimingCheck]
VCC_MAX,VCC max 10us after EN rises,VCC,EN,CHA_V_MAX,X,3.6V,10us,1.65V,,0,CHANNEL_RISING,1ms
VCC_MIN,VCC min after the 2nd EN change,VCC,EN,CHA_V_MIN,3V,X,0,50%,,1,,500us
VCC_PP,Vpp from range start + 100us,VCC,,CHA_V_PP,X,100mV,100us,,,,,2ms
;
```

- 第 1 行：EN 第 1 个上升沿之后 10 us 起、1 ms 内，VCC 的最高电压不超过 3.6 V。
- 第 2 行：Ref Edge 省略（`CHANNEL_CHANGING`），CH B 通过次数 `1`，表示 EN 的第 2 个边沿（上升或下降）。
- 第 3 行：没有参考通道，从测量范围起点 + 100 us 起测量 2 ms。

### HWStrap

单行输入，定义硬件 Strap 条件。各字段定义如下：

1. 目标通道：`CH0`（数字通道 0），仅供显示。

1. 目标通道标签：参照 [`Channel`](#channel) 中定义的标签

1. 参考通道标签：参照 [`Channel`](#channel) 中定义的标签

1. 参考通道类型：

   | 参考通道类型       |
   | ------------------ |
   | `CHANNEL_RISING`   |
   | `CHANNEL_FALLING`  |
   | `CHANNEL_CHANGING` |

1. 规格值：输入 0 或 1 作为预期值，结果不符预期时判定为失败。

1. CH A 参考电压：模拟通道使用

   单位可为电压（**mV**、**V**）或百分比（**%**）。

   示例：90% 表示参考通道电压的 90%。

   示例：1.5V 表示直接设置参考电压。

1. CH B 参考电压：模拟通道使用

   单位可为电压（**mV**、**V**）或百分比（**%**）。

   示例：90% 表示参考通道电压的 90%。

   示例：1.5V 表示直接设置参考电压。

1. CH A 通过次数：

   忽略条件符合的前 N 次。

1. CH B 通过次数：输入 0 或 1 作为预期值。

   忽略条件符合的前 N 次。

示例：

```
[HwStrap] 
CH0, MyData0, MyData1, CHANNEL_RISING, 1
CH1, MyData1, MyData2, CHANNEL_RISING, 1
CH2, MyData2, MyData3, CHANNEL_FALLING, 0
;
```

模拟通道示例（仅限混合信号示波器系列）

```
[HwStrap] //Analog Channel (MSO series ONLY)
CH(A)1, VCC (1.8V), VDD (1.5V), CHANNEL_RISING, 1, 90%, 90%, 0, 0
;
```
