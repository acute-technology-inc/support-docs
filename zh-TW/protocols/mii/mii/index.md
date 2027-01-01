# MII (Media Independent Interface)

## 什麼是 MII？

### 概觀

MII（Media Independent Interface）是 IEEE 802.3 定義的第一個標準介面，用來把乙太網路 MAC 控制器接到 PHY 收發器。它在 1995 年隨 Fast Ethernet（100BASE-TX）一起推出，讓 MAC 與 PHY 兩層清楚分開，硬體架構因此更有彈性。這個介面在每個方向（TX 與 RX）都使用 4 bit 寬的資料路徑，時脈各自獨立，支援 10 Mbps 與 100 Mbps。後續的 MAC-PHY 介面（RMII、GMII、RGMII）都建立在 MII 之上。

MII 規格不只定義資料介面，也定義了用來設定與監看 PHY 的管理介面（MDC/MDIO）。這個管理介面定義在 IEEE 802.3 Clause 22，現在已是所有乙太網路 PHY 變體的共通標準。MII 的並行架構實作直接、也容易除錯，代價是腳位數比後來那些減少腳位的變體多。

在 10/100 的應用上，MII 有部分已被腳位較少的 RMII 取代，但在 FPGA/ASIC 實作裡仍然常見：內部繞線不受限，而且較單純的非 DDR 時序比較好處理。由於運作方式直白，MII 也常出現在教學場合與參考設計中。

## 技術規格

### 資料介面

- **資料寬度**：每個方向 4 bit（nibble）
- **時脈頻率**：100 Mbps 為 25 MHz，10 Mbps 為 2.5 MHz
- **腳位數**：16 條資料／控制訊號（管理介面另加 2 條）
- **吞吐量**：10/100 Mbps
- **時脈**：TX_CLK 與 RX_CLK 各自獨立

### 訊號說明

**TX 訊號**（MAC 到 PHY，7 條）

- **TXD[3:0]**：傳送資料（4 bit 匯流排）
- **TX_EN**：傳送致能（訊框傳送期間為高電位）
- **TX_CLK**：傳送時脈（由 PHY 提供，25 MHz 或 2.5 MHz）
- **TX_ER**：傳送錯誤（選用，用來刻意注入錯誤）

**RX 訊號**（PHY 到 MAC，9 條）

- **RXD[3:0]**：接收資料（4 bit 匯流排）
- **RX_DV**：接收資料有效（接收到有效訊框期間為高電位）
- **RX_CLK**：接收時脈（由 PHY 提供，25 MHz 或 2.5 MHz）
- **RX_ER**：接收錯誤（表示 PHY 偵測到錯誤）
- **COL**：碰撞偵測（半雙工時使用）
- **CRS**：載波偵測（表示媒介上有活動）

**管理介面**（2 條，所有變體共用）

- **MDC**：管理資料時脈（最高 2.5 MHz，由 MAC 提供）
- **MDIO**：管理資料 I/O（雙向序列資料）

### 時序特性

**時脈規格**

- **100 Mbps 模式**：TX_CLK 與 RX_CLK 為 25 MHz
- **10 Mbps 模式**：TX_CLK 與 RX_CLK 為 2.5 MHz
- **工作週期**：典型 40-60%
- **抖動**：最大 ±5%

**資料時序**（典型值）

- **建立時間**：最少 10 ns（資料對時脈）
- **保持時間**：最少 10 ns（時脈後資料維持）
- **時脈到輸出**：典型 5-25 ns（PHY 驅動訊號時）
- **傳播延遲**：同一元件上 TX_CLK 與 RX_CLK 相差在 10 ns 內

**訊號轉態**

- 資料在各自時脈的上升緣有效
- TX_EN 界定訊框傳送的起迄
- RX_DV 表示接收到的資料有效
- 所有訊號都與各自的時脈同步

## 解碼器設定

用邏輯分析儀分析 MII 時，請照以下設定：

### 訊號接法

**最少設定**（只看資料，14 個通道）

- TXD[3:0]：4 個通道
- TX_EN、TX_CLK、TX_ER：3 個通道
- RXD[3:0]：4 個通道
- RX_DV、RX_CLK、RX_ER：3 個通道

**完整設定**（加上碰撞／載波，16 個通道）

- 再加 COL 與 CRS：2 個通道

**含管理介面**（共 18 個通道）

- 再加 MDC 與 MDIO：2 個通道

### 取樣需求

- **最低取樣率**：100 MS/s（25 MHz 時脈的 4 倍）
- **建議值**：200-250 MS/s，波形較乾淨
- **10 Mbps 時**：最低 25 MS/s，建議 50 MS/s

### 解碼器參數

- **Interface Type**：MII
- **Speed**：10 Mbps 或 100 Mbps（通常由時脈頻率自動判定）
- **Clock Edge**：上升緣（MII 的標準）
- **Frame Format**：Ethernet II（DIX）或 IEEE 802.3
- **MDIO Decoding**：有接管理訊號時啟用
- **Error Detection**：啟用 TX_ER 與 RX_ER 監看
- **FCS Validation**：啟用 CRC 檢查

### 顯示選項

- TX 與 RX 資料分開顯示並附時間戳記
- 顯示乙太網路訊框欄位（preamble、位址、type/length、payload、FCS）
- 標示 TX_EN 與 RX_DV 的作用期間
- 以 TX_ER、RX_ER 或 CRC 失敗標示錯誤
- 顯示 COL 與 CRS 事件，供半雙工分析
- 解碼 MDIO 的暫存器讀寫

### 觸發設定

- **訊框開始**：以 TX_EN 或 RX_DV 的上升緣觸發
- **特定位址**：以 TXD 或 RXD 裡的 MAC 位址樣式觸發
- **錯誤事件**：以 TX_ER 或 RX_ER 拉起觸發
- **碰撞**：以 COL 拉起觸發（半雙工除錯）
- **MDIO 活動**：以 MDC/MDIO 的起始條件觸發
- **前置觸發**：擷取觸發點前 10-20%，以便看到閒置狀態

### 分析要點

1. **確認時脈頻率**
1. 100 Mbps 模式為 25 MHz
1. 10 Mbps 模式為 2.5 MHz
1. 檢查時脈的穩定度與抖動
1. **檢查訊框結構**
1. Preamble：7 bytes 的 0x55
1. SFD（Start Frame Delimiter）：0xD5
1. 目的 MAC：6 bytes
1. 來源 MAC：6 bytes
1. Type/Length：2 bytes
1. Payload：46-1500 bytes
1. FCS（CRC-32）：4 bytes
1. **驗證時序**
1. 資料相對於時脈邊緣的建立／保持時間
1. TX_EN 與資料之間的時序
1. RX_DV 與資料之間的時序
1. 訊框間隔（IFG）：最少 96 個 bit time（100 Mbps 時為 9.6 µs）
1. **監看控制訊號**
1. 整個訊框期間 TX_EN 應維持高電位
1. 從 preamble 到 FCS 期間 RX_DV 應維持高電位
1. COL 表示半雙工下發生碰撞
1. CRS 表示偵測到載波
1. **MDIO 交易**
1. 監看 PHY 暫存器的設定
1. 檢查自動協商的結果
1. 確認連線狀態
1. 讀取 PHY 能力

## 常見問題

**時脈問題**

- **症狀**：完全沒有通訊，或資料是亂的
- **原因**：缺少 TX_CLK 或 RX_CLK、頻率不對
- **解法**：確認 PHY 已供電並完成設定，檢查石英振盪器

**時序違規**

- **症狀**：偶發錯誤、CRC 失敗
- **原因**：建立／保持時間違規、走線過長
- **解法**：改善 PCB 佈線、縮短走線、檢查訊號完整性

**訊框錯誤**

- **症狀**：RX_ER 被拉起、FCS 錯誤
- **原因**：PHY 偵測到編碼錯誤、訊號品質不佳
- **解法**：檢查線材、接頭與 PHY 設定

**半雙工碰撞**

- **症狀**：COL 經常被拉起
- **原因**：多個裝置同時傳送
- **解法**：確認兩端的雙工設定一致，考慮改用全雙工

**沒有連線**

- **症狀**：CRS 一直沒有拉起，收不到 RX 資料
- **原因**：PHY 偵測不到載波、線材問題、雙工設定不一致
- **解法**：檢查線材，用 MDIO 確認 PHY 的連線狀態，檢查自動協商

**MDIO 通訊失敗**

- **症狀**：PHY 對讀寫沒有回應
- **原因**：PHY 位址不對、MDC 頻率太高
- **解法**：確認 PHY 位址的接腳設定，降低 MDC 頻率

## 參考資料

- [IEEE 802.3-2018](https://standards.ieee.org/standard/802_3-2018.html)：Clause 22（MII 規格）
- [Fast Ethernet MII Tutorial](https://www.ieee802.org/3/tutorial/mar02/ge_phys_ser_1_0302.pdf)
- [TI Ethernet PHY Design Guide](https://www.ti.com/lit/an/snla207/snla207.pdf)
- [MII Timing Diagrams](https://www.analog.com/en/technical-articles/mii-rmii-interface-for-ethernet.html)

______________________________________________________________________

**最後更新**：2026-02-02

## 另請參閱

- [MII / RMII / RGMII / GMII — Protocol Analyzer 設定](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/mii/index.md)
