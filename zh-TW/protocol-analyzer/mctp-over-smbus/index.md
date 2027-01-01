# MCTP over SMBus/I2C (MCTP over SMBus/I2C)

MCTP over SMBus/I²C 協定分析設定。SMBus 與 I²C 共用同一條匯流排與同一組 MCTP 綁定，因此由同一個協定分析模式涵蓋。通道區域的產品差異請見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/settings/index.md)。

## Supported Models

### TravelBus

TB3000 全系列都支援

### LA3000/LA4000

LA3000/LA4000 全系列都支援

### TravelLogic

TL3000 僅於 B 系列支援, TL4000 全系列都支援

### BusFinder

BF6000 僅於 B 系列支援, BF7000 全系列都支援

### MSO2000/3000

MSO1000/MSO2000 全系列都支援

## Settings

MCTP over SMBus/I2C Protocol Analyzer 設定(TravelLogic 系列)

- **設定:**

  - **Decode Address:** 設定哪些匯流排位址視為 MCTP 端點。點 **Address Configuration** 新增/移除。清單為空時，解碼器使用 MCTP 規範預設位址。
    - **Address Configuration:** 以 **+ Add**/**Remove** 設定 **Address** 與 **Type**。Type 含 **Static I2C**(不做 MCTP 解碼)、**MCTP (I3C)**、**MCTP (I2C)**。新增列 Default Type 為 **MCTP (I3C)**。
  - **SPDM Startup Setting:** 在演算法協商完成前，用來解析 SPDM 內容的 Signature/Hash/Ext 備用長度；設錯可能使早期 SPDM 訊息解析錯位。
    - **Signature (S):** Signature 欄位長度(0~512 bytes)。Default 為 **256**。
    - **HashCnt (H):** Hash 計數(1~15)。Default 為 **2**。
    - **Ext-AsymCnt (A):** Ext-Asym 計數(0~15)。Default 為 **1**。
    - **Ext-HashCnt (E):** Ext-Hash 計數(0~15)。Default 為 **1**。 在 **Decode Address → Address Configuration** 開啟此視窗，設定哪些匯流排位址要當成 MCTP 端點解碼:

- **+ Add/Remove**: 新增或移除位址列。清單為空時，解碼器使用 MCTP 規範預設位址。

- **Address**: 該列的匯流排位址。

- **Type**: **Static I2C**(不做 MCTP 解碼)、**MCTP (I3C)**、**MCTP (I2C)**。新增列 Default Type 為 **MCTP (I3C)**。

MCTP: Address Configuration
