# MDDI (Mobile Display Digital Interface)

Mobile Display Digital Interface（MDDI）是高通在 2004 年針對移動式穿戴裝置發表的顯示屏通訊協議，相較於傳統通訊模式為高速且低功耗的方案，主要應用於手機中做為 CPU 和顯示屏之間的通信。資料來源根據 VESA Mobile Display Digital Interface Standard Version 1.2，目前僅支援 Type I 的傳輸模式解碼分析。

**STB**／**D0+/-** 接錯或 D0 來源選錯會解碼失敗。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

MDDI Decode Settings

- **通道設定:**
  - **MDDI STB:** MDDI Strobe 通道。
  - **MDDI D0+/-:** MDDI Data 0 通道。可選擇資料來自 D0+ 或 D0−。Default 為 **MDDI D0 +**。

## Result

MDDI 解碼結果
