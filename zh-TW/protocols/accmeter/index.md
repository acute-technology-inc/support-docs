# AccMeter (Accelerometer)

Accelerometer（AccMeter）匯流排分析提供 SPI 通訊介面加速度計解碼，可進一步計算平均並繪製走勢曲線圖方便觀測。

通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

AccMeter Decode Settings

- **通道設定:**
  - **CS:** Chip Select 通道。
  - **CLK:** Clock 通道。
  - **SDI:** Data 輸入腳位。
  - **SDO:** Data 輸出腳位。
- **觸發緣設定:**
  - **CS:** Chip Select 有效準位（Active Low／Active High）。Default 為 **Active Low**。
  - **SDI:** 在 Clock 的 Rising／Falling 擷取資料。Default 為 **Rising**。
  - **SDO:** 在 Clock 的 Rising／Falling 擷取資料。Default 為 **Rising**。
- **型號:** 選擇加速度計 IC 型號。Default 為 **LIS2DH**。
- **初始 Full-Scale:** 解碼開始時的 Full-Scale。Default 為該型號第一個選項（LIS2DH 為 **2**）。
- **顯示設定:**
  - **曲線圖 (Plot):** 以時間與加速度值繪製曲線。勾選時**欄位啟用（Enable）** X／Y／Z。Default 為**未勾選**（X／Y／Z Default 為 勾選）。
  - **進階解碼:** 開啟位址、數值換算。勾選時**欄位啟用（Enable）**平均值相關欄位。Default 為**勾選**。
  - **計算平均值:** 開啟平均統計（範圍 ±255 筆）。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。

## Result

標準解碼功能：

AccMeter 標準解碼

進階解碼＋曲線圖繪製：

AccMeter 進階解碼與曲線圖
