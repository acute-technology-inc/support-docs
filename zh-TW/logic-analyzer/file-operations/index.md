# 檔案操作

從各種來源開啟、儲存及匯入波形檔。

## 基本檔案操作

### 開啟檔案

從磁碟載入先前儲存的波形檔。

支援格式：

- TravelLogic 波形檔 (\*.TLW)
- 邏輯分析儀波形檔 (\*.LAW)

### 儲存檔案

以現有檔名將目前擷取結果儲存至磁碟。

### 另存新檔

以新檔名儲存，並可選擇指定儲存範圍。

**主要格式：**

- **TravelLogic 檔案 (\*.TLW)** — 原生格式，保留所有設定

**其他格式：** 若要匯出為其他格式，請參閱 [匯出資料](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/export-data/index.md)。

### 全部儲存

一次將所有開啟的邏輯分析儀與協定分析儀視窗儲存至檔案。

**使用情境：** 在一次操作中快速儲存來自不同視窗的多筆擷取結果。

______________________________________________________________________

## 匯入資料

### 匯入 CSV

將以文字格式儲存的數位或類比資料轉換為 TLW 格式，以便檢視與分析。

**位置：** 工具列 → 檔案（File）→ 匯入 CSV（Import CSV）

**需求：** 必須連接硬體裝置。

**支援格式：**

#### 1. Agilent LA Module CSV 文字檔

從 Agilent LA 軟體匯出 Module CSV 文字檔格式。

**從 Agilent 軟體匯出：**

- 開啟 .Ala 檔
- 工具列 → 檔案（File）→ 匯出（Export...）
- 選擇 Module CSV Text File 格式

#### 2. Tektronix TLA 資料交換格式

從 TLA 軟體匯出 Data Exchange Format。

**從 TLA 軟體匯出：**

- 按一下 檔案（File）→ 匯出資料（Export Data...）
- 選擇 TLA Data Exchange Format

#### 3. LA 文字檔

匯入可自訂格式設定的通用文字檔。

**需設定的項目：**

- 分隔字元
- 資料起始列（用作通道標籤名稱）
- 時間欄位格式

#### 4. DSO 文字檔

從支援的裝置匯入示波器波形資料。

**支援裝置：**

- BF6264B、BF7000 系列、BF7264 Pro
- LA3068B、LA3134B、LA4068B、LA4136B
- TL3134B、TL3234B+、TL4131B、TL4234B

**功能：**

- 可選擇多個檔案匯入
- 可為各檔案設定個別資料處理模式
- 從前 10 列自動偵測取樣率／間隔與觸發位置

**單位指定：**

必須指定電壓量測的基本單位：

**以 mV 為例（預設）：**

- 資料值：1357
- 解讀為：1.357V

**以 μV 為例：**

- 資料值：135790
- 解讀為：0.13579V

**差動訊號模式：**

- 正負通道設定必須一致
- 正負通道數量必須相等

#### 5. 自訂格式

依所需格式排列資料，以匯入其他邏輯分析儀的波形。

______________________________________________________________________

## 檔案格式參考

### 支援的檔案格式

**開啟：**

- \*.TLW（TravelLogic Waveform）：原生格式，保留完整設定
- \*.LAW（Logic Analyzer Waveform）：舊版格式

**儲存：**

- \*.TLW（TravelLogic Waveform）：建議格式

**匯入：**

- Agilent LA Module CSV
- Tektronix TLA Data Exchange Format
- 通用 LA 文字檔
- DSO 文字檔
- 自訂格式檔案

**匯出：** 關於 VCD、MATLAB、二進位及其他匯出格式，請參閱 [匯出資料](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/export-data/index.md)。

______________________________________________________________________

## 提示與最佳實務

### 整理檔案

- 使用含日期的描述性檔名（例如 `i2c_sensor_2026-03-10.tlw`）
- 儲存參考波形以便比對
- 使用 .TLW 格式保留解碼設定與波形

### 從其他分析儀匯入

- 確認取樣率與時基相容性
- 匯入前驗證通道對應
- 先以小型檔案測試以確認格式
- 匯入 CSV 時必須連接硬體裝置

### 檔案相容性

- .TLW 檔案保留所有設定與解碼配置
- 使用「全部儲存」可快速備份多個開啟視窗
- 可開啟舊版 .LAW 檔案，但建議另存為 .TLW

______________________________________________________________________

## 相關主題

- [匯出資料](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/export-data/index.md)：將波形與報告匯出為多種格式
- [偏好設定](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/preferences/index.md)：設定工作目錄與自動儲存行為
- [瀏覽波形資料](https://acute-technology-inc.github.io/support-docs/zh-TW/logic-analyzer/navigate-data/index.md)：儲存與還原通道標籤配置
