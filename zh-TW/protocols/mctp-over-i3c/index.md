# MCTP over I3C (Management Component Transport Protocol over I3C)

MCTP（Management Component Transport Protocol）over I3C 允許系統管理控制器（如 BMC、EC、NIC、GPU）透過 I3C 匯流排通訊；相較 MCTP over I2C，具較高速率、較低功耗與較彈性的裝置管理。

MCTP 為傳輸層無關協議，可在 PCIe、I2C、I3C、UART、Ethernet 等實體層運行。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

MCTP over I3C Decode Settings

- **Channel:** 指定 SCL／SDA 接在邏輯分析儀的通道。
- **Destination Address Configuration:** 設定裝置位址及其對應通訊協定（可開啟位址表；Default 會還原規格Default 位址階梯）。
- **Advanced Decode Setting:** 顯示原始 data 的詳細含義。各協定勾選時**欄位啟用（Enable）**進階解碼。Default：Control／PLDM／NCSI／Ethernet／SPDM 為**未勾選**。
  - Control／PLDM／NCSI／Ethernet／NVME／SPDM／Vendor PCI／Vendor IANA
- **SPDM Startup Setting:** SPDM 啟動參數。Default：Signature (S) **256**、HashCnt (H) **2**、Ext-AsymCnt (A) **1**、Ext-HashCnt (E) **1**。

## Result

MCTP over I3C 解碼結果

**Error 欄：** 列出封包的錯誤，多個錯誤以逗號隔開；同樣的錯誤在波形區以紅色顯示。

| 文字           | 意思                                                             |
| -------------- | ---------------------------------------------------------------- |
| `NACK`         | 位址或資料沒有被接受                                             |
| `T-bit parity` | 寫入時 T 位元的同位檢查錯誤                                      |
| `PEC`          | 封包檢查碼與計算值不同                                           |
| `No PEC`       | 封包在 PEC 之前結束                                              |
| `HeaderVer`    | 標頭版本不是 1                                                   |
| `PktSeq`       | 封包序號不是同一則訊息的下一號                                   |
| `No SOM`       | 後續封包找不到所屬的訊息：同一組 EID、TO、Msg Tag 的訊息已經結束 |
| `MIC`          | NVMe-MI 訊息的完整性檢查碼錯誤                                   |
| `IBI MDB`      | 帶內中斷的必要資料位元組不是 AEh                                 |

- 擷取在封包結束前停止時，PEC 欄顯示 `(no STOP)`，這不算錯誤。
- 訊息中有封包損壞而沒有重送，或缺少封包時，不檢查該訊息的 MIC。
- 位址表裡的位址都當成 MCTP 裝置解碼。其他種類的裝置用到其中的位址時，它的傳輸會顯示錯誤，請把該位址從表中移除。
- 讀取時裝置因為沒有封包可送而不接受位址，MsgType 欄顯示 `NACK`，這不算錯誤。
