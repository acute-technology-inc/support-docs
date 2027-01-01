# HD Audio (High Definition Audio)

HD Audio（Intel High Definition Audio）是 Intel 于 2004 年提出的音效技术，使音效处理做法比 AC97 更先进。

**Direction**（SDI／SDO）选错会影响分析规则与字段颜色标记。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

HD Audio Decode Settings

- **通道设置:**
  - **SYNC:** 指定 SYNC 通道。
  - **BCLK:** 指定 BCLK 通道。
  - **I/O 0:** 指定 I/O 数据通道。
- **Direction:** 决定 I/O 数据解码为 **SDI** 或 **SDO**；会影响分析规则，并使下方字段颜色标记选项随之改变。Default 为 **SDI**。

## Result

HD Audio 解码结果
