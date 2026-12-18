# GMII (Gigabit MII)

## 什麼是 GMII？

### 概觀

GMII（Gigabit Media Independent Interface）是 MII 的 Gigabit 乙太網路延伸，1998 年在 IEEE 802.3z 標準化。GMII 把 MII 的 4 bit 資料路徑擴成 8 bit（一個 byte），最高時脈提高到 125 MHz 以支援 1000 Mbps（Gigabit）乙太網路，同時仍向下相容 10/100 Mbps。GMII 維持與 MII 相同的架構理念 —— MAC 與 PHY 分離、介面邊界清楚 —— 但吞吐量放大 10 倍。

這個介面的傳送與接收路徑各自獨立，各 8 bit 寬，兩個方向的時脈也各自獨立。Gigabit 運作時，傳送時脈（GTX_CLK）由 MAC 以 125 MHz 提供，接收時脈（RX_CLK）則由 PHY 從進來的資料回復出來。這種不對稱是必要的：Gigabit 速率下 PHY 必須從線上回復時脈。10/100 Mbps 時，GMII 退回與 MII 相容的時序，時脈為 2.5/25 MHz。

GMII 常見於 ASIC 與 FPGA 的內部連接 —— 那裡腳位不受限，而且比起 RGMII 所需的雙倍資料率（DDR）時序，單倍資料率（SDR）的時序更受青睞。晶片對晶片的外部連接大多已改用 RGMII 來省腳位，但在整合型設計的內部 MAC-PHY 介面、以及模擬／驗證環境裡，GMII 仍是標準做法。

## 技術規格

### 資料介面

- **資料寬度**：每個方向 8 bit（byte）
- **時脈頻率**：125 MHz（1000 Mbps）、25 MHz（100 Mbps）、2.5 MHz（10 Mbps）
- **腳位數**：24 條資料／控制訊號（加上管理介面 2 條，共 26 條）
- **吞吐量**：10/100/1000 Mbps
- **時脈**：GTX_CLK（TX）、TX_CLK、RX_CLK 各自獨立

### 訊號說明

**TX 訊號**（MAC 到 PHY，11 條）

- **TXD[7:0]**：傳送資料（8 bit 匯流排）
- **TX_EN**：傳送致能（訊框傳送期間為高電位）
- **TX_ER**：傳送錯誤（選用，用來刻意注入錯誤）
- **GTX_CLK**：Gigabit 傳送時脈（1000 Mbps 時由 MAC 以 125 MHz 提供）
- **TX_CLK**：傳送時脈（10/100 Mbps 模式時由 PHY 提供，2.5/25 MHz）

**RX 訊號**（PHY 到 MAC，11 條）

- **RXD[7:0]**：接收資料（8 bit 匯流排）
- **RX_DV**：接收資料有效（接收到有效訊框期間為高電位）
- **RX_ER**：接收錯誤（表示 PHY 偵測到錯誤）
- **RX_CLK**：接收時脈（由 PHY 提供，依速度為 125/25/2.5 MHz）

**控制訊號**（2 條）

- **COL**：碰撞偵測（半雙工時使用，Gigabit 下很少見）
- **CRS**：載波偵測（表示媒介上有活動）

**管理介面**（2 條，與 MII 相同）

- **MDC**：管理資料時脈（最高 2.5 MHz，由 MAC 提供）
- **MDIO**：管理資料 I/O（雙向序列資料）

### 時脈架構

**Gigabit 模式（1000 Mbps）**

- **GTX_CLK**：MAC 為 TX 路徑提供 125 MHz
- **RX_CLK**：PHY 從接收資料回復出 125 MHz
- **TX_CLK**：Gigabit 模式不使用（或由 PHY 以 125 MHz 驅動）
- **資料率**：8 bit × 125 MHz = 1000 Mbps

**Fast Ethernet 模式（100 Mbps）**

- **TX_CLK**：PHY 提供 25 MHz
- **RX_CLK**：PHY 提供 25 MHz
- **GTX_CLK**：不使用（或 MAC 停止驅動）
- **資料率**：8 bit × 25 MHz = 200 Mbps，但只用低 4 bit，實際為 4 × 25 MHz = 100 Mbps

**Ethernet 模式（10 Mbps）**

- **TX_CLK**：PHY 提供 2.5 MHz
- **RX_CLK**：PHY 提供 2.5 MHz
- **GTX_CLK**：不使用
- **資料率**：8 bit × 2.5 MHz = 20 Mbps，但只用低 4 bit，實際為 4 × 2.5 MHz = 10 Mbps

**注意**：10/100 模式下，有些實作只用 8 bit 匯流排的低 4 bit（nibble 模式），有些則用滿 8 bit 但資料打包方式不同。請查各 PHY 的資料手冊。

### 時序特性

**Gigabit 模式時序**

- **GTX_CLK**：125 MHz ±100 ppm
- **RX_CLK**：125 MHz（回復出來的，可能有抖動）
- **建立時間**：最少 2 ns（資料對時脈）
- **保持時間**：最少 2 ns（時脈後資料維持）
- **時脈到輸出**：最多 6 ns（PHY 驅動訊號時）

**10/100 模式時序**

- **時脈頻率**：2.5 MHz 或 25 MHz ±100 ppm
- **建立／保持**：典型 10 ns（比 Gigabit 寬鬆）
- **與 MII 時序相容**

### 速度協商

速度通常透過自動協商決定（IEEE 802.3 Clause 28）：

1. PHY 以 MDIO 暫存器宣告自己的能力
1. 連線兩端交換資訊
1. 選出雙方都支援的最高速度（1000/100/10 Mbps）
1. 介面依此調整時脈頻率
1. MAC 按協商結果設定

## 解碼器設定

用邏輯分析儀分析 GMII 時，請照以下設定：

### 訊號接法

**Gigabit 最少設定**（19 個通道）

- TXD[7:0]：8 個通道
- TX_EN、GTX_CLK、TX_ER：3 個通道
- RXD[7:0]：8 個通道
- RX_DV、RX_CLK、RX_ER：3 個通道

**完整設定**（22 個通道）

- 再加 COL 與 CRS：2 個通道
- 再加 TX_CLK：1 個通道（觀察 10/100 模式用）

**含管理介面**（共 24 個通道）

- 再加 MDC 與 MDIO：2 個通道

### 取樣需求

**Gigabit（125 MHz）**

- **最低取樣率**：625 MS/s（125 MHz 時脈的 5 倍）
- **建議值**：1–2 GS/s 才擷取得穩
- **注意**：需要高速探棒，並留意負載效應

**10/100 Mbps**

- **最低值**：125 MS/s
- **建議值**：250 MS/s

### 解碼器參數

- **Interface Type**：GMII
- **Speed**：1000/100/10 Mbps（由時脈頻率自動判定）
- **Clock Edge**：上升緣
- **Frame Format**：Ethernet II（DIX）或 IEEE 802.3
- **MDIO Decoding**：啟用後可監看 PHY 的設定
- **Error Detection**：啟用 TX_ER 與 RX_ER 監看
- **FCS Validation**：啟用 CRC-32 檢查

### 顯示選項

- TX 與 RX 資料分開顯示並附時間戳記
- 顯示乙太網路訊框欄位（DA、SA、Type/Length、Payload、FCS）
- 標示 TX_EN 與 RX_DV 的作用期間
- 以 TX_ER、RX_ER 或 CRC 失敗標示錯誤
- 顯示速度模式（依時脈判定 1000/100/10 Mbps）
- 解碼 MDIO 暫存器讀寫，追自動協商
- 顯示碰撞與載波偵測事件

### 觸發設定

- **訊框開始**：以 TX_EN 或 RX_DV 的上升緣觸發
- **特定位址**：以 MAC 位址樣式觸發
- **錯誤事件**：以 TX_ER 或 RX_ER 拉起觸發
- **速度切換**：以時脈頻率改變觸發（看得到的話）
- **MDIO 活動**：以自動協商的序列觸發
- **前置觸發**：擷取觸發點前 10-20%，以便看到訊框之前的閒置狀態

### 分析要點

1. **確認時脈頻率**
1. Gigabit：GTX_CLK 與 RX_CLK 為 125 MHz
1. Fast Ethernet：TX_CLK 與 RX_CLK 為 25 MHz
1. Ethernet：TX_CLK 與 RX_CLK 為 2.5 MHz
1. 實際量頻率，並檢查抖動
1. **檢查訊框結構**
1. Preamble：7 bytes 的 0x55
1. SFD：0xD5
1. 目的 MAC：6 bytes
1. 來源 MAC：6 bytes
1. Type/Length：2 bytes
1. Payload：46-1500 bytes（含 VLAN tag 時為 1518）
1. FCS：4 bytes（CRC-32）
1. **驗證時序**
1. 資料相對於時脈邊緣的建立／保持時間
1. TX_EN 與資料之間的時序（應該把整個訊框含 preamble 都包住）
1. RX_DV 與資料之間的時序
1. 訊框間隔（IFG）：96 個 bit time（Gigabit 時為 96 ns，100 Mbps 時為 960 ns）
1. **監看控制訊號**
1. 訊框傳送期間 TX_EN 應維持高電位
1. 從 preamble 到 FCS 期間 RX_DV 應維持高電位
1. Gigabit 下 COL 很少出現（半雙工不常用）
1. CRS 表示偵測到載波
1. **自動協商分析**
1. 解碼 MDIO 暫存器 0（Control）與 1（Status）
1. 檢查暫存器 4（Advertisement）與 5（Link Partner Ability）
1. 確認暫存器 9（1000BASE-T Control）有宣告 Gigabit 能力
1. 確認協商出來的速度與時脈頻率一致
1. **Gigabit 專屬檢查**
1. MAC 給的 GTX_CLK 必須是穩定的 125 MHz
1. RX_CLK 抖動可能較大（是回復出來的時脈）
1. 8 個資料位元全都會用到（不只低 4 bit）
1. 對訊號完整性的要求較高

## 常見問題

**時脈問題**

- **症狀**：接不到 Gigabit，退回 100 Mbps
- **原因**：GTX_CLK 不穩或頻率不對、RX_CLK 回復失敗
- **解法**：檢查 GTX_CLK 來源，確認 PHY 的 PLL 鎖定，檢查訊號完整性

**訊號完整性**

- **症狀**：CRC 錯誤、Gigabit 下連線偶發中斷
- **原因**：反射、串音、125 MHz 下頻寬不足
- **解法**：改善 PCB 佈線、加終端電阻、縮短走線

**速度不一致**

- **症狀**：接不上或頻繁錯誤
- **原因**：自動協商失敗或被關掉、兩端固定速度設得不一樣
- **解法**：開啟自動協商，確認 MDIO 設定，檢查 PHY 暫存器

**時序違規**

- **症狀**：偶發錯誤，Gigabit 下尤其明顯
- **原因**：建立／保持時間違規、時脈到輸出的延遲過大
- **解法**：檢查訊號完整性、縮短走線、改善佈線

**Gigabit 用半雙工**

- **症狀**：連不上或降速運作
- **原因**：Gigabit 乙太網路（1000BASE-T）必須全雙工
- **解法**：兩端都設成全雙工，不要宣告半雙工能力

**探棒負載效應**

- **症狀**：不接探棒正常，接上探棒就失敗
- **原因**：邏輯分析儀探棒的電容對 125 MHz 訊號造成負載
- **解法**：改用高阻抗的主動探棒、降低探棒負載，或改在頻寬較低的點量

## 設計考量

**什麼時候用 GMII**

**優點：**

- 單倍資料率（SDR）時序單純，比較好實作
- 沒有 DDR 時序的複雜度
- ASIC/FPGA 內部連接的標準介面
- 用邏輯分析儀比較好除錯
- 成熟、大家都熟

**缺點：**

- 腳位數高（24 條訊號）
- 腳位吃緊的板子不適合用它做晶片對晶片
- PCB 佈線較複雜
- I/O 功耗較高

**典型應用：**

- SoC 內部的 MAC-PHY 連接
- 以 FPGA 為基礎的乙太網路設計
- 教學與參考設計
- 腳位不受限的場合
- 模擬與驗證環境

**GMII 與 RGMII 的差別：**

- GMII：24 腳、SDR、125 MHz、時序較單純
- RGMII：12 腳、DDR、125 MHz、時序較複雜但腳位少
- 晶片對晶片的外部連接大多用 RGMII
- 內部連接或腳位不受限的設計大多用 GMII

## 參考資料

- [IEEE 802.3-2018](https://standards.ieee.org/standard/802_3-2018.html)：Clause 35（GMII 規格）
- [IEEE 802.3z](https://standards.ieee.org/standard/802_3z-1998.html)：光纖上的 Gigabit 乙太網路
- [IEEE 802.3ab](https://standards.ieee.org/standard/802_3ab-1999.html)：1000BASE-T（銅線上的 Gigabit）
- [Marvell GMII/RGMII Guide](https://www.marvell.com/)
- [TI Gigabit Ethernet PHY Design Guide](https://www.ti.com/lit/an/snla269/snla269.pdf)

______________________________________________________________________

**最後更新**：2026-02-02

## 另請參閱

- [MII / RMII / RGMII / GMII — Protocol Analyzer 設定](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/mii/index.md)
