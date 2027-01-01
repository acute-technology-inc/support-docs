# NAND Flash SCA (NAND Flash Separate Command Address)

NAND Flash SCA（Separate Command Address）用于 **Command／Address 分线**（CA 总线）的 NAND Flash 接口解码，与传统 CLE／ALE 共用数据总线的 [NAND Flash](https://acute-technology-inc.github.io/support-docs/zh/protocols/nand-flash/index.md) 不同。设置插件与 NAND Flash 同族，但通道标签、Analysis Mode 与 SCA Header 为 SCA 专用。

错误的 **Analysis Mode**、CA／CLK 接线或 **Channel Phase Delay** 会造成命令／地址或数据解错。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

NAND Flash SCA Decode Settings

- **Device Width:** 只有 **x8**，**x16** 停用。ONFI 5.2 定义的 SCA 数据总线只有 DQ[7:0]。
- **I/O 信号自动递增／自定义（I/O Quick Setup／I/O User Defined）:** 自动递增时只需设置 I/O0（LSB），其余 I/O 自动扩增；自定义时另开对话框逐通道设置。Default 为 **I/O Quick Setup**。
- **通道设置:** 指派 SCA 信号至逻辑分析仪通道（通道编号不列 Default）。
  - **I/O0（LSB）／I/O 范围:** 数据线 DQ0～DQ7。
  - **CA_CE:** Chip Enable 组。主画面以 **…** 打开 **CA_CE Groups**（见下），可设置多组 CE 通道。
  - **CA[1]／CA\[0\]:** Command／Address 总线位元。
  - **CLK:** CA 时钟。
  - **DQS／DQS2:** 数据选通。SCA 只有 x8，只用 DQS；DQS2 选项与它的通道停用（灰色）。
  - **RE／R/B:** Read Enable 与 Ready／Busy。
- **Analysis Mode:** **CA Only**（仅解 SCA／CA 包）、**DQ Only**（仅解数据路径）、**CA + DQ**（CA 包与数据一并分析）。Default 为 **CA + DQ**：新 label 默认同时解析 CA 与 DQ 总线。
- **SCA Header:** 打开 SCA Decode Reference（见下），定义 Header 0x0–0xF 的 Kind 与解码方法。按钮始终显示；Analysis Mode 为 **DQ Only** 时不起作用。
- **Channel Phase Delay:** 调整 CA 采样相位（对应画面 CA[1]／CA[0] 滑杆）。Default：**CA[1] + 0**、**CA[0] + 0**（有采样频率时以 ns 显示）。
- **Data Out Cycles（tREA／tDQSQ）:** 读出数据延迟。Default 为 **tREA + 15.0 ns**、**tDQSQ + 0.0 ns**（有采样频率时以 ns 显示）。读在跳变处导致数值不正确时，请调到信号稳定点。
- **Options:**
  - **Hide Items:** 依条件隐藏／显示报告项目；勾选后可按 **…** 设置。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
  - **Show Erase Count:** 显示 Erase command／address 统计。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
  - **Auto-fill Address Commands:** 自动填写报告 Address。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
  - **SCA Advanced Report:** 输出较详细的 SCA 报告。始终显示；在不适用的 Analysis Mode 下不起作用（例如 **DQ Only**：勾选与否报告相同）。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
- **装置信息:**
  - **制造商（Vendors）:** 选择正确或命令格式兼容的厂商；选 Custom 可自建指令表（说明见 [NAND Flash](https://acute-technology-inc.github.io/support-docs/zh/protocols/nand-flash/index.md)）。Default 为 **Hynix**。切换制造商时会选中该制造商的第一个型号；Device Width 保持 **x8**，Analysis Mode 不变。
  - **型号（Model）:** 支持的规格／型号列表。Default 为列表中的第一个型号。点选型号时，型号有列出 tREA、tDQSQ 就会一并换成型号的值；请在选好型号之后再调整 **Data Out Cycles**。
- **报告每行 Byte 数:** 8／16／24／32。Default 为 **16**。

### CA_CE Groups

按 CA_CE 旁的 **…** 打开。可为多组 CE（CE0–CE7）指定通道与是否使用（Used）。**Group 1（主 CA_CE）永远启用**；其余组勾选 Used 时**栏位启用（Enable）**。Default：仅 Group 1 启用，其余组通道为 0。

### SCA Header（SCA Decode Reference）

按 **SCA Header** 打开。以 Header **0x0–0xF** 对应 **Kind（CA Packet Type）** 与解码方法（Output／Input／VSP／Reserved）。设置写入工作目录的 `sca_decode_reference.txt`；**Restore Default** 还原内建对照表（例如 0x0 = CA Data Output／Output、0x2 = Command／Input、0x8 = CA Data Input／Input 等）。

共用的 Custom 指令表（`AqNFCustom.txt`）见 [NAND Flash](https://acute-technology-inc.github.io/support-docs/zh/protocols/nand-flash/index.md)。

## 报告

报告最后是 **Error** 栏，接着是 **Information** 栏。

| 栏位        | 内容                                                                                                                                                                                         |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Error       | 空白 = 没有错误。R/B# busy 超过所选型号的上限时显示 `<tParam> over spec (max <上限>)`（例如 `tR over spec (max 24.90 us)`）；CA 包尚未接收完整 CA_CE# 就拉高时显示 `Incomplete Packet`。红底 |
| Information | 只放测量到的 busy 时间，例如 `tR: 40.00 us`；超出计数范围时以 `>` 开头                                                                                                                       |

报告最前面的提示行（Information 栏）：`Device: <vendor> <part number>` 是用来判定 busy 时间的型号；`(model index N out of range - using first part; …)` 表示文件中保存的型号位置超出列表、改用第一个型号（请在 Settings 重新选择型号）；RE# 极性设为 Auto 且判定结果与标准总线不同时，会出现 `Pin Auto-Detection Result` 与 `RE# polarity Auto: detected …`。Command 栏的 `UNKNOWN (xx)` 不是错误。

## 限制

- 不支持 live mode。
