# M-PESTI (Modular-Peripheral Sideband Tunneling Interface)

M-PESTI 是 「Modular Peripheral Sideband Tunneling Interface」 的縮寫，中文名稱為「模組化周邊邊帶通道介面」。它是一個知識產權(IP)核心，主要用於在系統啟動之前，對外接周邊裝置進行早期偵測與屬性收集。

M-PESTI 支援雙向通訊，採用啟動端(Initiator)指令與目標端(Target)回應的結構。

Virtual Wire Byte 數量設錯會導致詳細解析錯誤。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

M-PESTI Decode Settings

- **通道設定:** 指定 M-PESTI 訊號通道。
- **Virtual Wire 初始設定:**
  - **Initiator to Target:** 設定 Initiator 會傳送給 Target 的 Byte 數量（不包含 Virtual Wire Command）。Default 為 **1**。
  - **Target to Initiator:** 設定 Target 回覆給 Initiator 的 Byte 數量。Default 為 **1**。
- **詳細報告:** 針對 Byte 的內容詳細解析。勾選時**欄位啟用（Enable）**。Default 為**勾選**。

## Result

M-PESTI 解碼結果

詳細報告

詳細報告
