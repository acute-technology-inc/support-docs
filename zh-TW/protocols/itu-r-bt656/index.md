# ITU-R BT.656 (CCIR656)

ITU-R BT.656（CCIR656）由國際電信聯盟無線電通訊組（ITU-R）制定，為影像視訊信號資料格式。採 YUV 顏色編碼（亮度與兩組色差），相較 RGB 頻寬較小。

**Data Bits** 或通道指派與來源不符時會解碼失敗。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

ITU-R BT.656 Decode Settings

- **通道設定:** 設定待測物上各個訊號端接在邏輯分析儀的通道編號。
- **Data Bits:** Data 通道數量（8／10）。Default 為 **8**。選 8-bit 時 D8／D9**欄位停用（Disable）**；選 10-bit 時 D8／D9**欄位啟用（Enable）**。
- **Save Raw Data:** 將分析結果存成 .bin 檔。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
