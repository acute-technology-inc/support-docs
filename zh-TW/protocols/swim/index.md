# SWIM (Single Wire Interface Module)

SWIM 為 STM8 8-bit MCU 之除錯單線通訊協定。CPU 運行時，SWIM 允許對 RAM 與週邊暫存器進行非侵入式讀／寫存取以便除錯。

通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

SWIM Decode Settings

- **Swim pin:** 設定 Swim 通道。
- **Rst pin:** 設定 Reset 通道。
- **顯示格式:** 波形區顯示方式（Byte／Bit）。Default 為 **Byte**。
- **Detail Report:** 顯示更詳細解析。勾選時**欄位啟用（Enable）**。Default 為**勾選**。

## Result

一般結果：

SWIM 解碼結果

詳細結果（Detail Report）：

SWIM Detail Report
