# 8b10b decoding

8b/10b 编码是一种常用于高速数字通信的编码技术，将每 8 比特（8 bits）数据转换为 10 比特（10 bits）的格式。这种编码最早由 IBM 在 1980 年代发明，主要用于提升数据传输的可靠性与稳定性。

通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。LVDS 信号需转换成单端信号或使用 LVDS 探头。

## Decode Settings

8b/10b Decode Settings

- **通道设置:** 设置待测物上的信号端接在逻辑分析仪的通道编号。
- **数据传输率 (Data Rate):** 可手动设置，或选 Auto 由软件计算。Default 为 **Auto**；Manual 时 Data Rate Default 为 **400 Mbit/s**。
- **Invert Value（数值取反）:** 反转波形。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
- **Little Endian（小端序）:** 依 Little Endian 摆放数据。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
- **Sync Symbol:** 选择作为 sync 依据的 K-code。Default 为全部勾选（K28.0–K28.7、K23.7、K27.7、K29.7、K30.7）。

## Result

8b/10b 解码结果
