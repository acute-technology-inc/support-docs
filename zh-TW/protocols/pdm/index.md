# PDM (Pulse-Density Modulation)

PDM（Pulse Density Modulation）是一種數位訊號調變技術，主要應用在聲音的數位化與傳輸。

單雙聲道、取樣率或 Decimation 設錯會使還原音訊失真。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

PDM Decode Settings

- **參數設定:** 設定 Clk、Data 通道。
- **詳細設定:**
  - **Mono & Stereo:** 單聲道／雙聲道；可調整不同截取資料模式。Default 為 **Mono**（Latch 常為 Rising；Stereo Latch 常為**欄位停用（Disable）**）。
  - **PDM Sample Rate:** PDM CLK 速度。可勾選自動偵測取樣率。Default：自動偵測為**勾選**；手動值常為 **4800**。
  - **Decimation Parameter:** 計算倍率（x16–x2048）。與 Audio Frequency 互斥。Default 為選取 Decimation，索引常為 **x64**。
  - **Audio Frequency:** 聲音檔取樣率（kHz）。選取時**欄位啟用（Enable）**數值；Default 為**未選取**（數值常為 **192** kHz）。
- **聲音設定:**
  - **播放:** 勾選時**欄位啟用（Enable）**播放；長度可選 3 Sec／5 Sec／All。Default：播放為**勾選**，長度為 **3 Sec**。
  - **顯示波形:** 勾選時**欄位啟用（Enable）**；繪製採用 Full Scale 或 Original。Default：顯示波形為**未勾選**；繪製為 **Original**。
  - **Save as WAV:** 儲存為 WAV。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。

## Result

一般模式下的報告顯示

一般模式下的報告顯示

Wav 模式下的報告顯示

Wav 模式下的報告顯示
