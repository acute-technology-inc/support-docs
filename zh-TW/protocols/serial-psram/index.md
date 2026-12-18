# Serial PSRAM (Serial Pseudo Static Random Access Memory)

Serial PSRAM（串列 PSRAM）是 PSRAM（Pseudostatic RAM）的一種特別形式，使用串列介面與微處理器或其他系統通訊。PSRAM 介於動態隨機存取記憶體（DRAM）與靜態隨機存取記憶體（SRAM）之間：具 DRAM 高密度優點，操作相對接近 SRAM，並可簡化記憶體控制。

**Bus Width**／**Latch Edge**／**DQS Delay** 與裝置不符時會解錯。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

Serial PSRAM Decode Settings

- **匯流排寬度:** 設定匯流排寬度為 8 或 16；選 16 時才\*\*欄位啟用（Enable）\*\*較高位元資料／DQS 通道。Default 為 **8**。
- **Latch Edge:** 以 SDR 或 DDR 方式 latch 資料。Default 為 **SDR**。
- **DQS Delay:** 設定 DQS 延遲（單位：取樣點）。Default 為 **0**。
- **Latency:** 細部設定各命令／資料延遲（開啟參數檔編輯）。Default 按鈕**不重設**此項。

## Result

Serial PSRAM 解碼結果
