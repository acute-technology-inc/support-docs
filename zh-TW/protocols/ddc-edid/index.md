# EDID (Extended Display Identification Data)

EDID（Extended Display Identification Data）以 I2C 為基礎，經 DDC 線傳輸顯示器識別資訊；HDMI、DVI、VGA 等介面皆支援此協定。

**Address Mode** 或 **SCL**／**SDA** 設錯會解碼失敗。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

EDID Decode Settings

- **SCL:** 指定 I2C 時脈（SCL）通道。
- **SDA:** 指定 I2C 資料（SDA）通道。
- **Address Mode:**
  - **7-Bit Addressing:** 顯示 7-bit 位址。
  - **8-Bit Addressing (Include R/W in address):** 將 R／W 併入位址，以 8-bit 顯示。Default 為選取此模式。
- **Ignore glitch:** 忽略因緩慢轉態產生的突波。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
- **Statistics Mode:** 依暫存器位址順序彙整所有資料訊框至報告。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。

## Result

EDID 解碼結果
