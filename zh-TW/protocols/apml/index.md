# APML (Advanced Platform Management Link)

APML（Advanced Platform Management Link）匯流排通訊協定由 AMD 所制定，是一種頻外（out-of-band）的電源管理與系統可靠度機制；此技術在 6 核心 Opteron 處理器平台才具備。

通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

APML Decode Settings

- **通道設定:** 設定待測物上各訊號端（CLK／Data）接在邏輯分析儀的通道編號。
- **8-bit addressing (Include R/W in Address):** 顯示 8 位元寬度位址（7 位元位址加上 1 位元 Rd／Wr）。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
- **PEC:** Packet Error Check。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
- **忽略雜訊 (Ignore Glitch):** 分析時忽略因轉態過緩所造成的雜訊。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。

## Result

APML 解碼結果
