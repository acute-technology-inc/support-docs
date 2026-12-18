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
