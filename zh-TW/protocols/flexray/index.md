# FlexRay

FlexRay 是車內網路標準(ISO 17458),有 A、B 兩個通道,每個通道最高 10 Mbps。訊框在靜態區段(每個時槽固定屬於一個節點)與動態區段(節點依需要傳送)中傳送。本解碼量測的是 FlexRay 控制器與收發器(transceiver)之間的通訊層訊號:**TxD + TxEN**,或 **RxD**(可加 **RxEN**)。

## Decode Settings

FlexRay Decode Settings

| 設定                   | 說明                                                                                                                                                                                                                                                                                                      | 預設                     |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------ |
| **解碼模式**(通道設定) | **Communication Data (TxD):** 兩個通道,量測收發器的 **TxD** 與 **TxEN**(TxEN 為低電位時送出訊框)。 **Communication Data (RxD):** 量測收發器的 **RxD**,一個通道;勾選 **RxEN** 時,第二個通道接 RxEN。                                                                                                       | Communication Data (RxD) |
| **RxEN**               | 僅 RxD 模式。勾選後加入 RxEN 通道。                                                                                                                                                                                                                                                                       | 不勾選                   |
| **自動偵測 Data Rate** | 由訊號量測位元速率。取消勾選時可選 2.5 / 5 / 10 Mbps,或輸入 1 至 20 Mbps。                                                                                                                                                                                                                                | 勾選(手動值 10 Mbps)     |
| **FlexRay Channel**    | 24-bit 訊框 CRC 使用哪個通道的初值:**Channel A**(0xFEDCBA)、**Channel B**(0xABCDEF)或 **Auto**。選 **Auto** 時每一框兩種初值都檢查,Information 欄會在第一個通過的框、以及通道改變時顯示 `CRC Channel A (auto)` 或 `CRC Channel B (auto)`。固定選的通道與匯流排不符時,每一框都會顯示 `Trailer CRC Error`。 | Auto                     |
| **波形中顯示刻度**     | 在解碼波形上顯示位元刻度。                                                                                                                                                                                                                                                                                | 不勾選                   |

## Report

每一框從新的一列開始;Payload 超過 8 bytes 時接續在下一列,每列 8 bytes。

| 欄位             | 內容                                                                                  |
| ---------------- | ------------------------------------------------------------------------------------- |
| **RPNCS**        | 五個指示位元,依序為 Reserved、Payload preamble、Null frame、Sync frame、Startup frame |
| **Frame Id**     | 11-bit 訊框 ID                                                                        |
| **Pay Len**      | Payload 長度,單位為 2-byte word                                                       |
| **HCRC(h)**      | 11-bit 表頭 CRC                                                                       |
| **Cyc Cnt**      | 週期計數,0 至 63                                                                      |
| **D0..D7**       | Payload 資料,依 label 選定的數值格式顯示                                              |
| **CRC(h)**       | 24-bit 訊框 CRC,位於該框的最後一列                                                    |
| **DTS**          | 訊框以 Dynamic Trailing Sequence 結束(動態區段)時顯示 `X`                             |
| **ASCII(D0-D7)** | 該列 Payload 資料的文字顯示                                                           |
| **Information**  | 錯誤訊息與註記,見下表                                                                 |

| Information                                     | 意義                                                                            |
| ----------------------------------------------- | ------------------------------------------------------------------------------- |
| `Unable to detect TSS`                          | 訊框開頭的低電位長度不在 3 至 15 bits 之間                                      |
| `Unable to detect FSS`                          | TSS 之後沒有 Frame Start Sequence                                               |
| `Unable to detect BSS`                          | 缺少 Byte Start Sequence,訊框在該 byte 中止                                     |
| `Unable to detect FES`                          | 訊框在 CRC 與 Frame End Sequence 收完之前就結束                                 |
| `Header CRC Error`                              | 表頭 CRC 不符                                                                   |
| `Trailer CRC Error`                             | 訊框 CRC 與所選的 FlexRay Channel 不符                                          |
| `CRC Channel A (auto)` / `CRC Channel B (auto)` | FlexRay Channel 為 Auto 時,CRC 通過的通道。顯示在第一個這樣的框、以及通道改變時 |

## Result

FlexRay Communication Data(RxD),10 Mbps,FlexRay Channel 設為 Auto。

FlexRay Communication Data(RxD)
