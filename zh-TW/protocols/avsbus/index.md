# AVSBus (Adaptive Voltage Scaling Bus)

AVSBus（Adaptive Voltage Scaling Bus）為電源管理用串列匯流排（常見於 PMBus Part III），用於自適應電壓調節；解碼可選 MData／SData 與 Spec Ver。

通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

AVSBus Decode Settings

- **通道設定:** 設定 CLK／MOSI／MISO 接在邏輯分析儀的通道編號。
- **AVSBus:** 解碼資料類型（MData／SData）。Default 為 **MData**。
- **Spec Ver:** 規範版本（1.3／1.3.1／1.4／2.0）。Default 為 **1.4**。
- **Detail Report:** 在報告區顯示詳細資訊。勾選時**欄位啟用（Enable）**。Default 為**勾選**。

## Result

AVSBus 解碼結果
