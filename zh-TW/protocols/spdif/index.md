# S/PDIF (Sony/Philips Digital Interconnect Format)

S/PDIF（Sony/Philips Digital Interconnect Format）為數位音效傳輸介面，可經電線或光纖傳輸；規格源自 AES/EBU，並簡化以適用較低成本硬體。

Bit Rate／Frame 數／同位／資料格式設錯會影響解碼或播放。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

S/PDIF Decode Settings

- **通道設定:** 設定 S/PDIF 訊號通道。
- **自動偵測 Bit Rate:** 自動偵測訊號來源位元率（約 384 kb/s–12.288 Mb/s）。勾選時**欄位啟用（Enable）**；未勾選時改選內建項目。Default 為**勾選**。
- **Frame 數量:** 每個 Block 的 Frame 數，用於判定 Sub frame 順序並解出 User bit／Channel status bit。Default 為 **192**。
- **位元方向 (Aux. Data):** LSB first 或 MSB first。Default 為 **LSB first**。
- **位元方向 (Audio Data):** LSB first 或 MSB first。Default 為 **LSB first**。
- **資料格式:** 16／20／24 bits。Default 為 **16**。
- **同位檢查:** Even／Odd／Non parity。Default 為 **Even parity**。
- **錄音播放:** 分析後播放收集的 Sub frame。勾選時**欄位啟用（Enable）**。Default 為**勾選**。
- **畫出聲音波形:** 於波形區繪製聲音波形。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。

## Result

S/PDIF 解碼結果

含波形繪製：

S/PDIF 含聲音波形
