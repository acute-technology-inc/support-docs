# HTSensor (Humidity & Temperature sensor)

HTSensor 是一種專門用於測量和監控環境條件的感測器。它通常可以測量與環境相關的參數，如溫度和濕度，並提供相應的數據給系統或設備進行處理或控制。這種感測器廣泛應用於各種設備和系統中，例如智能家居、自動化系統、氣候控制系統、醫療裝置等。

**Model** 或時序參數與實際晶片不符時會解碼失敗。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

HTSensor Decode Settings

- **Data:** 設定待測物上訊號端接在邏輯分析儀的通道編號。
- **晶片設定:** 設定支援的晶片型號，或是使用者自定義晶片參數細節。
  - **Model:** 晶片型號（AM2120／AM2320／CHTA30／DHT11／Custom）。Default 為 **AM2120**。選 **Custom** 時時序與 Calculate Type**欄位啟用（Enable）**；其他型號時相關欄位\*\*欄位停用（Disable）\*\*並載入該型號參數。
  - **Display:** 溫度顯示單位。Default 為 **Celsius**。
  - **Tolerance:** 容許誤差百分比。Default 為 **0%**。
  - **Calculate Type:** 溫濕度計算方式。Default 隨 Model 載入（AM2120 為 **(High Low) / 10**）。

## Result

HTSensor 解碼結果
