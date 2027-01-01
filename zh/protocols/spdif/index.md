# S/PDIF (Sony/Philips Digital Interconnect Format)

S/PDIF（Sony/Philips Digital Interconnect Format）为数字音频传输接口，可经电线或光纤传输；规格源自 AES/EBU，并简化以适用较低成本硬件。

Bit Rate／Frame 数／奇偶／数据格式设错会影响解码或播放。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

S/PDIF Decode Settings

- **通道设置:** 设置 S/PDIF 信号通道。
- **自动检测 Bit Rate:** 自动检测信号源比特率（约 384 kb/s–12.288 Mb/s）。勾选时**栏位启用（Enable）**；未勾选时改选内置项目。Default 为**勾选**。
- **Frame 数量:** 每个 Block 的 Frame 数，用于判定 Sub frame 顺序并解出 User bit／Channel status bit。Default 为 **192**。
- **位方向 (Aux. Data):** LSB first 或 MSB first。Default 为 **LSB first**。
- **位方向 (Audio Data):** LSB first 或 MSB first。Default 为 **LSB first**。
- **数据格式:** 16／20／24 bits。Default 为 **16**。
- **奇偶校验:** Even／Odd／Non parity。Default 为 **Even parity**。
- **录音播放:** 分析后播放收集的 Sub frame。勾选时**栏位启用（Enable）**。Default 为**勾选**。
- **画出声音波形:** 于波形区绘制声音波形。勾选时**栏位启用（Enable）**。Default 为**未勾选**。

## Result

S/PDIF 解码结果

含波形绘制：

S/PDIF 含声音波形
