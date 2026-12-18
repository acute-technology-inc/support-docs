# HDLC (High-Level Data Link Control)

HDLC（High-Level Data Link Control）用於 Data Link Layer，也是 Cisco 設備Default 使用的封裝協定。

**Mode**／**Baud Rate** 或 **Parity** 設錯會解碼失敗。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

HDLC Decode Settings

- **Data:** 指定 HDLC 訊號通道。
- **Option:**
  - **Mode:** 選擇解碼方式（NRZI-0／NRZI-1／UART N-8-1／NRZ-Space／IEEE 802.3）。Default 為 **NRZI-0**。
  - **Parity:** 設定 Parity（Low／High）。Default 為 **Low**。
  - **Baud Rate:** 設定 Baud Rate。Default 為 **9600**。
  - **Address Bits:** Address Bits 長度（8／16）。Default 為 **8**。
  - **Control Bits:** Control Bits 長度（8／16）。Default 為 **8**。
  - **FCS Bits:** FCS（Frame Check Sequence）Bits 長度（16／32）。Default 為 **16**。
  - **Order:** 位元傳輸順序（LSB／MSB）。Default 為 **LSB**。

## Result

HDLC 解碼結果
