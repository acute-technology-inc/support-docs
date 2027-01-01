# TDM (Time-Division Multiplexing)

TDM 音频（Time Division Multiplexing Audio，时分复用音频）通过单一数据线（或一对数据线）传输多个音频通道，将传输内容划分为多个时间槽。常用于专业音频、消费电子与汽车等数字音频系统。

**Slot bits**／**Audio bits**／声道数或 Mode 设错会解码失败。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

TDM Decode Settings

- **Channel:**
  - **Clock (SCK):** 时钟通道。
  - **Data (SD):** 数据通道。
  - **Word Select (WS):** Word Select 通道。
- **Audio Settings:**
  - **Slot bits:** 声道数据宽度。Default 为 **16**。
  - **Audio bits:** 声道数据中的有效位数。Default 为 **16**。
  - **Channel Count:** 音频声道数。Default 为 **2**。
  - **Latch Edge:** 在 Falling 或 Rising 边沿采集数据。Default 为 **Falling**。
  - **Enable Pulse:** 启用脉冲极性（Low／High）。Default 为 **High**。
  - **Data Offset:** 数据起始位偏移。Default 为 **0**。
  - **LSB First:** 数据为低位在前时勾选。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
  - **Save as CSV file:** 将解码结果存成 CSV。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
  - **Mode Select:** 数据摆放格式（Slot Width Mode、Bit Width Mode、I2S Mode 等）。Default 为 **Slot Width Mode**。
- **Sound Reduction:** 解析后存档、回放或绘制声音波形（最多 8 声道）。勾选子项时**栏位启用（Enable）**。各项 Default 为**未勾选**。
  - **Display the audio waveform:** 画出声音波形。
  - **Enable full scale:** 启用全幅显示。
  - **Save as WAV file:** 保存为 .WAV。
  - **Align common sampling rate:** 对齐采样率。
  - **Playback:** 播放全部／5 Sec／3 Sec。Default 为 **All**（群组未勾选时\*\*栏位启用（Enable）\*\*停用）。

## Result

TDM 解码结果
