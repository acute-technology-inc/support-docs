# M-Bus (Meter-Bus)

M-Bus（Meter-Bus）用于远程读取热量表，也可用于其他能源测量表。

**Baud Rate**／极性或校验设错会解码失败；建议先用 **Auto Detect**。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

M-Bus Decode Settings

- **Channel:**
  - **Master:** Master 信号通道与极性（Auto／Idle High／Idle Low）**Idle High**。
  - **Slave:** 总线上另有 Slave 时可勾选并设置通道与极性。勾选时**栏位启用（Enable）**。Default 为**未勾选**（通道与极性**栏位停用（Disable）**）；启用时极性 Default 为 **Idle Low**。
- **Baud Rate:**
  - **Auto Detect:** 自动检测波特率；勾选时**栏位启用（Enable）** Baud Rate 列表**栏位停用（Disable）**。Default 为**勾选**。
  - **Baud Rate:** 手动波特率。Default 为 **9600**。
- **Detail:**
  - **Parity:** None／Odd／Even。Default 为 **None**。
  - **MSB First:** 以 MSB first 显示。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
  - **Adv. Report:** 进阶报告。勾选时**栏位启用（Enable）**。Default 为**未勾选**。

## Result

M-Bus 解码结果
