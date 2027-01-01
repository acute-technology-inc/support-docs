# PS/2 (Personal System/2)

PS/2 是一種雙向同步串列通訊協定，應用在鍵盤或滑鼠與 PC 之間的通訊。由 IBM 開發，六支接腳分別為 Clock（時脈）、Data（資料）、+5 V（電源）、Ground（接地）以及兩支空腳。通訊兩端透過 Clock 與 Data 交換資料。

裝置類型或 Scan Code／滑鼠類別選錯會使報告解讀不符。通道前綴差異見 [Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/settings/index.md)。

## Decode Settings

PS/2 Decode Settings

- **通道設定:** 設定 Clock 與 Data 通道。
- **輸出 Matlab 檔案:** 將分析資料輸出為 MATLAB 檔案格式（如 Time／Description／Data；DH = Device to Host，HD = Host to Device）。檔案（PS2_Matlab.m）儲存於工作目錄。勾選時**欄位啟用（Enable）**。Default 為**未勾選**。
- **裝置:**
  - **鍵盤:** 指定當前裝置為 PS/2 鍵盤。
  - **滑鼠:** 指定當前裝置為 PS/2 滑鼠。
  - **其他（僅顯示 Raw Data）:** 其他 PS/2 裝置；此模式僅顯示 Raw Data。Default 為選取此模式。
- **初始設定:**
  - **Scan Code:** 設定 PS/2 鍵盤的 Scan Code（Set 1／2／3）。Default 為 **Set 2**。
  - **滑鼠類別:** 設定 PS/2 滑鼠類別（Standard／Scroll Wheel／Five Button）。Default 為 **Standard PS/2 Mouse**。

## Result

鍵盤

鍵盤

滑鼠

滑鼠

其他（僅顯示 Raw Data）

其他（僅顯示 Raw Data）
