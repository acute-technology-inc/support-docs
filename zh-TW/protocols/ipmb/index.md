# IPMB (Intelligent Platform Management Bus)

IPMB 是在平台內各智慧型裝置之間傳遞 IPMI 訊息的管理匯流排，連接的裝置包括 BMC、電源供應器控制器、前面板控制器與背板控制器。Intel 在 IPMB Communications Protocol Specification v1.0 把它定義為 I2C 的子集：100 kbps、**只用 Master Write 交易**、每筆交易只有一個 slave 位址、不使用 Repeated START。

一則訊息就是一筆 I2C 寫入交易，從 START 到 STOP。線上的第一個 byte 是 I2C 位址 byte，所以它是這則訊息的**目的端**。

|        | Request                 | Response                             |
| ------ | ----------------------- | ------------------------------------ |
| Byte 1 | rsSA（回應端位址）      | rqSA（請求端位址）                   |
| Byte 2 | netFn（偶數）/ rsLUN    | netFn（奇數）/ rqLUN                 |
| Byte 3 | chk1                    | chk1                                 |
| Byte 4 | rqSA                    | rsSA                                 |
| Byte 5 | rqSeq / rqLUN           | rqSeq / rsLUN                        |
| Byte 6 | Command                 | Command                              |
| Byte 7 | Data（0 個或多個 byte） | Completion Code                      |
| 之後   | chk2                    | Data（0 個或多個 byte），然後是 chk2 |

- netFn 是 byte 2 的高 6 bit，LUN 是低 2 bit。netFn 為**偶數**是 request，**奇數**是 response。
- **chk1** 涵蓋位址 byte 與 byte 2。**chk2** 涵蓋 chk1 之後到它自己之前的全部 byte，所以**不包含**兩個位址。兩者都是 byte 總和的 2's complement：被涵蓋的範圍加上檢查碼，總和為 0。
- Command 名稱、NetFn 名稱與 Completion Code 來自 IPMI v2.0，IPMB 1.0 把它們的定義交給 IPMI。
- **Broadcast** 訊息（用於 Broadcast Get Device ID）前面多一個 general call 位址 `00h`，其後的第一個 byte 才是回應端的位址。

## 解碼設定

解碼設定

| 設定                   | 作用                                                                                                                                                                                                                   | 預設       |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| **SCL**、**SDA**       | 兩條 I2C 訊號。                                                                                                                                                                                                        | CH 0、CH 1 |
| **Flag out-of-spec**   | 一則訊息從 START 到 STOP 超過 20 ms（IPMB 1.0 Table 4-1 的 T1）時，在 **Information** 欄以故障回報。實測的 SCL 速率高於 100 kHz 時，在報表表頭加一列說明；它是說明、不是錯誤，因為更快的匯流排上的流量也可能完全正常。 | 勾選       |
| **Show I2C bus layer** | 在波形區把底層的 I2C 方塊（START、Repeated START、acknowledge、STOP）畫在 IPMB 方塊旁邊。                                                                                                                              | 勾選       |
| **Show R/W field**     | 位址改以 7-bit 數值加 R/W bit 顯示，不顯示 8-bit byte。例如 byte `56h` 顯示為 `2Bh W`。只改變顯示。                                                                                                                    | 未勾選     |
| **Write / Address**    | 位址方塊的顏色。NetFn、Seq、Command、Completion Code 與 Data 的顏色在它旁邊設定。                                                                                                                                      | 依欄位     |

- label 的顯示型態（Hex、Dec、Oct、Bin、ASCII）套用在每一個數值上，波形區與報表都一樣。位址帶進位後綴：hex 是 `h`、八進位是 `o`、二進位是 `b`；十進位與 ASCII 沒有後綴。
- 波形區檢查碼區塊的顏色是固定的：相符為綠色，不符為紅色。
- **Read**（位址 byte 的最低位元為 1）以紅色畫出。IPMB 只用寫入，所以匯流排上出現讀取就不是 IPMB 訊息。這個顏色不能更改。

## 解碼結果

Request 與 Response —— 一列一則訊息

每份報表開頭的幾列在描述這次解碼：

| 列   | 範例                               | 意義                                                                                                                               |
| ---- | ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| 1    | `SCL Clock: 100 kHz (measured)`    | 從擷取檔自己的邊緣量出的時脈速率。`none - no full byte` 表示擷取檔裡沒有完整的 byte 可以量。Live 期間顯示 `not measured in live`。 |
| 2    | `IPMB 1.0 frame / IPMI v2.0 names` | 訊框與名稱所依據的文件。                                                                                                           |
| 接著 | `Above 100 kHz (IPMB 1.0 1.11)`    | 只有在勾選 **Flag out-of-spec** 且實測速率高於 100 kHz 時才出現。                                                                  |

每則訊息是一列：

| 欄位                 | 內容                                                                                                                                                                                                                                                                                           |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Type**             | `Request`、`Response`、`Broadcast`，或不是 IPMB 訊息的交易 `Non-IPMB`。                                                                                                                                                                                                                        |
| **Dest**、**Source** | 訊息的目的端與來源端，進位依 label 的顯示型態，後面接各自的 LUN：`56h:0`。目的端的 LUN 是 netFn byte 的低 2 bit，來源端的是 Seq byte 的低 2 bit。                                                                                                                                              |
| **NetFn**            | netFn 的值與名稱，例如 `06h Application`。                                                                                                                                                                                                                                                     |
| **Seq**              | 請求端的序號。重送時 Seq 不變。                                                                                                                                                                                                                                                                |
| **Command**          | 命令碼與名稱，例如 `01h Get Device ID`。不在 IPMI Table G-1 的碼（OEM 與較新的碼）只顯示數值。表中名稱後面括號裡的別名或附註（例如「(a.k.a. 'Event Message')」、「(optional)」）不顯示。                                                                                                       |
| **Completion**       | Completion Code 與它的意義，只有 Response 才有。非 0 的碼是回應端的答覆，不會被報成錯誤。                                                                                                                                                                                                      |
| **Data**             | payload。較長的 payload 接續到下一列；每列的 byte 數依進位而定（hex 為 8）。                                                                                                                                                                                                                   |
| **Information**      | 故障寫在最前面，整格變紅：位址或 byte 未被 acknowledge、訊息超過 20 ms、檢查碼不符（`chk1 mismatch`、`chk2 mismatch`）。說明接在 `;` 後面：交易為什麼是 Non-IPMB、提早結束的訊息、不在表上的命令、保留的 netFn、廣播。例如 `Byte NACK by target; Msg ends before chk2`。只有說明的列不是紅色。 |

檢查碼不符、沒有人 acknowledge 的位址、以及一次讀取

### 什麼算是 IPMB 訊息

IPMB 只用寫入交易，而且其他 I2C 裝置可以共用同一條匯流排，所以每一筆交易都要分類：

| 交易                              | Type                           | 說明                                                                      |
| --------------------------------- | ------------------------------ | ------------------------------------------------------------------------- |
| 位址之後有 6 個以上 byte 的寫入   | Request / Response / Broadcast | 判定檢查碼，不符時在 **Information** 以故障顯示。                         |
| 2 到 5 個 byte、chk1 驗得過的寫入 | Request / Response             | `Msg ends before chk2`。不是故障：擷取被截斷不是匯流排故障。              |
| 2 到 5 個 byte、chk1 驗不過的寫入 | Non-IPMB                       | `Not IPMB: short - chk1 fails`。                                          |
| 只有一個資料 byte 的寫入          | Non-IPMB                       | `Not IPMB: 1 data byte`。                                                 |
| 沒有任何資料 byte 的寫入          | Non-IPMB                       | `Addr only - no data bytes`。                                             |
| 讀取，或含 Repeated START 的交易  | Non-IPMB                       | `Not IPMB: Rd (IPMB is Wr only)` / `Not IPMB: repeated START`。不是故障。 |

Non-IPMB 那一列的 byte 顯示在 **Data**。讀取另外以紅色的 **Dest** 格標示。

### 波形區的方塊

| 方塊                       | 內容                                                                   |
| -------------------------- | ---------------------------------------------------------------------- |
| `Dest:`、`Addr:`、`Bcast:` | 位址 byte。訊息用 `Dest`，Non-IPMB 交易用 `Addr`，廣播前綴用 `Bcast`。 |
| `NetFn:`、`Seq:`           | netFn byte 與 Seq byte 的高 6 bit。                                    |
| `LUN:`                     | 同一個 byte 的低 2 bit，自成一個方塊。                                 |
| `Src:`                     | rqSA 或 rsSA。                                                         |
| `Cmd:`、`CC:`              | 命令碼與 Completion Code。                                             |
| `CHK1:`、`CHK2:`           | 檢查碼，綠色或紅色。                                                   |
| 只有數值                   | 資料 byte。                                                            |

### SCL 與 SDA 接反時

兩支探棒接反的擷取檔會解不出任何東西。報表會說明這件事，並指出要改什麼：

```
SCL Clock: none - no full byte
SCL/SDA swapped? SDA edges > 2x
Swap SCL and SDA in Ch settings
```

解碼不會自己對調通道。這則說明只在完全沒有解出任何 byte、而且資料線的邊緣數超過時脈線兩倍時才會出現。

### 限制

| 項目                                           | 行為                                                                |
| ---------------------------------------------- | ------------------------------------------------------------------- |
| Live                                           | 一則訊息在它的 STOP 到達時解碼一次，之後不再修正。不量測 SCL 速率。 |
| Bridge 訊息（netFn `02h`/`03h`）               | Send Message 的 payload 以資料顯示；裡面包的訊息不解碼。            |
| Group Extension（netFn `2Ch`/`2Dh`）           | 命令以數值顯示；不解讀 group code。                                 |
| Request 與 Response 的配對、回應時間、Seq 重送 | 不回報。                                                            |
