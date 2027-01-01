# CAN 2.0B/FD (Controller Area Network)

CAN 2.0B/FD 協定分析設定。通道區域的產品差異請見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/settings/index.md)。

## Supported Models

### TravelBus

TB1000/TB2000/TB3000 僅於 B 系列支援

### LA3000/LA4000

LA3000 僅於 B/Plus 系列支援, LA4000 全系列都支援

### TravelLogic

TL3000 僅於 B 系列支援, TL4000 全系列都支援

### BusFinder

BF6000 僅於 B 系列支援, BF7000 全系列都支援

### Protocol Exerciser

PX2816B 支援

### MSO2000/3000

MSO1000/MSO2000 16 通道機種支援, MSO3000 全系列都支援

### TravelScope 3000

TS3000 全系列都支援

## Settings

CAN 2.0B/FD Protocol Analyzer 設定(TravelLogic 系列)

- **設定:**
  - **Data Rate:** CAN 仲裁階段(Arbitration phase)位元率，單位 Kbps。設錯會整段解碼錯亂。Default 為 **500** Kbps。
  - **CAN FD:** 啟用 CAN FD 解碼。勾選後可設定 **ISO-CRC**/**Non ISO-CRC**、**Data phase**(Kbps；500~10000)、**Sample Point**(70%~80%)。未勾選時這些子欄位**欄位停用(Disable)**。Default 為**未勾選**；啟用時 Default 為 **ISO-CRC**、Data phase **1000** Kbps、Sample Point **80%**。
    - **ISO-CRC:** 依 **ISO 11898-1** CAN FD(CRC 前含 stuff-bit count)。現行裝置多為此規格。
    - **Non ISO-CRC:** 早期 Bosch CAN FD 1.0(無 stuff-bit count)。與 ISO-CRC **不相容**，同一匯流排不可混用。
