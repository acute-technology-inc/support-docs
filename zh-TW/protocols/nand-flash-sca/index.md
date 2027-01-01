# NAND Flash SCA (NAND Flash Separate Command Address)

NAND Flash SCA（Separate Command Address）用於 **Command／Address 分線**（CA 匯流排）的 NAND Flash 介面解碼，與傳統 CLE／ALE 共用資料匯流排的 [NAND Flash](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/nand-flash/index.md) 不同。設定外掛與 NAND Flash 同族，但通道標籤、Analysis Mode 與 SCA Header 為 SCA 專用。

錯誤的 **Analysis Mode**、CA／CLK 接線或 **Channel Phase Delay** 會造成命令／位址或資料解錯。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

NAND Flash SCA Decode Settings

- **Device Width:** 只有 **x8**，**x16** 停用。ONFI 5.2 定義的 SCA 資料匯流排只有 DQ[7:0]。
- **I/O 訊號自動遞增／自定義（I/O Quick Setup／I/O User Defined）:** 自動遞增時只需設定 I/O0（LSB），其餘 I/O 自動擴增；自定義時另開對話框逐通道設定。Default 為 **I/O Quick Setup**。
- **通道設定:** 指派 SCA 訊號至邏輯分析儀通道（通道編號不列 Default）。
  - **I/O0（LSB）／I/O 範圍:** 資料線 DQ0～DQ7。
  - **CA_CE:** Chip Enable 群組。主畫面以 **…** 開啟 **CA_CE Groups**（見下），可設定多組 CE 通道。
  - **CA[1]／CA\[0\]:** Command／Address 匯流排位元。
  - **CLK:** CA 時脈。
  - **DQS／DQS2:** 資料選通。SCA 只有 x8，只用 DQS；DQS2 選項與它的通道停用（灰色）。
  - **RE／R/B:** Read Enable 與 Ready／Busy。
- **Analysis Mode:** **CA Only**（僅解 SCA／CA 封包）、**DQ Only**（僅解資料路徑）、**CA + DQ**（CA 封包與資料一併分析）。Default 為 **CA + DQ**：新 label 預設同時解 CA 與 DQ 匯流排。
- **SCA Header:** 開啟 SCA Decode Reference（見下），定義 Header 0x0–0xF 的 Kind 與解碼方法。按鈕一律顯示；Analysis Mode 為 **DQ Only** 時沒有作用。
- **Channel Phase Delay:** 調整 CA 取樣相位（對應畫面 CA[1]／CA[0] 滑桿）。Default：**CA[1] + 0**、**CA[0] + 0**（有取樣頻率時以 ns 顯示）。
- **Data Out Cycles（tREA／tDQSQ）:** 讀出資料延遲。Default 為 **tREA + 15.0 ns**、**tDQSQ + 0.0 ns**（有取樣頻率時以 ns 顯示）。讀在轉態處導致數值不正確時，請調到訊號穩定點。
- **Options:**
  - **Hide Items:** 依條件隱藏／顯示報告項目；勾選後可按 **…** 設定。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
  - **Show Erase Count:** 顯示 Erase command／address 統計。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
  - **Auto-fill Address Commands:** 自動填寫報告 Address。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
  - **SCA Advanced Report:** 輸出較詳細的 SCA 報告。一律顯示；在不適用的 Analysis Mode 下沒有作用（例如 **DQ Only**：勾選與否報表相同）。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
- **裝置資訊:**
  - **製造商（Vendors）:** 選擇正確或命令格式相容的廠商；選 Custom 可自建指令表（說明見 [NAND Flash](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/nand-flash/index.md)）。Default 為 **Hynix**。換製造商時會選該製造商的第一個型號；Device Width 維持 **x8**，Analysis Mode 不變。
  - **型號（Model）:** 支援之規格／型號清單。Default 為清單第一個型號。點選型號時，型號有列出 tREA、tDQSQ 就會一併換成型號的值；請在選好型號之後再調整 **Data Out Cycles**。
- **報告每列 Byte 數:** 8／16／24／32。Default 為 **16**。

### CA_CE Groups

按 CA_CE 旁的 **…** 開啟。可為多組 CE（CE0–CE7）指定通道與是否使用（Used）。**Group 1（主 CA_CE）永遠啟用**；其餘群組勾選 Used 時**欄位啟用（Enable）**。Default：僅 Group 1 啟用，其餘群組通道為 0。

### SCA Header（SCA Decode Reference）

按 **SCA Header** 開啟。以 Header **0x0–0xF** 對應 **Kind（CA Packet Type）** 與解碼方法（Output／Input／VSP／Reserved）。設定寫入工作目錄的 `sca_decode_reference.txt`；**Restore Default** 還原內建對照表（例如 0x0 = CA Data Output／Output、0x2 = Command／Input、0x8 = CA Data Input／Input 等）。

共用的 Custom 指令表（`AqNFCustom.txt`）見 [NAND Flash](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/nand-flash/index.md)。

## 報表

報表最後是 **Error** 欄，再來是 **Information** 欄。

| 欄位        | 內容                                                                                                                                                                                       |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Error       | 空白 = 沒有錯誤。R/B# busy 超過所選型號的上限時顯示 `<tParam> over spec (max <上限>)`（例如 `tR over spec (max 24.90 us)`）；CA 封包還沒收完 CA_CE# 就拉高時顯示 `Incomplete Packet`。紅底 |
| Information | 只放量測到的 busy 時間，例如 `tR: 40.00 us`；超出計數範圍時以 `>` 開頭                                                                                                                     |

報表最前面的提示列（Information 欄）：`Device: <vendor> <part number>` 是用來判定 busy 時間的型號；`(model index N out of range - using first part; …)` 表示存檔裡的型號位置超出清單、改用第一個型號（請在 Settings 重新選型號）；RE# 極性設為 Auto 且判定結果與標準匯流排不同時，會出現 `Pin Auto-Detection Result` 與 `RE# polarity Auto: detected …`。Command 欄的 `UNKNOWN (xx)` 不是錯誤。

## 限制

- 不支援 live mode。
