# MCTP over SMBus/I2C (Management Component Transport Protocol over SMBus/I2C)

MCTP（Management Component Transport Protocol）over SMBus/I²C 是 DMTF 制定的管理通訊協議，允許管理控制器（如 BMC、EC、NIC）透過 SMBus 或 I²C 通訊，用於設備監控、遠端管理、電源與散熱控制等，常見於伺服器、嵌入式系統與硬體監控。

SMBus 與 I²C 使用相同的電氣匯流排與相同的 MCTP 綁定，因此由同一組解碼涵蓋；無論匯流排標示為 SMBus 或 I²C，都選用此解碼。

MCTP 為傳輸層無關協議，可在 PCIe、I²C、SMBus、I3C、UART、Ethernet 等介面運行。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

MCTP over SMBus/I2C Decode Settings

- **Channel:** 指定 SCL／SDA 接在邏輯分析儀的通道。
- **Destination Address Configuration:** 設定裝置位址及其對應通訊協定（可開啟位址表；Default 會還原規格Default 位址階梯）。
- **Advanced Decode Setting:** 顯示原始 data 的詳細含義。各協定勾選時**欄位啟用（Enable）**進階解碼。Default：Control／PLDM／NCSI／Ethernet／SPDM 為**未勾選**。
  - Control／PLDM／NCSI／Ethernet／NVME／SPDM／Vendor PCI／Vendor IANA
- **SPDM Startup Setting:** SPDM 啟動參數。Default：Signature (S) **256**、HashCnt (H) **2**、Ext-AsymCnt (A) **1**、Ext-HashCnt (E) **1**。

## Result

MCTP over SMBus/I2C 解碼結果

**Error 欄：** 列出封包的錯誤，多個錯誤以逗號隔開；同樣的錯誤在波形區以紅色顯示。

| 文字        | 意思                                                             |
| ----------- | ---------------------------------------------------------------- |
| `NACK`      | 位址或資料沒有被接受                                             |
| `PEC`       | 封包檢查碼與計算值不同                                           |
| `No PEC`    | 封包在 PEC 之前結束                                              |
| `ByteCount` | Byte Count 欄位與實際位元組數不同                                |
| `CMD code`  | 命令碼不是 0Fh                                                   |
| `SlaveAddr` | 來源位址位元組的 bit 0 不是 1                                    |
| `HeaderVer` | 標頭版本不是 1                                                   |
| `PktSeq`    | 封包序號不是同一則訊息的下一號                                   |
| `No SOM`    | 後續封包找不到所屬的訊息：同一組 EID、TO、Msg Tag 的訊息已經結束 |
| `MIC`       | NVMe-MI 訊息的完整性檢查碼錯誤                                   |

- 擷取在封包結束前停止時，PEC 欄顯示 `(no STOP)`，這不算錯誤。
- 訊息中有封包損壞而沒有重送，或缺少封包時，不檢查該訊息的 MIC。
- 位址表裡的位址都當成 MCTP 裝置解碼。其他種類的裝置用到其中的位址時，它的傳輸會顯示錯誤，請把該位址從表中移除。
