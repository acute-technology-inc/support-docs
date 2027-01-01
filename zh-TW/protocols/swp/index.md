# SWP (Single Wire Protocol)

SWP（Single Wire Protocol）由 European Telecommunications Standards Institute（ETSI）制定，用於 SIM 卡與 NFC 之間的通訊。

**S2** 須將電流訊號轉為電壓後再量測；層級（MAC／LLC）選錯會解碼失敗。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

SWP Decode Settings

- **S1:** 待測物電壓訊號通道。
- **S2:** 待測物電流訊號通道；需自行將電流轉為電壓後再以邏輯分析儀量測。勾選時\*\*欄位啟用（Enable）\*\***未勾選**。
- **Data Link Layer:** 依 MAC 或 LLC 規則解碼。Default 為 **MAC**。

## Result

MAC：

SWP MAC 解碼結果

LLC：

SWP LLC 解碼結果
