# USB 2.0 (Universal Serial Bus 2.0)

USB 2.0 以 D+、D- 一對訊號線連接主機與裝置。全速（FS）裝置為 12 Mb/s、低速（LS）裝置為 1.5 Mb/s，兩者都是單端 NRZI 訊號並加上 bit stuffing；高速（HS）裝置為 480 Mb/s，是約 400 mV 的差動訊號。本解碼以兩個邏輯分析儀通道讀取 D+ 與 D-，解析 FS 與 LS 傳輸；**Mode** 選 HS 時，另以第三個通道經 LVDS POD 讀取這對訊號，解析 HS 傳輸（見 [HS](#hs)）。封包會組成交易（transaction）與控制傳輸（control transfer），標準、hub 與 class 請求都以名稱顯示；接上、匯流排重置、暫停、喚醒、LS keep-alive 等線路事件則附上實測時間。

## Decode Settings

Decode Settings

| 設定                                 | 說明                                                                                                                                                                                                                  | 預設值          |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| **D+ / D-**                          | D+、D- 接到的兩個通道。                                                                                                                                                                                               | CH 0 / CH 1     |
| **VBUS**                             | 勾選後多一個 VBUS 通道：報表列出 VBUS 上升與下降，並辨識 OTG 的 Session Request Protocol（SRP）。                                                                                                                     | 不勾選          |
| **ID**                               | 勾選後多一個 ID 通道：依準位區分 OTG A-device（Micro-A 插頭，ID 為低）與 B-device。                                                                                                                                   | 不勾選          |
| **D+/D- (LVDS)**                     | **Mode** 選 HS 時才顯示：接在 D+/D- 這對訊號上的 LVDS POD 通道（P 接 D+、N 接 D-）。                                                                                                                                  | CH 2            |
| **Speed**                            | **Auto** 依上拉電阻所在的線（FS 在 D+、LS 在 D-）與最先的封包判斷速度。**FS**、**LS** 為固定速度；封包實際是另一種速度時，Information 欄會註明。                                                                      | Auto            |
| **Data**                             | Detail Report 每列顯示的位元組數：8 或 16。                                                                                                                                                                           | 8 bytes per row |
| **Detail Report**                    | 不勾選：每個交易或控制傳輸一列。勾選：每列之下再縮排列出它的封包。控制傳輸的封包之間夾了別的裝置的交易時，封包仍依時間順序列出：先是那筆交易的列與封包，接著一列 `<請求名稱> (continued)`，下面是控制傳輸其餘的封包。 | 不勾選          |
| **Auto-correct swapped D+/D-**       | 封包的 J 狀態與上拉電阻所在的線不符時，視為 D+/D- 接反並反過來解碼，Information 欄會註明。不勾選：照接線解碼。                                                                                                        | 勾選            |
| **Hide SOF rows in the report**      | 不顯示只有 SOF 封包或 LS keep-alive 的列。                                                                                                                                                                            | 不勾選          |
| **Hide NAKed polls (IN/PING + NAK)** | 不顯示被 NAK 回應的 IN、PING token。                                                                                                                                                                                  | 不勾選          |
| **Startup hub address**              | 已知為 hub 的裝置位址，用於列舉之後才開始擷取的波形；該位址的 interrupt IN 資料會解讀為 hub 的狀態變化點陣圖。                                                                                                        | None            |
| **Mode**                             | **FS/LS**：只用 D+、D-。**HS (LVDS POD)**：多一個 **D+/D- (LVDS)** 通道，chirp 握手與 HS 封包從這個通道讀取；線路事件仍由 D+、D- 判斷（見 [HS](#hs)）。                                                               | FS/LS           |
| **Only device**                      | 勾選並輸入位址（0–127），報表只列出該裝置。位址 0 也會列出（每個裝置在 SetAddress 之前都在位址 0 列舉）。不屬於任何裝置的列（線路事件、SOF）照常顯示。                                                                | 不勾選，0       |
| **Only endpoint**                    | 勾選並輸入端點（0–15），報表只列出該端點。0 為控制端點。                                                                                                                                                              | 不勾選，0       |
| **One row per bulk transfer**        | 同一端點上連續的滿長度 bulk 交易，到結束傳輸的較短（或長度 0）封包為止，合為一列。Payload 欄顯示總長度，Information 欄顯示交易數。勾選 Detail Report 時不合併。                                                       | 不勾選          |

## Result

報表每個項目一列：一個交易、一個控制傳輸、一個線路事件，或一段只有 SOF 封包與輪詢的閒置列。

| 欄位            | 內容                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Link State**  | 該列之前的匯流排狀態：Detached、Attached、Reset、L0（運作中）、L1（LPM 休眠）、L2（暫停）。                                                                                                                                                                                                                                                                                                                                                   |
| **Item**        | 該列是什麼：控制傳輸為請求名稱（例如 `GetDescriptor (Device)`）；`IN` / `OUT` 在讀到裝置的 Configuration 描述元後會加上端點的傳輸類型（`Bulk IN`、`Interrupt IN`）；線路事件為事件名稱；閒置列為各項的次數，例如 `SOF (x8) NAK (x3) No answer (x8)`。                                                                                                                                                                                         |
| **Dev**         | 裝置位址。                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **EP**          | 端點編號。                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **Status**      | ACK、NAK、STALL、NYET、No handshake、Error。**Periodic**：本來就不會有 handshake（isochronous，以及送往 isochronous 或 interrupt 端點的 split 交易）。**Incomplete**：控制傳輸沒有走到 status stage，Information 欄寫「No status stage」（被別的傳輸打斷）或「Cut by capture end」。**Running**：控制傳輸提前結束（Live 擷取中，或封包太多放不下），Information 欄寫「Continues below」。封包列（Detail Report）為 CRC 檢查結果 OK 或 Error。 |
| **Payload**     | 資料長度與開頭的位元組。欄名依 label 的顯示型態加後綴：Payload(h)、(d)、(o) 或 (b)。                                                                                                                                                                                                                                                                                                                                                          |
| **Error**       | 匯流排與協定錯誤以紅底顯示：PID 檢查、CRC、bit stuffing、EOP、無回應。裝置回覆與規格不符時為警告，黃底。                                                                                                                                                                                                                                                                                                                                      |
| **Information** | 解出的描述元與請求；Mass Storage 的 CBW / CSW 與 SCSI 命令、HID 開機協定鍵盤與滑鼠報告、CDC 的 line coding；線路事件的實測時間。                                                                                                                                                                                                                                                                                                              |

**No response** 是錯誤：裝置沒有回應 token。以下兩種情況的顯示方式不同：

| 情況                                                                                                           | 顯示方式                                                                                                                                                                                                                                                     |
| -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 裝置沒有對 SETUP 回 ACK（主機會重送）                                                                          | 自己一列：Status 為 Error，Error 欄 `No response`，Information 欄 `SETUP w/o ACK - the host resends it`。主機重送的那個 SETUP 才是控制傳輸。                                                                                                                 |
| 探棒接在 hub 的下行埠（波形裡有送給一個沒回應過的 hub 的 SPLIT 或 hub 埠請求），而且該裝置到目前為止還沒回應過 | 不算錯誤：hub 會把主機給其他埠的 token 轉送到這一段，但看不到那些埠的回應。Status 為 No handshake，Information 欄 `No response - dev n not heard from yet`。它沒有回應的 IN / PING 輪詢併入閒置列，記為 `No answer (xN)`，Information 欄逐一列出裝置與端點。 |

接上、匯流排重置與 Mass Storage 裝置的列舉。Configuration 描述元列出介面與端點。

勾選 **One row per bulk transfer**、**Hide SOF rows** 與 **Hide NAKed polls** 時，讀取兩個區塊的 READ(10)：16 個資料封包在 CBW 與 CSW 之間合為一列 1024 bytes。

勾選 **Detail Report** 的 GetDescriptor (Device) 控制傳輸：先是傳輸那一列，接著是 setup、資料與狀態三個階段的封包。擷取檔只有這個傳輸，所以波形區看得到每個封包的資料位元組與 CRC。

勾選 **Detail Report** 的單一 OUT 交易。波形區列出三個封包的每個欄位：SYNC、PID、位址、端點、CRC5、資料位元組、CRC16 與 EOP。

### HS

| 項目                 | 內容                                                                                                                                                                  |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **儀器**             | LA4000 或 BusFinder，搭配 LVDS POD。                                                                                                                                  |
| **通道**             | D+、D- 兩路單端，加上接在這對訊號上的 LVDS POD：P 接 D+、N 接 D-。線路事件由 D+、D- 判斷；chirp 握手與 HS 封包從 LVDS 通道讀取。                                      |
| **取樣率**           | 2 GS/s。每個 HS 位元少於 3 個取樣點（1.44 GS/s）時，報表第一列為 `HS mode`，Information 欄 `<n> samples per HS UI - need >= 3`；仍會解碼。                            |
| **匯流排重置**       | 有 chirp 握手的重置結束後為 HS：Information 欄列出 SE0 長度並註明 `to the end of the host chirp K-J - HS`。只看到裝置的 chirp K 的重置結束後為 FS：`- chirp K seen`。 |
| **Link**             | 第一個 HS 列：`Link`，Information 欄 `HS link (packets on the LVDS channel)`。                                                                                        |
| **Live mode**        | HS 封包不在 live mode 解碼：報表第一列為 `HS mode`，Information 欄 `HS packets are not decoded live`，只解碼 D+、D-。                                                 |
| **Mode 為 FS/LS 時** | D+、D- 把 HS 連線讀成 SE0。匯流排重置之後 200 ms，出現一列 `Detach`，註明 `dev left (7.1.7.3) or link went HS`。                                                      |

裝置以 FS 接上，匯流排重置與 chirp 握手，接著以 HS 進行 GetDescriptor (Device)、SetAddress (5)、GetDescriptor (Device)、一個回 NYET 的 bulk OUT 與其後的 PING；**Mode** 為 HS。波形區顯示匯流排重置：LVDS 通道上裝置的 chirp K（2 ms）與主機的 K-J。
