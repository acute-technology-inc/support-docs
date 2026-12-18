# M-Bus (Meter-Bus)

M-Bus（Meter-Bus）用於遠端讀取熱量表，亦可用於其他能源測量表。

**Baud Rate**／極性或同位設錯會解碼失敗；建議先用 **Auto Detect**。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

M-Bus Decode Settings

- **Channel:**
  - **Master:** Master 訊號通道與極性（Auto／Idle High／Idle Low）**Idle High**。
  - **Slave:** 總線另有 Slave 時可勾選並設定通道與極性。勾選時**欄位啟用（Enable）\*\***未勾選**（通道與極性**欄位停用（Disable）**）；啟用時極性**Idle Low\*\*。
- **Baud Rate:**
  - **Auto Detect:** 自動偵測鮑率；勾選時**欄位啟用（Enable）** Baud Rate 列表**欄位停用（Disable）**。Default 為**勾選**。
  - **Baud Rate:** 手動鮑率。Default 為 **9600**。
- **Detail:**
  - **Parity:** None／Odd／Even。Default 為 **None**。
  - **MSB First:** 以 MSB first 顯示。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
  - **Adv. Report:** 進階報告。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。

## Result

M-Bus 解碼結果
