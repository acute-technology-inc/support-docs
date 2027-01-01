# RMII (Reduced MII)

## 什麼是 RMII？

### 概觀

RMII（Reduced Media Independent Interface）是 MII 的減腳位版本，由一群半導體公司在 1998 年組成的聯盟制定，用來解決嵌入式系統日益吃緊的腳位數。RMII 把資料路徑從 4 bit 縮成 2 bit，並以單一條共用的 50 MHz 參考時脈取代分開的 TX 與 RX 時脈，腳位數因此從 MII 的 16 條降到 7 條。儘管腳位變少，RMII 仍完整支援 10/100 Mbps 的乙太網路運作，很適合對成本敏感的嵌入式應用。

RMII 的關鍵設計是那條共用的 50 MHz 參考時脈（REF_CLK）：MAC 與 PHY 的傳送與接收都用它。這個時脈通常由外部振盪器產生、再分送給兩顆晶片，部分 PHY 也能自己產生。2 bit 的資料路徑以 50 MHz 持續運作，對 Fast Ethernet 提供 100 Mbps 的吞吐量（2 bit × 50 MHz = 100 Mbps）；10 Mbps 模式則是把每個 dibit 重複 10 次來實現。

RMII 在以微控制器為核心的乙太網路設計裡非常普及，尤其是 ARM Cortex-M 這類腳位珍貴的嵌入式處理器。現在大多數乙太網路 PHY 都同時支援 MII 與 RMII，通常可用設定腳或暫存器切換。從 16 腳減到 7 腳（少了 56%），在 PCB 繞線複雜度與封裝成本上都省下不少，功能卻沒有打折。

## 技術規格

### 資料介面

- **資料寬度**：每個方向 2 bit（dibit）
- **時脈頻率**：固定 50 MHz（10 與 100 Mbps 都是）
- **腳位數**：7 條資料／控制訊號（加上管理介面 2 條，共 9 條）
- **吞吐量**：10/100 Mbps
- **時脈**：TX 與 RX 共用單一條 REF_CLK

### 訊號說明

**TX 訊號**（MAC 到 PHY，3 條）

- **TXD[1:0]**：傳送資料（2 bit 匯流排）
- **TX_EN**：傳送致能（訊框傳送期間為高電位）

**RX 訊號**（PHY 到 MAC，4 條）

- **RXD[1:0]**：接收資料（2 bit 匯流排）
- **CRS_DV**：載波偵測／接收資料有效（兩種功能合在一條）
- **RX_ER**：接收錯誤（表示 PHY 偵測到錯誤）

**時脈**（1 條，雙向）

- **REF_CLK**：50 MHz 參考時脈（通常來自外部振盪器）

**管理介面**（2 條，與 MII 相同）

- **MDC**：管理資料時脈（最高 2.5 MHz，由 MAC 提供）
- **MDIO**：管理資料 I/O（雙向序列資料）

### CRS_DV 訊號

CRS_DV 是 RMII 特有的設計，一條線多工兩種功能：

- **接收期間**：當作 RX_DV（接收資料有效）
- **沒在接收時**：當作 CRS（載波偵測）
- **邏輯**：CRS_DV = RX_DV OR CRS
- 這樣多工比 MII 少用一支腳

### 時序特性

**時脈規格**

- **頻率**：50 MHz ±50 ppm（容許範圍很窄）
- **工作週期**：50% ±5%
- **抖動**：建議小於 1 ns RMS
- **來源**：外部 50 MHz 振盪器（部分 PHY 以 25 MHz × 2 的 PLL 產生）

**資料時序**（典型值）

- **建立時間**：最少 4 ns（資料到 REF_CLK 上升緣）
- **保持時間**：最少 2 ns（REF_CLK 上升緣後資料維持）
- **時脈到輸出**：最多 14 ns（PHY 驅動 RXD、CRS_DV、RX_ER 時）
- **傳播延遲**：各條之間相差在 5 ns 內

**速度模式**

- **100 Mbps**：資料每個 REF_CLK 週期換一次（2 bit/週期 × 50 MHz = 100 Mbps）
- **10 Mbps**：每個 dibit 重複 10 次（把 100 Mbps 的時序拉長 10 倍）

### RMII 的好處

**腳位數減少**

- 7 條訊號，MII 是 16 條（少 56%）
- 可以用更小的封裝
- BOM 成本較低
- PCB 繞線較單純

**單一時脈域**

- 整個介面只有一條 50 MHz REF_CLK
- 沒有跨時脈域的問題
- 時序分析較單純
- 在 FPGA/ASIC 裡比較好實作

**省電**

- I/O 數量少，功耗較低
- 只需分送一條時脈
- 適合電池供電的裝置

**PCB 佈線上的好處**

- 要繞的線較少
- 訊號完整性比較單純
- 連接器佔用面積較小
- 接地層比較好處理

## 解碼器設定

用邏輯分析儀分析 RMII 時，請照以下設定：

### 訊號接法

**最少設定**（只看資料，7 個通道）

- TXD[1:0]：2 個通道
- TX_EN：1 個通道
- RXD[1:0]：2 個通道
- CRS_DV：1 個通道
- RX_ER：1 個通道

**含時脈**（8 個通道，建議）

- 再加 REF_CLK：1 個通道

**含管理介面**（共 10 個通道）

- 再加 MDC 與 MDIO：2 個通道

### 取樣需求

- **最低取樣率**：250 MS/s（50 MHz 時脈的 5 倍）
- **建議值**：500 MS/s 到 1 GS/s，波形較乾淨
- **必要條件**：一定要接 REF_CLK 才能正確解碼

### 解碼器參數

- **Interface Type**：RMII
- **Reference Clock**：50 MHz
- **Speed**：由 dibit 的重複次數自動判定（10 或 100 Mbps）
- **Clock Edge**：上升緣（RMII 的標準）
- **Frame Format**：Ethernet II（DIX）或 IEEE 802.3
- **CRS_DV Decoding**：啟用後會把 RX_DV 與 CRS 兩種功能分開
- **Error Detection**：啟用 RX_ER 監看
- **FCS Validation**：啟用 CRC 檢查

### 顯示選項

- TX 與 RX 資料分開顯示並附時間戳記
- 顯示乙太網路訊框欄位
- 標示 TX_EN 與 CRS_DV 的作用期間
- 以 RX_ER 或 CRC 失敗標示錯誤
- 顯示 CRS_DV 的解讀結果（RX_DV 或 CRS）
- 解碼 MDIO 的暫存器讀寫
- 顯示速度模式（10 或 100 Mbps）

### 觸發設定

- **訊框開始**：以 TX_EN 或 CRS_DV 的上升緣觸發
- **特定位址**：以 TXD 或 RXD 裡的 MAC 位址樣式觸發
- **錯誤事件**：以 RX_ER 拉起觸發
- **MDIO 活動**：以 MDC/MDIO 的起始條件觸發
- **時脈參考**：分析儀支援的話，把 REF_CLK 當外部時脈輸入

### 分析要點

1. **確認 REF_CLK**
1. 必須恰好是 50 MHz（±50 ppm）
1. 檢查工作週期（50% ±5%）
1. 量抖動（應小於 1 ns RMS）
1. 確認每顆晶片收到的時脈都乾淨
1. **判斷速度模式**
1. 100 Mbps：資料每個 REF_CLK 週期換一次
1. 10 Mbps：每個 dibit 重複 10 次
1. 從 RXD/TXD 的重複樣式看得出來
1. **解讀 CRS_DV**
1. 接收訊框期間：CRS_DV = RX_DV
1. 訊框之間：CRS_DV = CRS
1. 應在 preamble 第一個位元就拉起
1. 一路維持高電位到 FCS
1. **檢查訊框結構**
1. Preamble 的 nibble：0x5、0x5、0x5…（切成 2 bit 是 01、01、01…）
1. SFD 的 nibble：0x5、0xD
1. 之後是一般的乙太網路訊框結構
1. **驗證時序**
1. 資料相對於 REF_CLK 上升緣的建立／保持時間
1. TX_EN 與資料之間的時序
1. CRS_DV 與資料之間的時序
1. 訊框間隔（IFG）：最少 96 個 bit time（100 Mbps 時為 19.2 µs）
1. **常見的波形樣貌**
1. 100 Mbps：資料每個時脈都在變
1. 10 Mbps：資料看起來被「拉長」，有重複
1. 閒置：CRS_DV 為低電位，TXD 與 RXD 可能是未定義值

## 常見問題

**REF_CLK 的問題**

- **症狀**：完全沒有通訊，PHY 沒在動
- **原因**：缺少 REF_CLK 或頻率不對
- **解法**：確認 50 MHz 振盪器在跑，檢查 PHY 的 REF_CLK 輸入

**時脈容許範圍**

- **症狀**：偶發錯誤、掉訊框
- **原因**：REF_CLK 頻率超出 ±50 ppm
- **解法**：用石英振盪器（不要用陶瓷振盪子），確認頻率精度

**時序違規**

- **症狀**：偶發 CRC 錯誤
- **原因**：建立／保持時間違規、走線過長或偏差過大
- **解法**：縮短走線、讓各條等長、改善訊號完整性

**速度模式搞混**

- **症狀**：10 Mbps 不正常
- **原因**：MAC 沒有把 dibit 重複 10 次
- **解法**：確認 MAC 的實作，檢查 PHY 的速度設定

**誤讀 CRS_DV**

- **症狀**：誤判有載波，或漏掉訊框
- **原因**：沒搞懂 CRS_DV 是多工的
- **解法**：解碼器要能分開訊框期間的 RX_DV 與訊框之間的 CRS

**PHY 模式選錯**

- **症狀**：介面完全不動
- **原因**：PHY 還在 MII 模式，不是 RMII
- **解法**：檢查 PHY 的設定腳或暫存器，確認已啟用 RMII

**電源順序**

- **症狀**：有 REF_CLK 但沒有通訊
- **原因**：PHY 在 REF_CLK 穩定之前就上電了
- **解法**：先讓 REF_CLK 穩定，再給 PHY 上電或解除重置

## 設計考量

**REF_CLK 要從哪來**

1. **外部振盪器**（最常見）
1. 專用的 50 MHz 石英振盪器
1. 分送給 MAC 與 PHY
1. 時脈品質與穩定度最好
1. 多一個零件成本
1. **由 PHY 產生**（部分 PHY 支援）
1. PHY 用 25 MHz 石英振盪器產生 50 MHz
1. 把 REF_CLK 輸出給 MAC
1. 外部零件較少
1. 要先確認 PHY 支援這個模式
1. **由 MAC 產生**（少見）
1. MAC 產生 50 MHz
1. 把 REF_CLK 輸出給 PHY
1. 這種做法不常見
1. 要先確認 MAC 有這個能力

**PCB 佈線準則**

- REF_CLK 走線要短而直接
- 資料走線長度差異控制在 1 inch 以內
- 做阻抗控制（單端典型 50Ω）
- 遠離雜訊源
- 用完整的接地層
- 沒用到的輸入依資料手冊處理

## 參考資料

- [RMII Specification v1.2](http://ebook.pldworld.com/_eBook/-Telecommunications,Networks-/TCPIP/RMII/rmii_rev12.pdf)：RMII Consortium
- [IEEE 802.3-2018](https://standards.ieee.org/standard/802_3-2018.html)：乙太網路標準
- [Microchip AN1120](https://ww1.microchip.com/downloads/en/Appnotes/00001120a.pdf)：RMII 設計指南
- [TI Ethernet Interface Selection Guide](https://www.ti.com/lit/an/snla207/snla207.pdf)

______________________________________________________________________

**最後更新**：2026-02-02

## 另請參閱

- [MII / RMII / RGMII / GMII — Protocol Analyzer 設定](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/mii/index.md)
