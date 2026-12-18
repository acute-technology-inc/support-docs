# PDM (Pulse-Density Modulation)

PDM（Pulse Density Modulation）是一种数字信号调制技术，主要应用在声音的数字化和传输。

单双声道、采样率或 Decimation 设错会使还原音频失真。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

PDM Decode Settings

- **参数设置:** 设置 Clk、Data 通道。
- **详细设置:**
  - **Mono & Stereo:** 单声道／双声道；可调整不同截取数据模式。Default 为 **Mono**（Latch 常为 Rising；Stereo Latch 常为**栏位停用（Disable）**）。
  - **PDM Sample Rate:** PDM CLK 速度。可勾选自动侦测采样率。Default：自动侦测为**勾选**；手动值常为 **4800**。
  - **Decimation Parameter:** 计算倍率（x16–x2048）。与 Audio Frequency 互斥。Default 为选取 Decimation，索引常为 **x64**。
  - **Audio Frequency:** 声音文件采样率（kHz）。选取时**栏位启用（Enable）**数值；Default 为**未选取**（数值常为 **192** kHz）。
- **声音设置:**
  - **播放:** 勾选时**栏位启用（Enable）**播放；长度可选 3 Sec／5 Sec／All。Default：播放为**勾选**，长度为 **3 Sec**。
  - **显示波形:** 勾选时**栏位启用（Enable）**；绘制采用 Full Scale 或 Original。Default：显示波形为**未勾选**；绘制为 **Original**。
  - **Save as WAV:** 保存为 WAV。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
