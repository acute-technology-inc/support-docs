# Modbus (Modbus)

Modbus 協定分析設定。**Frame gap timeout** 僅在半雙工(Tx 與 Rx 同一通道)或 RS485 Two-Wire 等條件下欄位啟用(Enable)。通道區域的產品差異請見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/settings/index.md)。

## Supported Models

### TravelBus

TB1000/TB2000/TB3000 僅於 B 系列支援

### LA3000/LA4000

LA3000/LA4000 僅於 B 系列支援

### TravelLogic

TL3000/TL4000 僅於 B 系列支援

### BusFinder

BF6000 僅於 B 系列支援, BF7000 全系列都支援

### Protocol Exerciser

PX2816B 支援

### MSO2000/3000

| MSO2008E | MSO2116E | MSO2116B | MSO2216B | MSO2216B+ | MSO2416B+ |
| -------- | -------- | -------- | -------- | --------- | --------- |
|          |          | ●        | ●        | ●         | ●         |

| MSO2216M+ | MSO2116E+ | MSO2116B+ |
| --------- | --------- | --------- |
| ●         |           | ●         |

MSO3000 全系列都支援

### TravelScope 3000

TS3000 全系列都支援

## Settings

Modbus Protocol Analyzer 設定(TravelLogic 系列)

- **設定:**
  - **Baud Rate:** 鮑率(單位 bps)。設錯會整段解碼錯亂；可從清單選擇，部分畫面另有波形輔助偵測鮑率。Default 為 **9600**。
  - **模式:** Modbus 訊框格式。**RTU**(二進位 + CRC)/**RTU N-8-1**(RTU 且字元為 8 資料位、None 同位、1 停止位)/**ASCII**(ASCII 十六進位 + LRC)。設錯會無法對齊訊框界。Default 為 **RTU**。
  - **Polarity:** Idle 時的電壓準位。**Idle High** 為常見的設定；**Idle Low** 用於反相訊號。設錯會把 Start/Stop 判反。Default 為 **Idle High**。
  - **Data Bits:** 每個字元的資料位數(4~16)。Default 為 **8**。
  - **Parity:** 同位檢查(None/Odd/Even)。設錯可能出現同位錯誤或錯字。Default 為 **None**。
  - **Frame gap timeout:** 若訊框間隔 > [n] ms 則回到 TX 狀態(半雙工方向控制)。僅在 **Tx 與 Rx 同一通道**，或 RS485 機種選 **Two-Wire** 時欄位啟用(Enable)；否則欄位停用(Disable)。RS485 另可選 **Two-Wire**/**Four-Wire**(Default **Two-Wire**)。Default 為 **1000** ms。
