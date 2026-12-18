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
