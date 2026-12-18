# MCTP over SMBus/I2C (MCTP over SMBus/I2C)

MCTP over SMBus/I²C 协议分析设置。SMBus 与 I²C 共用同一条总线与同一组 MCTP 绑定，因此由同一个协议分析模式覆盖。通道区域的产品差异请见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/settings/index.md)。

## Supported Models

### TravelBus

TB3000 全系列都支持

### LA3000/LA4000

LA3000/LA4000 全系列都支持

### TravelLogic

TL3000 仅于 B 系列支持, TL4000 全系列都支持

### BusFinder

BF6000 仅于 B 系列支持, BF7000 全系列都支持

### MSO2000/3000

MSO1000/MSO2000 全系列都支持

## Settings

MCTP over SMBus/I2C Protocol Analyzer 设置(TravelLogic 系列)

- **设定:**

  - **Decode Address:** 设定哪些总线位址视为 MCTP 端点。点 **Address Configuration** 新增/移除。清单为空时，解码器使用 MCTP 规范默认位址。
    - **Address Configuration:** 以 **+ Add**/**Remove** 设定 **Address** 与 **Type**。Type 含 **Static I2C**(不做 MCTP 解码)、**MCTP (I3C)**、**MCTP (I2C)**。新增列 Default Type 为 **MCTP (I3C)**。
  - **SPDM Startup Setting:** 在演算法协商完成前，用来解析 SPDM 内容的 Signature/Hash/Ext 备用长度；设错可能使早期 SPDM 讯息解析错位。
    - **Signature (S):** Signature 栏位长度(0~512 bytes)。Default 为 **256**。
    - **HashCnt (H):** Hash 计数(1~15)。Default 为 **2**。
    - **Ext-AsymCnt (A):** Ext-Asym 计数(0~15)。Default 为 **1**。
    - **Ext-HashCnt (E):** Ext-Hash 计数(0~15)。Default 为 **1**。 在 **Decode Address → Address Configuration** 开启此窗口，设定哪些总线位址要当成 MCTP 端点解码:

- **+ Add/Remove**: 新增或移除位址列。清单为空时，解码器使用 MCTP 规范默认位址。

- **Address**: 该列的总线位址。

- **Type**: **Static I2C**(不做 MCTP 解码)、**MCTP (I3C)**、**MCTP (I2C)**。新增列 Default Type 为 **MCTP (I3C)**。

MCTP: Address Configuration
