# eUSB2 (Embedded USB2)

eUSB2（Embedded USB2 Physical Layer Supplement，Rev 1.2）以 eD+、eD- 兩條單端訊號線在晶片之間傳送 USB 2.0 流量，電壓為 1.0 V 或 1.2 V。全速（FS）連線為 12 Mb/s，資料在 eD- 上；低速（LS）連線為 1.5 Mb/s，資料在 eD+ 上。匯流排閒置時為 eSE0（兩線皆低），eSE1（兩線皆高）則是 eUSB2 訊令的開頭：Port Reset、控制訊息與暫存器存取。本解碼以兩個邏輯分析儀通道讀取 eD+ 與 eD-，解析 FS 與 LS 連線；**Mode** 選 HS 時，另以第三個通道經 LVDS POD 讀取這對訊號，解析 480 Mb/s 的 HS 連線（見 [HS](#hs)）。native mode（eUSB2 埠直連 eUSB2 裝置）與 repeater mode（eUSB2 埠接 eUSB2-to-USB2 repeater）皆可。報表列出 eUSB2 的連線訊令、控制訊息（CM）、暫存器存取（RAP）與 USB 2.0 封包；封包會組成交易（transaction）與控制傳輸（control transfer），標準、hub 與 class 請求都以名稱顯示。另可選擇一併列出 repeater 或 hub 埠在 USB 2.0 那一側的線路事件。

| 接線                      | 說明                                                                                                                                            |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **eD+ / eD-**             | eUSB2 的兩條線，單端量測，接到 Settings 裡 **eDP** / **eDM** 指定的通道（預設 CH 0 / CH 1）。                                                   |
| **觸發準位（Threshold）** | eUSB2 供電電壓的一半：1.0 V 系統設 0.5 V，1.2 V 系統設 0.6 V。接收端準位為 VIL ≤ 0.35 × VCC、VIH ≥ 0.65 × VCC（eUSB2 Table 7-12、Table 7-13）。 |
| **LVDS 對**               | **Mode** 選 HS 時才需要：接在 eD+ / eD- 上的 LVDS POD（P 接 eD+、N 接 eD-），接到 **eDP/eDM (LVDS)** 指定的通道（預設 CH 2）。                  |
| **USB2 D+ / USB2 D-**     | 勾選 **USB 2.0 side** 時才需要：repeater 或 hub 埠在 USB 2.0 那一側的 D+、D-。                                                                  |

## Decode Settings

Decode Settings

| 設定                                 | 說明                                                                                                                                                                                                                                                                                         | 預設值                |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------- |
| **eDP/eDM (LVDS)**                   | **Mode** 選 HS 時才顯示：接在 eD+ / eD- 這對訊號上的 LVDS POD 通道。                                                                                                                                                                                                                         | CH 2                  |
| **USB 2.0 side (D+/D- line events)** | 勾選後多兩個通道 **USB2 D+**、**USB2 D-**，接 eUSB2-to-USB2 repeater 或 hub 埠的 USB 2.0 那一側。這一側的線路事件會穿插在 eUSB2 的列之間（見 [USB 2.0 那一側](#usb-20-side)）；這一側的封包不再解一次，因為它們就是 eUSB2 那一側的封包。                                                     | 不勾選（CH 2 / CH 3） |
| **Mode**                             | **FS/LS**：只用 eD+、eD-。**HS (LVDS POD)**：多一個 **eDP/eDM (LVDS)** 通道，HS 封包從這個通道讀取；連線訊令與線路事件仍由 eD+、eD- 判斷（見 [HS](#hs)）。                                                                                                                                   | FS/LS                 |
| **Speed**                            | **Auto** 依第一個 SYNC 判斷速度：SYNC 在哪條線上（FS 在 eD-、LS 在 eD+）與一個 bit 的長度。**FS (12 Mb/s)**、**LS (1.5 Mb/s)** 為固定速度，Information 欄會註明 `speed set in Settings`。                                                                                                    | Auto                  |
| **Bus mode**                         | **Auto**、**Native** 或 **Repeater**。三者的封包解法相同。這個設定決定 Port/Repeater Configuration 列的解讀：先被驅動的那條線，在 native 連線上代表終端電阻開或關，在 repeater 連線上代表 host repeater 或 peripheral repeater。**Native**、**Repeater** 只寫對應的解讀，**Auto** 兩種都寫。 | Auto                  |
| **Data**                             | Detail Report 每列顯示的位元組數：8 或 16。                                                                                                                                                                                                                                                  | 8 bytes per row       |
| **Detail Report**                    | 不勾選：每個交易、控制傳輸、控制訊息或暫存器存取一列。勾選：每列之下再縮排列出它的封包。控制傳輸的封包之間夾了別的裝置的交易時，封包仍依時間順序列出：先是那筆交易的列與封包，接著一列 `<請求名稱> (continued)`，下面是控制傳輸其餘的封包。                                                  | 不勾選                |
| **Auto-detect swapped eD+/eD-**      | SYNC 出現在該速度不使用的線上時（FS 的 SYNC 在 eD+、LS 的 SYNC 在 eD-），視為兩線接反並反過來解碼，Information 欄註明 `eD+/eD- swap corrected`。不勾選：以一列 `Wiring` 說明兩線看起來接反，這些封包不解碼。                                                                                 | 勾選                  |
| **Hide SOF rows in the report**      | 不顯示只有 SOF 封包（FS）或 LS keep-alive 的列。                                                                                                                                                                                                                                             | 不勾選                |
| **Hide NAKed polls (IN/PING + NAK)** | 不顯示被 NAK 回應的 IN、PING token。                                                                                                                                                                                                                                                         | 不勾選                |
| **Startup hub address**              | 已知為 hub 的裝置位址，用於列舉之後才開始擷取的波形；該位址的 interrupt IN 資料會解讀為 hub 的狀態變化點陣圖。                                                                                                                                                                               | None                  |
| **Name RAP registers from the file** | 勾選並從清單選一個暫存器對照檔，報表即以名稱顯示 RAP 存取的暫存器，並拆出各個位元欄位（見 [RAP 暫存器對照檔](#rap-register-map)）。清單列出 TL 工作目錄下 `AqeUSB2` 資料夾裡的 `.def` 檔；選擇記在這台電腦上。不勾選或選 `(none)`：暫存器以位址顯示。                                        | 不勾選，`(none)`      |
| **Only device**                      | 勾選並輸入位址（0–127），報表只列出該裝置。位址 0 也會列出（每個裝置在 SetAddress 之前都在位址 0 列舉）。不屬於任何裝置的列（線路事件、控制訊息、暫存器存取、SOF）照常顯示。                                                                                                                 | 不勾選，0             |
| **Only endpoint**                    | 勾選並輸入端點（0–15），報表只列出該端點。0 為控制端點。                                                                                                                                                                                                                                     | 不勾選，0             |
| **One row per bulk transfer**        | 同一端點上連續的滿長度 bulk 交易，到結束傳輸的較短（或長度 0）封包為止，合為一列。Payload 欄顯示總長度，Information 欄顯示交易數。勾選 Detail Report 時不合併。                                                                                                                              | 不勾選                |

## Result

報表每個項目一列：一個交易、一個控制傳輸、一個 eUSB2 線路事件、一個控制訊息、一次暫存器存取，或一段只有 SOF 封包與輪詢的閒置列。

| 欄位            | 內容                                                                                                                                                                                                                                                                                                |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Link State**  | 該列之後的 eUSB2 連線狀態：Default、Connect、Reset、L0（運作中）、L1（LPM 或 CM.L1 休眠）、L2（暫停）。波形還沒顯示出狀態之前為空白。                                                                                                                                                               |
| **Item**        | 該列是什麼：線路事件名稱、控制訊息（`CM.Reset`）、暫存器存取（`RAP Rd 13h`）；控制傳輸為請求名稱（例如 `GetDescriptor (Device)`）；`IN` / `OUT` 在讀到裝置的 Configuration 描述元後會加上端點的傳輸類型（`Bulk IN`、`Interrupt IN`）；閒置列為各項的次數，例如 `SOF (x8) NAK (x3) No answer (x8)`。 |
| **Dev**         | 裝置位址。                                                                                                                                                                                                                                                                                          |
| **EP**          | 端點編號。                                                                                                                                                                                                                                                                                          |
| **Status**      | ACK、NAK、STALL、NYET、No handshake、Error。控制訊息與暫存器存取：接收端回 ACK 或 No ACK，同位檢查錯誤時為 Error。封包列（Detail Report）為 CRC 檢查結果 OK 或 Error。                                                                                                                              |
| **Payload**     | 資料長度與開頭的位元組；暫存器存取為暫存器的值。                                                                                                                                                                                                                                                    |
| **Error**       | 匯流排與協定錯誤以紅底顯示：PID 檢查、CRC、bit stuffing、EOP、無回應、CM 同位檢查、RAP turnaround 超過 64 個時脈。裝置或 repeater 與規格不符時為警告，黃底，例如 `Reset < 10 ms`、`RAP outside Default`。                                                                                           |
| **Information** | 線路事件的實測時間與 eUSB2 規格章節；解出的描述元與請求；Mass Storage 的 CBW / CSW 與 SCSI 命令、HID 開機協定鍵盤與滑鼠報告、CDC 的 line coding；使用暫存器對照檔時的暫存器欄位。                                                                                                                   |

native eUSB2 連線從 Port Reset 開始，接著列舉一個 FS Mass Storage 裝置，勾選 **Hide SOF rows**：Port Reset、Port Configuration、Connect、Bus Reset、End of Reset，之後是各個請求。

在 Default 狀態存取 host repeater（NXP PTN3222）的暫存器，**Bus mode** 選 Repeater，**Name RAP registers from the file** 選 `PTN3222.def`：讀一次、寫一次、再讀回。暫存器名稱與欄位取自對照檔。

host repeater 與它的 USB 2.0 那一側共四個通道，勾選 **USB 2.0 side**，**Bus mode** 選 Repeater，FS 裝置已經接上：主機送出 CM.Reset，repeater 在 USB 2.0 那一側打出 12 ms 的 bus reset，之後兩側都是第一個 SOF 與第一個請求。報表列出整個擷取檔；波形區只放大顯示 bus reset 之後的那一段（約 12.19 至 12.28 ms，Time/Div 5 µs）：End of Reset（區塊上顯示縮寫 `EoRs`）、SOF 與 GetDescriptor (Device) 的開頭。

勾選 **Detail Report** 的一個控制傳輸 GetDescriptor (Device)：先是傳輸那一列，接著是它的封包：SETUP、DATA0、ACK，資料階段（IN、帶 18 bytes 的 DATA1、ACK），以及狀態階段（OUT、不帶資料的 DATA1、ACK）。token 與資料封包的列在 Status 欄顯示 CRC 檢查結果。波形區的區塊放不下完整名稱時改顯示縮寫：SYNC 為 `S`、SETUP 為 `SU`、DATA0 / DATA1 為 `D0` / `D1`、OUT 為 `O`、ACK 為 `A`、EOP 為 `E`。

勾選 **Detail Report** 的一筆 OUT 交易：OUT token、帶 4 bytes 的 DATA0，以及 ACK。波形區每個欄位各自一塊：SYNC、PID、位址、端點、CRC5、資料位元組、CRC16 與 EOP。

### eUSB2 線路事件與控制訊息

| Item                                                                                      | 說明                                                                                                                                                                             |
| ----------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Link**                                                                                  | 速度與帶資料的線（`FS link (data on eD-)`），適用時加註 `eD+/eD- swap corrected` 或 `speed set in Settings`；以及 EOP 形狀顯示的 bus mode：`Native mode`，或 repeater 的哪一側。 |
| **Wiring**                                                                                | **Auto-detect swapped eD+/eD-** 不勾選時：SYNC 出現在該速度不使用的線上，這些封包不解碼。                                                                                        |
| **Port Reset**                                                                            | XeSE1：兩線同時為高，持續數 ms。連線進入 Default。                                                                                                                               |
| **Port/Repeater Config**                                                                  | 一條線被驅動，另一條線回應。Information：先被驅動的線與它的意義（見 **Bus mode**）。                                                                                             |
| **Connect**                                                                               | 裝置接上：FS 裝置在 eD+，LS 裝置在 eD-。在 repeater 的主機側，接上的訊號會一直維持到主機回應，Information 加註 `no answer: repeater host side`。                                 |
| **Bus Reset** / **End of Reset**                                                          | eD+（FS）或 eD-（LS）上的 USB bus reset，以及結束它的 strobe，附上長度。                                                                                                         |
| **Bus Reset (HS)**、**Chirp K**、**Chirp K-J**                                            | HS 連線的 bus reset（eSE1 之後 eD+ 維持為高）、裝置的 chirp K，以及主機的 chirp K-J 與次數（`host chirp K x 6`）；之後是 End of Reset。                                          |
| **K State**、**SOResume/SOWake**、**End of Resume**                                       | Resume 或 remote wake，以及它的結束。                                                                                                                                            |
| **Disconnect**                                                                            | 裝置移除。                                                                                                                                                                       |
| **LS Keep-Alive**                                                                         | 單獨一個 LS EOP。                                                                                                                                                                |
| **Held at Start**                                                                         | 從擷取一開始就是高的線；它原本是什麼無從得知。                                                                                                                                   |
| **CM.FS/L1**、**CM.L2**、**CM.Reset**、**CM.Test**、**CM.RAP**、**CM.14 (re-driver RAP)** | 控制訊息（eUSB2 Table 3-4）。Information：開頭較長時為 `Long SCM (8X)`；在時脈上升緣讀到 bit 時為 `Bits on rising eD+`。                                                         |

### 暫存器存取（RAP）

一次暫存器存取一列：`RAP Rd`、`RAP Wr`、`RAP Set` 或 `RAP Clr` 加上暫存器位址，Payload 欄為暫存器的值，Status 欄為接收端的回應。暫存器存取應在 Default 狀態、Port 或 Repeater Configuration 之前進行（eUSB2 5.2.2）；波形已顯示出其他狀態時進行的存取為警告 `RAP outside Default`。turnaround 少於 3 個時脈為警告，超過 64 個時脈為錯誤。

### RAP 暫存器對照檔

eUSB2 規定暫存器怎麼存取，沒有規定有哪些暫存器：每顆 repeater 與裝置的暫存器各不相同。暫存器對照檔為它們命名。勾選 **Name RAP registers from the file** 時：

- 第一列 `RAP map` 說明用的是哪個檔、命名了幾個暫存器（`NXP PTN3222 - 22 registers from PTN3222.def`），並依行號列出檔案中無法使用的每一行。檔案讀不到時會說明，並註明 `Registers are shown by address only`。
- 暫存器存取會顯示暫存器名稱，例如 `RAP Rd (13)REVISION_ID`，Information 欄把值拆成暫存器的各個欄位，例如 `b7:4 BASE_STEP=A b3:0 METAL_STEP=2`。Set 與 Clear 會列出它改到的位元。
- 每次解碼都會重新讀檔，修改檔案後，下一次解碼就會生效。

`.def` 檔放在 TL 工作目錄下的 `AqeUSB2` 資料夾。檔案為純文字；`#` 之後為註解；數字為十六進位，寫成 `0x13` 或 `13h`；位元編號為十進位 0–7：

```
[Device]
Name = NXP PTN3222

[Register]
# <address> = <name>[, <access>]     address 0x00 to 0x3F
0x13 = REVISION_ID, RO
0x05 = eUSB2_TX_CONTROL, RW

[Field]
# <register>.<msb>[:<lsb>] = <name>  the register by address or by name
0x13.7:4 = BASE_STEP
0x13.3:0 = METAL_STEP
```

同一個暫存器讀與寫用不同位址的裝置，以 `[Register.Read]`、`[Register.Write]` 取代 `[Register]`。無法使用的行會略過，其他行照常有效。

### No response

**No response** 是錯誤：裝置沒有回應 token。以下兩種情況的顯示方式不同：

| 情況                                                                                                           | 顯示方式                                                                                                                                                                                                                                                     |
| -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 裝置沒有對 SETUP 回 ACK（主機會重送）                                                                          | 自己一列：Status 為 Error，Error 欄 `No response`，Information 欄 `SETUP w/o ACK - the host resends it`。主機重送的那個 SETUP 才是控制傳輸。                                                                                                                 |
| 探棒接在 hub 的下行段（波形裡有送給一個沒回應過的 hub 的 SPLIT 或 hub 埠請求），而且該裝置到目前為止還沒回應過 | 不算錯誤：hub 會把主機給其他埠的 token 轉送到這一段，但看不到那些埠的回應。Status 為 No handshake，Information 欄 `No response - dev n not heard from yet`。它沒有回應的 IN / PING 輪詢併入閒置列，記為 `No answer (xN)`，Information 欄逐一列出裝置與端點。 |

hub 埠回報有裝置連線、而 1 秒內沒有收到 SetPortFeature(PORT_RESET) 時，報表以一列 `No Port Reset` 列出，並附上 hub 回報的埠狀態。

### USB 2.0 那一側

勾選 **USB 2.0 side** 時，USB 2.0 那一側的線路事件各自一列，名稱以 `USB2` 開頭：

| Item               | 條件                                               | Information                                                      |
| ------------------ | -------------------------------------------------- | ---------------------------------------------------------------- |
| **USB2 Attach**    | SE0 之後 D+ 或 D- 被上拉並維持 2.5 µs 以上         | 被上拉的線：`pull-up on D+`（FS）或 `pull-up on D-`（LS）        |
| **USB2 Detach**    | 已接上的埠出現 SE0 並持續 200 ms                   | `SE0 200 ms - no pull-up`                                        |
| **USB2 Bus Reset** | 已接上的埠出現 2.5 µs 至 200 ms 的 SE0，之後回到 J | 長度，例如 `SE0 12.00 ms`；短於 10 ms 時另有警告 `Reset < 10 ms` |
| **USB2 Suspend**   | 已接上的埠上 J 維持 3 ms 沒有變化                  | `J idle 3 ms - dev suspends`                                     |
| **USB2 Resume K**  | K 維持 1 ms 以上                                   | 長度，`Resume / Remote Wake`                                     |
| **USB2 SE1**       | D+、D- 同時為高並維持 1 µs 以上                    | `D+ and D- both high`                                            |

此時 `No Port Reset` 列會再加註 USB 2.0 那一側在這段時間做了什麼：`USB2 side: no bus reset` 或 `USB2 side: a bus reset`。事件發生時若還有尚未結束的 eUSB2 列，USB 2.0 的列會排在那一列之後，時間為那一列的結束時間。

### HS

| 項目          | 內容                                                                                                                                                               |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **儀器**      | LA4000 或 BusFinder，搭配 LVDS POD。                                                                                                                               |
| **通道**      | eD+、eD- 兩路單端，加上接在這對訊號上的 LVDS POD：P 接 eD+、N 接 eD-。連線訊令與線路事件（含 HS 的 bus reset 與 chirp）由 eD+、eD- 判斷；HS 封包從 LVDS 通道讀取。 |
| **取樣率**    | 2 GS/s。每個 HS 位元少於 3 個取樣點（1.44 GS/s）時，報表第一列為 `HS mode`，Information 欄 `<n> samples per HS UI - need >= 3`；仍會解碼。                         |
| **Link**      | 第一個 HS 列：`Link`，Information 欄 `HS link (packets on the LVDS channel)`。                                                                                     |
| **Live mode** | HS 封包不在 live mode 解碼：報表第一列為 `HS mode`，Information 欄 `HS packets are not decoded live`，只解碼 eD+、eD-。                                            |

HS 連線的 Bus Reset 與 chirp 握手，接著以 HS 進行 GetDescriptor (Device)、SetAddress (5)、GetDescriptor (Device)、一個回 NYET 的 bulk OUT 與其後的 PING；**Mode** 為 HS。波形區顯示 eD+、eD- 上的重置：Bus Reset (HS)、Chirp K 與 Chirp K-J。
