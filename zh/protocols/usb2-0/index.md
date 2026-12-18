# USB 2.0 (Universal Serial Bus 2.0)

USB 2.0 以 D+、D- 一对信号线连接主机与设备。全速（FS）设备为 12 Mb/s、低速（LS）设备为 1.5 Mb/s，两者都是单端 NRZI 信号并加上 bit stuffing；高速（HS）设备为 480 Mb/s，是约 400 mV 的差分信号。本解码以两个逻辑分析仪通道读取 D+ 与 D-，解析 FS 与 LS 传输；**Mode** 选 HS 时，另以第三个通道经 LVDS POD 读取这对信号，解析 HS 传输（见 [HS](#hs)）。数据包会组成事务（transaction）与控制传输（control transfer），标准、hub 与 class 请求都以名称显示；连接、总线复位、挂起、唤醒、LS keep-alive 等线路事件则附上实测时间。

## Decode Settings

Decode Settings

| 设置                                 | 说明                                                                                                                                                                                                                            | 默认值          |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| **D+ / D-**                          | D+、D- 接到的两个通道。                                                                                                                                                                                                         | CH 0 / CH 1     |
| **VBUS**                             | 勾选后多一个 VBUS 通道：报表列出 VBUS 上升与下降，并识别 OTG 的 Session Request Protocol（SRP）。                                                                                                                               | 不勾选          |
| **ID**                               | 勾选后多一个 ID 通道：依电平区分 OTG A-device（Micro-A 插头，ID 为低）与 B-device。                                                                                                                                             | 不勾选          |
| **D+/D- (LVDS)**                     | **Mode** 选 HS 时才显示：接在 D+/D- 这对信号上的 LVDS POD 通道（P 接 D+、N 接 D-）。                                                                                                                                            | CH 2            |
| **Speed**                            | **Auto** 依上拉电阻所在的线（FS 在 D+、LS 在 D-）与最先的数据包判断速度。**FS**、**LS** 为固定速度；数据包实际是另一种速度时，Information 栏会注明。                                                                            | Auto            |
| **Data**                             | Detail Report 每行显示的字节数：8 或 16。                                                                                                                                                                                       | 8 bytes per row |
| **Detail Report**                    | 不勾选：每个事务或控制传输一行。勾选：每行之下再缩进列出它的数据包。控制传输的数据包之间夹有其他设备的事务时，数据包仍按时间顺序列出：先是那个事务的行与数据包，接着一行 `<请求名称> (continued)`，下面是控制传输其余的数据包。 | 不勾选          |
| **Auto-correct swapped D+/D-**       | 数据包的 J 状态与上拉电阻所在的线不符时，视为 D+/D- 接反并反过来解码，Information 栏会注明。不勾选：按接线解码。                                                                                                                | 勾选            |
| **Hide SOF rows in the report**      | 不显示只有 SOF 数据包或 LS keep-alive 的行。                                                                                                                                                                                    | 不勾选          |
| **Hide NAKed polls (IN/PING + NAK)** | 不显示被 NAK 回应的 IN、PING token。                                                                                                                                                                                            | 不勾选          |
| **Startup hub address**              | 已知为 hub 的设备地址，用于枚举之后才开始采集的波形；该地址的 interrupt IN 数据会解读为 hub 的状态变化位图。                                                                                                                    | None            |
| **Mode**                             | **FS/LS**：只用 D+、D-。**HS (LVDS POD)**：多一个 **D+/D- (LVDS)** 通道，chirp 握手与 HS 数据包从这个通道读取；线路事件仍由 D+、D- 判断（见 [HS](#hs)）。                                                                       | FS/LS           |
| **Only device**                      | 勾选并输入地址（0–127），报表只列出该设备。地址 0 也会列出（每个设备在 SetAddress 之前都在地址 0 枚举）。不属于任何设备的行（线路事件、SOF）照常显示。                                                                          | 不勾选，0       |
| **Only endpoint**                    | 勾选并输入端点（0–15），报表只列出该端点。0 为控制端点。                                                                                                                                                                        | 不勾选，0       |
| **One row per bulk transfer**        | 同一端点上连续的满长度 bulk 事务，到结束传输的较短（或长度 0）数据包为止，合为一行。Payload 栏显示总长度，Information 栏显示事务数。勾选 Detail Report 时不合并。                                                               | 不勾选          |

## Result

报表每个项目一行：一个事务、一个控制传输、一个线路事件，或一段只有 SOF 数据包与轮询的空闲行。

| 栏位            | 内容                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Link State**  | 该行之前的总线状态：Detached、Attached、Reset、L0（运行中）、L1（LPM 休眠）、L2（挂起）。                                                                                                                                                                                                                                                                                                                                                   |
| **Item**        | 该行是什么：控制传输为请求名称（例如 `GetDescriptor (Device)`）；`IN` / `OUT` 在读到设备的 Configuration 描述符后会加上端点的传输类型（`Bulk IN`、`Interrupt IN`）；线路事件为事件名称；空闲行为各项的次数，例如 `SOF (x8) NAK (x3) No answer (x8)`。                                                                                                                                                                                       |
| **Dev**         | 设备地址。                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **EP**          | 端点编号。                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Status**      | ACK、NAK、STALL、NYET、No handshake、Error。**Periodic**：本来就不会有 handshake（isochronous，以及送往 isochronous 或 interrupt 端点的 split 事务）。**Incomplete**：控制传输没有走到 status stage，Information 栏写“No status stage”（被别的传输打断）或“Cut by capture end”。**Running**：控制传输提前结束（Live 采集中，或数据包太多放不下），Information 栏写“Continues below”。数据包行（Detail Report）为 CRC 检查结果 OK 或 Error。 |
| **Payload**     | 数据长度与开头的字节。列名依 label 的显示类型加后缀：Payload(h)、(d)、(o) 或 (b)。                                                                                                                                                                                                                                                                                                                                                          |
| **Error**       | 总线与协议错误以红底显示：PID 检查、CRC、bit stuffing、EOP、无响应。设备回复与规范不符时为警告，黄底。                                                                                                                                                                                                                                                                                                                                      |
| **Information** | 解出的描述符与请求；Mass Storage 的 CBW / CSW 与 SCSI 命令、HID 启动协议键盘与鼠标报告、CDC 的 line coding；线路事件的实测时间。                                                                                                                                                                                                                                                                                                            |

**No response** 是错误：设备没有响应 token。以下两种情况的显示方式不同：

| 情况                                                                                                                 | 显示方式                                                                                                                                                                                                                                                         |
| -------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 设备没有对 SETUP 回 ACK（主机会重发）                                                                                | 单独一行：Status 为 Error，Error 栏 `No response`，Information 栏 `SETUP w/o ACK - the host resends it`。主机重发的那个 SETUP 才是控制传输。                                                                                                                     |
| 探头接在 hub 的下行端口（波形中有发给一个未响应过的 hub 的 SPLIT 或 hub 端口请求），而且该设备到目前为止还没有响应过 | 不算错误：hub 会把主机发给其他端口的 token 转发到这一段，但看不到那些端口的响应。Status 为 No handshake，Information 栏 `No response - dev n not heard from yet`。它未响应的 IN / PING 轮询并入空闲行，记为 `No answer (xN)`，Information 栏逐一列出设备与端点。 |

连接、总线复位与 Mass Storage 设备的枚举。Configuration 描述符列出接口与端点。

勾选 **One row per bulk transfer**、**Hide SOF rows** 与 **Hide NAKed polls** 时，读取两个块的 READ(10)：16 个数据包在 CBW 与 CSW 之间合为一行 1024 bytes。

勾选 **Detail Report** 的 GetDescriptor (Device) 控制传输：先是传输那一行，接着是 setup、数据与状态三个阶段的数据包。采集文件只有这个传输，所以波形区能看到每个数据包的数据字节与 CRC。

勾选 **Detail Report** 的单个 OUT 事务。波形区列出三个数据包的每个字段：SYNC、PID、地址、端点、CRC5、数据字节、CRC16 与 EOP。

### HS

| 项目                 | 内容                                                                                                                                                                  |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **仪器**             | LA4000 或 BusFinder，搭配 LVDS POD。                                                                                                                                  |
| **通道**             | D+、D- 两路单端，加上接在这对信号上的 LVDS POD：P 接 D+、N 接 D-。线路事件由 D+、D- 判断；chirp 握手与 HS 数据包从 LVDS 通道读取。                                    |
| **采样率**           | 2 GS/s。每个 HS 位少于 3 个采样点（1.44 GS/s）时，报表第一行为 `HS mode`，Information 栏 `<n> samples per HS UI - need >= 3`；仍会解码。                              |
| **总线复位**         | 有 chirp 握手的复位结束后为 HS：Information 栏列出 SE0 长度并注明 `to the end of the host chirp K-J - HS`。只看到设备的 chirp K 的复位结束后为 FS：`- chirp K seen`。 |
| **Link**             | 第一个 HS 行：`Link`，Information 栏 `HS link (packets on the LVDS channel)`。                                                                                        |
| **Live mode**        | HS 数据包不在 live mode 解码：报表第一行为 `HS mode`，Information 栏 `HS packets are not decoded live`，只解码 D+、D-。                                               |
| **Mode 为 FS/LS 时** | D+、D- 把 HS 连接读成 SE0。总线复位之后 200 ms，出现一行 `Detach`，注明 `dev left (7.1.7.3) or link went HS`。                                                        |

设备以 FS 连接，总线复位与 chirp 握手，接着以 HS 进行 GetDescriptor (Device)、SetAddress (5)、GetDescriptor (Device)、一个回 NYET 的 bulk OUT 与其后的 PING；**Mode** 为 HS。波形区显示总线复位：LVDS 通道上设备的 chirp K（2 ms）与主机的 K-J。
