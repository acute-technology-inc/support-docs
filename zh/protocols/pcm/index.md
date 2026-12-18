# PCM

这种以一连串数字描述声音的格式，往往叫做原始音档，术语为 PCM（Pulse-code modulation，脉冲编码调制）。像 Windows 上的 WAV、苹果平台上的 AIFF，都属于这种格式，通常还会在最前方加文件头。

**Data bits**／模式／Latch Edge／Enable Pulse 与装置不符会解码失败。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

PCM Decode Settings

- **通道设置:** 设置 PCM 所需通道（SCK／CS／SD）。
- **声音参数:**
  - **Data bits:** 设置 PCM Data bit 数量（8／16／24／32）。Default 为 **16**。
  - **模式:** PCM A Mode／PCM B Mode／PCM Multi Mode。Default 为 **PCM A Mode**。
  - **声道数量:** PCM 声道数量（1–8 或 Unlimit）。Default 为 **2**。
  - **Latch Edge:** 参考 CLK Edge 采集；Falling／Rising。Default 为 **Falling**。
  - **Enable Pulse:** CS 运作设置；High／Low。Default 为 **High**。
  - **Enable full scale:** Full Scale 功能。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
  - **LSB First:** Data 以 LSB first 排列。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
- **声音还原:** 显示、播放或保存声音波形。勾选时**栏位启用（Enable）**。Default：显示／播放／保存皆为**未勾选**；播放长度常为 **All**。

## Result

Packet

Packet

Audio

Audio
