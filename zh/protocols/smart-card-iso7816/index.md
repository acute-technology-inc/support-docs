# Smart Card (ISO7816)

Smart Card 是根据 ISO 7816 规范的通讯协议，一般使用在 IC 卡或 IC 芯片卡；不同 IC 芯片的功能及应用也有不同。主要用途是识别、记录以及编／译码。

**Baud Rate**／初始状态或 Reset Timeout 与卡片不符时会译码失败。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

Smart Card (ISO7816) Decode Settings

- **通道设置:**
  - **CLK:** 时钟通道。勾选时**字段启用（Enable）**。Default 为**勾选**。
  - **DATA:** 数据传输之 Data 脚位（必选）。
  - **RST:** Reset 通道。勾选时**字段启用（Enable）**。Default 为**勾选**。
- **Baud Rate:** 波特率（含 AUTO 自动侦测）。Default 为 **AUTO**。
- **Initial State:** 译码起始状态（Reset／ATR．\*／APDU．\*）。Default 为 **Reset**（等待 ATR）。
- **Reset Timeout (ETU):** Reset 超时（ETU；T=0 WWT 规格常用 9600）。Default 为 **9600**。
- **MSB first:** 位顺序改为 MSB first。勾选时**字段启用（Enable）**。Default 为**未勾选**。
- **Invert:** 反相数据。勾选时**字段启用（Enable）**。Default 为**未勾选**。

## Result

Smart Card (ISO7816) 译码结果
