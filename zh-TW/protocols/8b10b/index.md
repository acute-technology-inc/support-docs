# 8b10b decoding

8b/10b 編碼是一種常用於高速數位通訊的編碼技術，將每 8 位元（8 bits）資料轉換為 10 位元（10 bits）的格式。這種編碼最早由 IBM 在 1980 年代發明，主要用於提升資料傳輸的可靠性與穩定性。

通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。LVDS 訊號需轉換成單端訊號或使用 LVDS 探棒。

## Decode Settings

8b/10b Decode Settings

- **通道設定:** 設定待測物上的訊號端接在邏輯分析儀的通道編號。
- **資料傳輸率 (Data Rate):** 可手動設定，或選 Auto 由軟體計算。Default 為 **Auto**；Manual 時 Data Rate Default 為 **400 Mbit/s**。
- **Invert Value:** 反轉波形。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
- **Little Endian:** 依 Little Endian 擺放資料。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
- **Sync Symbol:** 選擇作為 sync 依據的 K-code。Default 為全部勾選（K28.0–K28.7、K23.7、K27.7、K29.7、K30.7）。

## Result

8b/10b 解碼結果
