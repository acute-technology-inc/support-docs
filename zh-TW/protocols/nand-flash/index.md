# NAND Flash

快閃記憶體分為 NOR 型與 NAND 型。NAND Flash 相較於 NOR Flash 具有較高的儲存密度與較低的每位元成本。然而 NAND Flash 的 I/O 介面並沒有隨機存取外部定址匯流排，必須以區塊性方式讀取；今日隨身碟與多數記憶卡上都可看到 NAND Flash。

Device Width、啟動模式或 tREA／tDQSQ 與裝置不符時讀寫資料會解錯。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

Protocol Trigger 說明：[NAND Flash Trigger](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/nand-flash/index.md)

## Decode Settings

NAND Flash Decode Settings

- **通道設定:** 指定 CLE、ALE、RE、WE、CE、R/B、DQS 與 I/O 等通道。CE 與 R/B 各有 **…** 按鈕，開啟 **CE Groups**／**R/B Groups**（4 組）。板子上最多有 4 顆 CE# 輪流使用時，每顆 CE# 開一組；一條 R/B# 接 2 到 4 顆 CE# 時，在這幾組的 R/B 填同一個通道，busy 會對到發出它的命令。
- **Device Width:** 設定 8／16 bits 資料通道。Default 為 **x8**。
- **I/O 訊號自動遞增／自定義:** 選擇自動遞增（I/O Quick Setup）時，只需設定 I/O0（LSB），其他通道會自動擴增；選自定義（I/O User Defined）時需另開對話框逐通道設定**I/O Quick Setup**。

I/O User Defined

- **Flash 初始模式／Analysis Mode:** **SDR** 或 **Toggle / ONFI DDR**。Default 為 **SDR**。在型號清單點選型號時，會依型號設定此模式（SyncMode 型號 → Toggle / ONFI DDR，其他型號 → SDR），並一併設定 Device Width 與 DQS2（只有 x16 的 DDR 型號才勾選）。SyncMode 元件上電後通常先以 SDR 運作，直到主機切換介面（ONFI 5.2 §6.31.1 Table 6-15，以元件 datasheet 為準）；要解擷取中這段 SDR，點選型號後請把 Analysis Mode 改回 **SDR**。
- **tDS／tDH（Command Latch Cycle）:** 命令、位址與寫入資料的取樣點偏移，用來補償 LA 通道間的偏斜。byte 從「鎖存緣 − tDS + tDH」那個取樣點讀取；標籤顯示為 `tDS - x.x ns`／`tDH + x.x ns`（每格 5 ns，進位成整數個取樣點）。Default 為 **0 ns**（就在鎖存緣上）。不做 tDS／tDH 時序檢查，Error 欄不會出現 tDS／tDH；偏移大到碰到相鄰 byte 時，會讀到相鄰 byte。讀出資料不受影響（仍由 tREA／tDQSQ 決定）。2.5.4 以前存的 label（當時這兩個滑桿標示 `(not used)`）開啟時 tDS／tDH 會重設為 0 ns，解碼結果不變；要使用偏移請在 Settings 重新設定。
- **tREA／tDQSQ（Data Out Cycles）:** 讀出資料的取樣延遲。SDR：RE# 上升緣 + tREA（每格 5 ns）。Toggle / ONFI DDR：每個 DQS 緣 + tDQSQ（每格 0.5 ns）；解碼器不會自動找資料眼的中央。讀出資料有毛刺或晚一個 byte 時，請把 tDQSQ 設成元件 datasheet 的值（例：一份存成 0 ns 的擷取，設到約 4.5–16.5 ns 才解得正確）。DDR 模式下 Read ID、Get Features、Read Status 的每個 byte 都會出現兩次。Default 為 **tREA + 15.0 ns**、**tDQSQ + 0.0 ns**。2.5.5 以前的 MFC 對話框重開 Settings 時不會還原 tDQSQ 滑桿，按 OK 會存成 0；這樣存過的 label 請確認 tDQSQ。
- **儲存 NAND Flash Data:** 勾選後於 LA 工作目錄（預設：我的文件\\Acute\\）以 Bin 儲存 Read／Write 資料，檔名依當時讀寫操作命名。勾選時**欄位啟用（Enable）**。
- **不顯示 BUSY 狀態:** 報告視窗顯示／不顯示 BUSY START／BUSY END 等。勾選時**欄位啟用（Enable）**。
- **顯示 Erase 次數:** 顯示 NAND Erase command／address 統計。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
- **顯示／隱藏資料（Hide Items）:** 依條件隱藏／顯示報告內容。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
- **Invert RE# (W/R#)／Invert DQS:** DDR 模式下若誤接 RE／DQS#，可勾選後解碼。勾選時**欄位啟用（Enable）**。
- **不填滿報告 Address 欄位／Auto-fill Address:** 未勾選填滿時會自動計算 Write／Read address 並填滿；勾選則不填滿。Default：Auto-fill Address 為**未勾選**。
- **忽略 ALE／CE#／RB# 訊號:** 勾選可忽略該腳位；忽略 ALE 時需選定 2 或 3 byte Row Address。勾選時**欄位啟用（Enable）**。
- **報告每列 Byte 數:** 8／16／24／32。Default 為 **16**。
- **儲存檔名範例:** 如 `NF_DI_Row017821h_Col0000h_CE1_1.bin`；內容可與報告視窗對照。
- **裝置資訊:**
  - **製造商:** 選擇正確或命令格式相容的型號以便命令解析；選 Custom 可自建指令表（見下）。Default 為製造商 **Hynix**。換製造商時會選該製造商的第一個型號，只套用它的 Device Width；Analysis Mode 與 DQS2 不變。
  - **型號:** 支援之 NAND Flash 型號。Default 為清單第一個型號。點選型號會套用該型號的 Analysis Mode、Device Width 與 DQS2（見 Analysis Mode）。型號有列出 tREA、tDQSQ 時，也會一併換成型號的值，所以要依資料手冊設定 tDQSQ 時，請在選好型號之後再調整。開檔、按 Cancel、或不改設定直接按 OK，都不會改動任何設定。
- **Default（預設）:** 把所有設定（含 CE#／R/B# 腳位選項）還原成新 label 的值；MFC 與 Qt 結果相同（2.5.5 起）。
- **Custom 自行建立指令表說明:** 欲使用此功能，請先在 LA 工作目錄下（預設路徑：我的文件\\Acute\\）建立 **AqNFCustom.txt**。Manufacturer、PartNo、#CE/RB、X16、SyncMode、Cmd 為關鍵字，必須輸入且不可修改。
- **指令列範例:** `Cmd=Read, Read, tR, 60, , , N, N, N, 00, 30`；`Cmd=Read Status, Read Stat., , , , , Y, N, Y ,70`；`Cmd=Two-Plane Page Program, TPP Prog., tDBSY, 1, tPROG, 5000, N, Y, N, 80, 11, 81, 10`。
- **欄位說明:**
  - **完整／縮寫名稱:** 如 Read Status／Two-Plane Page Program 為完整名稱；Read Stat.／TPP Prog. 為縮寫（波形區過長時使用）。
  - **Busy Time 檢查:** 如 tDBSY 為 1 µs、tPROG 為 5000 µs；超過時會在報告的 Error 欄顯示。不檢查時請填空白並加逗號；名稱可由使用者自訂。
  - **三個旗標:** 以 `Cmd=Read Status, Read Stat., Y, N, Y ,70` 為例：第 1 個 Y 表示可作用於 Busy；第 2 個 N 表示不允許被特定指令插入；第 3 個 Y 表示允許插入多階指令（例如 70h 可插入 Two-Plane Page Program 的 11h 與 81h 之間）。選擇 Custom 後，型號會顯示檔案中的廠商／型號，並依指令顯示分析結果。

## Result

NAND Flash 解碼結果

### 報表欄位

| 欄位                   | 內容                                                                                                                                                             |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CE                     | 該列所屬的 CE 群組，從 0 起算                                                                                                                                    |
| Command                | 命令名稱與 opcode，例如 `READ ID (90)`。每個命令只出現一次：只是接續同一命令資料的後續列，Command 欄留空                                                         |
| Row / Column / Feature | 主機送出的每個位址 cycle；row 與 column 的 cycle 數依元件而定（例如 2 column + 4 row），不截短                                                                   |
| D0–Dn、ASCII           | 資料 byte，每列 *報告每列 Byte 數* 個                                                                                                                            |
| Error                  | 空白 = 沒有錯誤。R/B# busy 超過所選型號的上限時顯示 `<tParam> over spec (max <上限>)`，例如 `tR over spec (max 24.90 us)`，紅底。busy 時間是解碼器唯一判定的時序 |
| Information            | 只放量測到的 busy 時間，例如 `tR: 40.00 us`（不加 `(Error)` 字尾）；超出計數範圍時以 `>` 開頭                                                                    |

報表最前面的提示列（Information 欄）：

| 提示列                                                                                        | 意義                                                                                                                                                                        |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Device: <vendor> <part number>`                                                              | 用來判定 busy 時間的型號                                                                                                                                                    |
| `(model index N out of range - using first part; busy limits may not match the real device)`  | 存檔裡的型號位置超出型號清單，解碼器改用第一個型號，Error 欄可能把實際元件規格內的 busy 判為超規格。請在 Settings 重新選型號；不改型號直接按 OK，越界的位置與這一列都會保留 |
| `Pin Auto-Detection Result`、`WE# polarity Auto: detected …`／`RE# polarity Auto: detected …` | WE#／RE# 極性設為 Auto，且判定結果與標準匯流排不同                                                                                                                          |

命令名稱：

- Command 欄的 `UNKNOWN (xx)` 不是錯誤：型號的命令表不可能列全，命令表沒有的 opcode 或不完整的序列會顯示 `UNKNOWN (xx)`，Error 欄留空。
- 型號命令表沒有列、但屬於 ONFI 標準的命令，會顯示 ONFI 5.2 的名稱，例如 `Read Status Enhanced (78)`，不再是 `UNKNOWN`。這類命令沒有 busy 上限。
- Multi-plane block erase 每個 plane 一列。
- 2.5.5 起解碼器與 Settings 使用同一份型號清單與同一條選型規則，命令名稱與 `UNKNOWN` 列數可能與舊版不同。
- 2.5.6 起命令統計每個命令只算一次（接續列不重複計算）。

## 限制

- 不支援 live mode。
- 不支援 ONFI NV-DDR（第一代，CLK + W/R#）；Toggle / ONFI DDR 解的是以 DQS 取樣的介面。
- 開啟舊版存的檔案時會自動升級設定；在 Settings 按 OK 後以新格式儲存。
