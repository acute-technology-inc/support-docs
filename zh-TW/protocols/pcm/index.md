# PCM

這種以一連串數字描述聲音的格式，往往叫做原始音檔，術語為 PCM（Pulse-code modulation，脈衝編碼調變）。像 Windows 上的 WAV、蘋果平台上的 AIFF，都屬於這種格式，通常還會在最前方加檔頭。

**Data bits**／模式／Latch Edge／Enable Pulse 與裝置不符會解碼失敗。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

PCM Decode Settings

- **通道設定:** 設定 PCM 所需通道（SCK／CS／SD）。
- **聲音參數:**
  - **Data bits:** 設定 PCM Data bit 數量（8／16／24／32）。Default 為 **16**。
  - **模式:** PCM A Mode／PCM B Mode／PCM Multi Mode。Default 為 **PCM A Mode**。
  - **聲道數量:** PCM 聲道數量（1–8 或 Unlimit）。Default 為 **2**。
  - **Latch Edge:** 參考 CLK Edge 擷取；Falling／Rising。Default 為 **Falling**。
  - **Enable Pulse:** CS 運作設定；High／Low。Default 為 **High**。
  - **Enable full scale:** Full Scale 功能。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
  - **LSB First:** Data 以 LSB first 排列。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
- **聲音還原:** 顯示、播放或儲存聲音波形。勾選時**欄位啟用（Enable）**。Default：顯示／播放／儲存皆為**未勾選**；播放長度常為 **All**。

## Result

Packet

Packet

Audio

Audio
