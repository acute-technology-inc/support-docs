# I2S (Inter-Integrated Circuit Sound)

I2S（Inter-Integrated Circuit Sound）為 Philips 制定的數位音訊介面，以 **SCK**（時脈）、**WS**（字元選擇）、**SD**（資料）三線傳輸左右聲道；資料寬度最大 32 bits。

**Mode**／**Data Bits** 與裝置不符時解碼錯位。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

Protocol Trigger 說明：[I2S Trigger](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/i2s/index.md)

## Decode Settings

I2S Decode Settings

- **Channel:** 指定 SCK／WS／SD 通道。
- **Data Bits:** 1–32。Default 為 **16**。
- **Mode:** I2S Justified／MSB Justified／LSB Justified／PCM／TDM。Default 為 **I2S Justified**。
- **Report columns:** 報告欄數。Default 為索引 **0**。
- **聲音還原:**
  - **畫出聲音波形:** 波形區繪製音訊波形。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
  - **聲音回放:** 分析後播放。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
  - **儲存聲音波形 (.WAV):** 存成 WAV。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
  - **對齊常用取樣率:** 對齊 44.1 kHz／48 kHz 等。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
  - **Enable meet full scale:** 補齊至 8 的倍數位元寬。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
- **TDM:** Channel size／Length／Word Length Default 皆為 **16**；Channel offset Default **0**；Latch Default 索引 **0**。

TDM 參數說明

## Result

I2S 解碼結果
