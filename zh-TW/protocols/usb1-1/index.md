# USB 1.1 (Universal Serial Bus)

USB（Universal Serial Bus，萬用串列匯流排）由 Intel、微軟、國家半導體、康柏、北方電訊、NEC、AT&T 等推動（約 1994 起）；1.1（1998）約 12 Mbps，2.0（2000）可達 480 Mbps。協議以兩條**差動**訊號 **D+**／**D-** 作為裝置與主機溝通。

速度（Low／Full／Auto）或描述元解碼選項設錯會影響報告。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

Protocol Trigger 說明：[USB 1.1 Trigger](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/usb1-1/index.md)

## Decode Settings

USB 1.1 Decode Settings

- **D+:** USB 1.1 資料傳輸之 D+。
- **D-:** USB 1.1 資料傳輸之 D-。
- **USB 1.1 參數設定:** 設定為 Low-Speed／Full-Speed，或 **Auto**；並可選擇是否解碼 USB 標準請求與描述元。Default 速度為 **Auto**；解碼描述元 Default 為**未勾選**。
- **標示 PID:** 依所選 PID 種類在報告以特別顏色標註。Default 為索引 **0**。
- **顯示資料方式:** 報告資料欄 8／16。Default 為索引 **0**（8 欄）。
- **過濾 PID:** 可不顯示特定 PID。Default 各過濾項為**未勾選**。
- **波形中顯示刻度:** 在波形顯示刻度。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。

## Result

USB 1.1 解碼結果
