# SMLink (System Management Link)

SMLink 是 Intel 平台控制器（PCH）的系統管理連線。PCH 提供 SMLink0 與 SMLink1 兩組介面，皆由 Intel CSME 控制。SMLink0 主要連接整合式 LAN PHY；SMLink1 連接嵌入式控制器（EC）或基板管理控制器（BMC），在整合 USB-C 的平台上則連接 USB-C PD 控制器與 re-timer，這些裝置透過 PMCALERT# 通知 PCH。每組介面由時脈線（SMLCLK）與開汲極資料線（SMLDATA）組成，相容於 SMBus/I2C，最高支援 1 MHz；用於 USB-C 時 Intel 建議使用 100 kHz（Intel 500 Series Chipset Family PCH Datasheet, Volume 1, 631119-007，第 25 章）。

解碼內容為 SMLCLK 與 SMLDATA 上可觀察到的傳輸：START 與 repeated START、7-bit 位址、R/W 方向、資料位元組、ACK/NACK 與 STOP，並可解碼低準位有效的 PMCALERT# / ALERT# 訊號。資料位元組以原始數值顯示，不會被解讀成特定裝置的暫存器、byte count 或命令。

## Decode Settings

SMLink Decode Settings

| 設定                                         | 說明                                                                                                                                                                                                                                                                                                                                                                     | Default         |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| **Decode active-low alert intervals**        | 將 **PMCALERT# / ALERT#** 通道當作低準位有效的 alert 解碼。解碼起點的準位、每次 assert（拉低）與每次 deassert 各新增一列 **Alert**；deassert 那一列會附上低準位時間（ms 與取樣點數）。未勾選時不解碼 alert 通道。                                                                                                                                                        | 未勾選          |
| **Validate ACK/NACK and transaction ending** | 在 **Error** 欄回報以下錯誤： **Address NACK**：target 未對位址回 ACK。 **Unexpected data NACK**：寫入的位元組被 NACK，或讀取時最後一個以外的位元組被 NACK。 **Read ended without master NACK**：master 對最後一個讀取位元組回 ACK。 **Incomplete transaction (missing STOP)**：擷取資料在 STOP 之前結束。 未勾選時以上錯誤都不回報，**ACK** 欄仍會顯示每一個 ACK/NACK。 | 勾選            |
| **Glitch filter**                            | 忽略 SMLCLK 與 SMLDATA 上短於 **Pulse < … samples** 所設取樣點數（2～17）的脈衝。                                                                                                                                                                                                                                                                                        | 勾選，2 samples |

## Result

報表開頭有兩列不是匯流排上的傳輸：**Capture** 在 **Information** 欄顯示實測的 SMLCLK 速率，**Settings** 顯示通道配置，以及 alert 解碼與錯誤檢查是否開啟。其後每個位址階段（address phase）一列 **Transfer**；以 repeated START 開始的階段也是獨立的一列，並在 **Information** 欄標示 `Repeated START`。

| 欄位            | 內容                                                                           |
| --------------- | ------------------------------------------------------------------------------ |
| **Type**        | `Capture`、`Settings`、`Transfer`、`Alert`，或 `Error`（不屬於任何傳輸的錯誤） |
| **Address**     | 16 進位的 7-bit 位址，例如 `0x2C`                                              |
| **R/W**         | `Write` 或 `Read`                                                              |
| **Data**        | 該階段全部資料位元組，16 進位、以空格分隔                                      |
| **ACK**         | 位址與每個資料位元組的 ACK/NACK：`Addr:A D0:A D1:N`（`A` = ACK，`N` = NACK）   |
| **Error**       | **Validate ACK/NACK and transaction ending** 檢查出的錯誤；有內容時為紅底      |
| **Information** | `Repeated START`、alert 狀態與低準位時間、實測速率                             |

下圖依序為：對 0x2C 寫入三個位元組；對 0x44 寫入一個位元組，接著以 repeated START 從 0x44 讀取兩個位元組；以及一個 40 µs 的 alert 脈衝。最後一個讀取位元組由 master 回 NACK（`D1:N`），這是讀取的正常結束方式。
