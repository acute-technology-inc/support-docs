# NAND Flash

闪存分为 NOR 型与 NAND 型。NAND Flash 相较于 NOR Flash 具有较高的储存密度与较低的每位成本。然而 NAND Flash 的 I/O 接口并没有随机存取外部寻址总线，必须以区块性方式读取；今日随身碟与多数记忆卡上都可看到 NAND Flash。

Device Width、启动模式或 tREA／tDQSQ 与装置不符时读写数据会解错。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

Protocol Trigger 说明：[NAND Flash Trigger](https://acute-technology-inc.github.io/support-docs/zh/trigger/nand-flash/index.md)

## Decode Settings

NAND Flash Decode Settings

- **通道设置:** 指定 CLE、ALE、RE、WE、CE、R/B、DQS 与 I/O 等通道。CE 与 R/B 各有 **…** 按钮，打开 **CE Groups**／**R/B Groups**（4 组）。板上最多有 4 颗 CE# 轮流使用时，每颗 CE# 开一组；一条 R/B# 接 2 到 4 颗 CE# 时，在这几组的 R/B 填同一个通道，busy 会对应到发出它的命令。
- **Device Width:** 设置 8／16 bits 数据通道。Default 为 **x8**。
- **I/O 信号自动递增／自定义:** 选择自动递增（I/O Quick Setup）时，只需设置 I/O0（LSB），其他通道会自动扩增；选自定义（I/O User Defined）时需另开对话框逐通道设置**I/O Quick Setup**。

I/O User Defined

- **Flash 初始模式／Analysis Mode:** **SDR** 或 **Toggle / ONFI DDR**。Default 为 **SDR**。在型号列表点选型号时，会依型号设置此模式（SyncMode 型号 → Toggle / ONFI DDR，其他型号 → SDR），并同时设置 Device Width 与 DQS2（只有 x16 的 DDR 型号才勾选）。SyncMode 器件上电后通常先以 SDR 工作，直到主机切换接口（ONFI 5.2 §6.31.1 Table 6-15，以器件 datasheet 为准）；要解析采集中这段 SDR，点选型号后请把 Analysis Mode 改回 **SDR**。
- **tDS／tDH（Command Latch Cycle）:** 命令、地址与写入数据的采样点偏移，用于补偿 LA 通道之间的偏斜。byte 从“锁存沿 − tDS + tDH”这个采样点读取；标签显示为 `tDS - x.x ns`／`tDH + x.x ns`（每格 5 ns，进位为整数个采样点）。Default 为 **0 ns**（就在锁存沿上）。不做 tDS／tDH 时序检查，Error 栏不会出现 tDS／tDH；偏移大到碰到相邻 byte 时，会读到相邻 byte。读出数据不受影响（仍由 tREA／tDQSQ 决定）。2.5.4 及以前保存的 label（当时这两个滑杆标示 `(not used)`）打开时 tDS／tDH 会重置为 0 ns，解码结果不变；要使用偏移请在 Settings 重新设置。
- **tREA／tDQSQ（Data Out Cycles）:** 读出数据的采样延迟。SDR：RE# 上升沿 + tREA（每格 5 ns）。Toggle / ONFI DDR：每个 DQS 沿 + tDQSQ（每格 0.5 ns）；解码器不会自动寻找数据眼的中央。读出数据有毛刺或晚一个 byte 时，请把 tDQSQ 设为器件 datasheet 的值（例：一份保存为 0 ns 的采集，设到约 4.5–16.5 ns 才解码正确）。DDR 模式下 Read ID、Get Features、Read Status 的每个 byte 都会出现两次。Default 为 **tREA + 15.0 ns**、**tDQSQ + 0.0 ns**。2.5.5 以前的 MFC 对话框重新打开 Settings 时不会还原 tDQSQ 滑杆，按 OK 会保存为 0；这样保存过的 label 请确认 tDQSQ。
- **储存 NAND Flash Data:** 勾选后于 LA 工作目录（默认：我的文档\\Acute\\）以 Bin 储存 Read／Write 数据，文件名依当时读写操作命名。勾选时**栏位启用（Enable）**。
- **不显示 BUSY 状态:** 报告窗口显示／不显示 BUSY START／BUSY END 等。勾选时**栏位启用（Enable）**。
- **显示 Erase 次数:** 显示 NAND Erase command／address 统计。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
- **显示／隐藏数据（Hide Items）:** 依条件隐藏／显示报告内容。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
- **Invert RE# (W/R#)／Invert DQS:** DDR 模式下若误接 RE／DQS#，可勾选后解码。勾选时**栏位启用（Enable）**。
- **不填满报告 Address 字段／Auto-fill Address:** 未勾选填满时会自动计算 Write／Read address 并填满；勾选则不填满。Default：Auto-fill Address 为**未勾选**。
- **忽略 ALE／CE#／RB# 信号:** 勾选可忽略该脚位；忽略 ALE 时需选定 2 或 3 byte Row Address。勾选时**栏位启用（Enable）**。
- **报告每行 Byte 数:** 8／16／24／32。Default 为 **16**。
- **保存文件名示例:** 如 `NF_DI_Row017821h_Col0000h_CE1_1.bin`；内容可与报告窗口对照。
- **装置信息:**
  - **制造商:** 选择正确或命令格式兼容的型号以便命令解析；选 Custom 可自建指令表（见下）。Default 为制造商 **Hynix**。切换制造商时会选中该制造商的第一个型号，只套用它的 Device Width；Analysis Mode 与 DQS2 不变。
  - **型号:** 支持的 NAND Flash 型号。Default 为列表中的第一个型号。点选型号会套用该型号的 Analysis Mode、Device Width 与 DQS2（见 Analysis Mode）。型号有列出 tREA、tDQSQ 时，也会一并换成型号的值，所以要依数据手册设置 tDQSQ 时，请在选好型号之后再调整。打开文件、按 Cancel、或不改设置直接按 OK，都不会改动任何设置。
- **Default（默认）:** 把所有设置（含 CE#／R/B# 引脚选项）还原为新 label 的值；MFC 与 Qt 结果相同（2.5.5 起）。
- **Custom 自行建立指令表说明:** 欲使用此功能，请先在 LA 工作目录下（默认路径：我的文档\\Acute\\）建立 **AqNFCustom.txt**。Manufacturer、PartNo、#CE/RB、X16、SyncMode、Cmd 为关键词，必须输入且不可修改。
- **指令行示例:** `Cmd=Read, Read, tR, 60, , , N, N, N, 00, 30`；`Cmd=Read Status, Read Stat., , , , , Y, N, Y ,70`；`Cmd=Two-Plane Page Program, TPP Prog., tDBSY, 1, tPROG, 5000, N, Y, N, 80, 11, 81, 10`。
- **字段说明:**
  - **完整／缩写名称:** 如 Read Status／Two-Plane Page Program 为完整名称；Read Stat.／TPP Prog. 为缩写（波形区过长时使用）。
  - **Busy Time 检查:** 如 tDBSY 为 1 µs、tPROG 为 5000 µs；超过时会在报告的 Error 栏显示。不检查时请填空白并加逗号；名称可由用户自定义。
  - **三个旗标:** 以 `Cmd=Read Status, Read Stat., Y, N, Y ,70` 为例：第 1 个 Y 表示可作用于 Busy；第 2 个 N 表示不允许被特定指令插入；第 3 个 Y 表示允许插入多阶指令（例如 70h 可插入 Two-Plane Page Program 的 11h 与 81h 之间）。选择 Custom 后，型号会显示文件中的厂商／型号，并按指令显示分析结果。

## Result

NAND Flash 解码结果

### 报告栏位

| 栏位                   | 内容                                                                                                                                                             |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CE                     | 该行所属的 CE 组，从 0 开始编号                                                                                                                                  |
| Command                | 命令名称与 opcode，例如 `READ ID (90)`。每个命令只出现一次：只是接续同一命令数据的后续行，Command 栏留空                                                         |
| Row / Column / Feature | 主机发出的每个地址 cycle；row 与 column 的 cycle 数由器件决定（例如 2 column + 4 row），不截短                                                                   |
| D0–Dn、ASCII           | 数据 byte，每行 *报告每行 Byte 数* 个                                                                                                                            |
| Error                  | 空白 = 没有错误。R/B# busy 超过所选型号的上限时显示 `<tParam> over spec (max <上限>)`，例如 `tR over spec (max 24.90 us)`，红底。busy 时间是解码器唯一判定的时序 |
| Information            | 只放测量到的 busy 时间，例如 `tR: 40.00 us`（不加 `(Error)` 后缀）；超出计数范围时以 `>` 开头                                                                    |

报告最前面的提示行（Information 栏）：

| 提示行                                                                                        | 含义                                                                                                                                                                              |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Device: <vendor> <part number>`                                                              | 用来判定 busy 时间的型号                                                                                                                                                          |
| `(model index N out of range - using first part; busy limits may not match the real device)`  | 文件中保存的型号位置超出型号列表，解码器改用第一个型号，Error 栏可能把实际器件规格内的 busy 判为超规格。请在 Settings 重新选择型号；不改型号直接按 OK，越界的位置与这一行都会保留 |
| `Pin Auto-Detection Result`、`WE# polarity Auto: detected …`／`RE# polarity Auto: detected …` | WE#／RE# 极性设为 Auto，且判定结果与标准总线不同                                                                                                                                  |

命令名称：

- Command 栏的 `UNKNOWN (xx)` 不是错误：型号的命令表不可能列全，命令表中没有的 opcode 或不完整的序列会显示 `UNKNOWN (xx)`，Error 栏留空。
- 型号命令表没有列出、但属于 ONFI 标准的命令，会显示 ONFI 5.2 的名称，例如 `Read Status Enhanced (78)`，不再是 `UNKNOWN`。这类命令没有 busy 上限。
- Multi-plane block erase 每个 plane 一行。
- 2.5.5 起解码器与 Settings 使用同一份型号列表与同一条选型规则，命令名称与 `UNKNOWN` 行数可能与旧版不同。
- 2.5.6 起命令统计每个命令只计一次（接续行不重复计算）。

## 限制

- 不支持 live mode。
- 不支持 ONFI NV-DDR（第一代，CLK + W/R#）；Toggle / ONFI DDR 解析的是以 DQS 采样的接口。
- 打开旧版保存的文件时会自动升级设置；在 Settings 按 OK 后以新格式保存。
