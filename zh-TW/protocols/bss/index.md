# BSS (Bit Synchronous Single-wire)

Bit Synchronous Single-wire interface（BSS）同步單線介面，可直接連結車載引擎控制單元（ECU）。BSS 的目的是即時控制主要電氣參數，例如電壓調節與負載反應時間。

通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

BSS Decode Settings

- **通道設定:** 設定 BSS 訊號通道。
- **詳細報告 (Detail Report):** 針對 Byte 內容詳細解析。勾選時**欄位啟用（Enable）**。Default 為**勾選**。
- **初始設定 (Startup Setting):** Time Scale Select Bit 數值（0／1）。Default 為 **0**（Scale_3s）。
- **ChipSet:** 要解析的 Chipset。Default 為 **ST L9910**。

## Result

BSS 解碼結果

詳細報告：

BSS 詳細報告
