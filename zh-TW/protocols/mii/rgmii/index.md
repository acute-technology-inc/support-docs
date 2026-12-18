# RGMII (Reduced Gigabit MII)

## 什麼是 RGMII？

### 概觀

RGMII（Reduced Gigabit Media Independent Interface）是 GMII 的減腳位版本，由 HP、Intel、Marvell 等公司在 2000 年前後制定，目的是用更少的腳位提供 Gigabit 乙太網路連接。RGMII 把 8 bit 的單倍資料率（SDR）改成 4 bit 的雙倍資料率（DDR），腳位數因此從 GMII 的 24 條降到 12 條。因為時脈的上升緣與下降緣都會取樣，RGMII 在腳位砍半的同時，仍達到與 GMII 相同的 1000 Mbps 吞吐量，也因此成為晶片對晶片外接 Gigabit 乙太網路的事實標準。

RGMII 規格有 1.3 與 2.0 兩版，主要差別在延遲的處理方式。RGMII v1.3 要求時脈與資料之間有固定的 2 ns 延遲，以確保 DDR 速率下的建立與保持時間足夠。RGMII v2.0 把這個延遲改成選用且可設定，可以做在 MAC、做在 PHY、兩邊都做，或完全不做。這樣的彈性能配合不同的 PCB 佈線狀況、也讓時序更好最佳化，代價是設定變複雜 —— MAC 與 PHY 兩邊必須設得一致。

RGMII 已是嵌入式系統最常用的 Gigabit 乙太網路介面，從 Raspberry Pi、車用 ECU 到企業網路設備都看得到。相較 GMII 少一半的腳位，在封裝尺寸與 PCB 繞線複雜度上省下不少，但要付出的代價是 DDR 時序較難處理，而且 125 MHz 下訊號完整性可能出狀況。

## 技術規格

### 資料介面

- **資料寬度**：每個方向 4 bit（DDR 訊號）
- **時脈頻率**：1000 Mbps 為 125 MHz，100 Mbps 為 25 MHz，10 Mbps 為 2.5 MHz
- **腳位數**：12 條資料／控制訊號（加上管理介面 2 條，共 14 條）
- **吞吐量**：10/100/1000 Mbps
- **時脈**：TX_CLK 與 RX_CLK 各自獨立（Gigabit 時為 125 MHz 的 DDR 時脈）
- **實際資料率**：4 bit × 2 個邊緣 × 125 MHz = 1000 Mbps

### 訊號說明

**TX 訊號**（MAC 到 PHY，6 條）

- **TXD[3:0]**：傳送資料（4 bit 匯流排，DDR）
- **TX_CTL**：傳送控制（DDR，多工 TX_EN 與 TX_ER）
- **TX_CLK**：傳送時脈（Gigabit 為 125 MHz、Fast Ethernet 為 25 MHz、Ethernet 為 2.5 MHz）

**RX 訊號**（PHY 到 MAC，6 條）

- **RXD[3:0]**：接收資料（4 bit 匯流排，DDR）
- **RX_CTL**：接收控制（DDR，多工 RX_DV 與 RX_ER）
- **RX_CLK**：接收時脈（Gigabit 為 125 MHz、Fast Ethernet 為 25 MHz、Ethernet 為 2.5 MHz）

**管理介面**（2 條，與 MII/GMII 相同）

- **MDC**：管理資料時脈（最高 2.5 MHz，由 MAC 提供）
- **MDIO**：管理資料 I/O（雙向序列資料）

### DDR 訊號

**雙倍資料率的運作方式**

RGMII 在時脈的上升緣與下降緣都傳資料：

**上升緣：**

- TXD[3:0] 或 RXD[3:0]：一個 byte 的低 nibble
- TX_CTL 或 RX_CTL：TX_EN 或 RX_DV

**下降緣：**

- TXD[3:0] 或 RXD[3:0]：一個 byte 的高 nibble
- TX_CTL 或 RX_CTL：TX_EN XOR TX_ER，或 RX_DV XOR RX_ER

**控制訊號的編碼**

TX_CTL 與 RX_CTL 把控制資訊多工在一條線上：

**TX_CTL：**

- 上升緣：TX_EN
- 下降緣：TX_EN XOR TX_ER
- 還原方式：TX_ER = TX_EN（上升緣）XOR TX_CTL（下降緣）

**RX_CTL：**

- 上升緣：RX_DV
- 下降緣：RX_DV XOR RX_ER
- 還原方式：RX_ER = RX_DV（上升緣）XOR RX_CTL（下降緣）

這樣編碼就能傳錯誤資訊，不必多拉一支腳。

### 時序與延遲

**RGMII v1.3（固定延遲）**

- **要求的延遲**：2.0 ns ±0.5 ns（時脈對資料）
- **做在哪**：通常在 PHY（把延遲加在 RX_CLK、TX_CLK 上）
- **目的**：讓資料落在時脈視窗的中間
- **設定**：PHY 通常自動或固定

**RGMII v2.0（可設定延遲）**

- **延遲選項**：0 ns、2 ns 或自訂
- **做在哪**：MAC、PHY 或兩邊都可以
- **設定方式**：透過 MDIO 暫存器或設定腳
- **彈性**：可針對個別設計最佳化

**延遲模式：**

1. **兩邊都不延遲**：MAC 與 PHY 兩側的時脈與資料都對齊
1. 適用於 PCB 走線本身就提供了延遲的情況
1. 需要仔細設計 PCB
1. **PHY 延遲**：PHY 對 RX_CLK（有時也對 TX_CLK）加約 2 ns 延遲
1. 最常見的設定
1. 很多 PHY 的預設值
1. 對 MAC 的要求較低
1. **MAC 延遲**：MAC 在傳送前先加延遲
1. 較少見
1. 需要 MAC 支援
1. **兩邊都延遲**：MAC 與 PHY 都加
1. 很少見，可能延遲過多

**典型時序值（125 MHz 下）：**

- **時脈週期**：8 ns
- **建立時間**：最少 1.0 ns
- **保持時間**：最少 1.0 ns
- **資料有效視窗**：2 ns（延遲設對時會落在中間）
- **時脈到輸出**：最多 1.5 ns

### 速度模式

**1000 Mbps（Gigabit）**

- 時脈：125 MHz
- DDR：兩個邊緣都用
- 資料率：4 bit × 2 個邊緣 × 125 MHz = 1000 Mbps

**100 Mbps（Fast Ethernet）**

- 時脈：25 MHz
- DDR：兩個邊緣都用
- 資料率：4 bit × 2 個邊緣 × 25 MHz = 200 Mbps
- （只用到一半，以對上 100 Mbps 乙太網路）

**10 Mbps（Ethernet）**

- 時脈：2.5 MHz
- DDR：兩個邊緣都用
- 資料率：4 bit × 2 個邊緣 × 2.5 MHz = 20 Mbps
- （只用到一半，以對上 10 Mbps 乙太網路）

## 解碼器設定

用邏輯分析儀分析 RGMII 時，請照以下設定：

### 訊號接法

**最少設定**（12 個通道）

- TXD[3:0]：4 個通道
- TX_CTL、TX_CLK：2 個通道
- RXD[3:0]：4 個通道
- RX_CTL、RX_CLK：2 個通道

**含管理介面**（共 14 個通道）

- 再加 MDC 與 MDIO：2 個通道

### 取樣需求

**Gigabit（125 MHz DDR）**

- **最低取樣率**：2 GS/s（125 MHz 時脈的 8 倍，已把 DDR 算進去）
- **建議值**：2.5–5 GS/s 才擷取得穩
- **必要條件**：要能應付 250 MHz 的實際資料率（125 MHz × 2 個邊緣）
- **探棒頻寬**：最低 500 MHz，最好 1 GHz

**10/100 Mbps**

- **最低值**：250 MS/s
- **建議值**：500 MS/s

### 解碼器參數

- **Interface Type**：RGMII
- **DDR Mode**：啟用（正確解碼的關鍵）
- **Speed**：1000/100/10 Mbps（由時脈頻率自動判定）
- **Clock Edges**：上升緣與下降緣都要
- **Delay Mode**：已知的話就指定（影響時序分析）
- **Frame Format**：Ethernet II（DIX）或 IEEE 802.3
- **Control Decoding**：啟用後會把 TX_CTL 與 RX_CTL 解多工
- **Error Detection**：啟用（從 CTL 的 XOR 編碼還原）
- **FCS Validation**：啟用 CRC-32 檢查

### 顯示選項

- 顯示 TX 與 RX 資料，並把 DDR 的兩個 nibble 併回 byte
- 顯示乙太網路訊框欄位
- 標示 TX_CTL 與 RX_CTL，並附解出來的 TX_EN/TX_ER 與 RX_DV/RX_ER
- 分開顯示兩個時脈邊緣各自取到的資料
- 以還原出來的 TX_ER/RX_ER 或 CRC 失敗標示錯誤
- 顯示速度模式（1000/100/10 Mbps）
- 顯示時序關係（時脈到資料的延遲）
- 解碼 MDIO 裡的延遲設定

### 觸發設定

- **訊框開始**：以 TX_CTL 或 RX_CTL 的轉態（TX_EN/RX_DV）觸發
- **特定位址**：以 MAC 位址樣式觸發（DDR 下較難）
- **錯誤事件**：以 CTL 訊號裡的錯誤指示觸發
- **時脈邊緣**：可以用特定的時脈邊緣樣式觸發
- **前置觸發**：一定要留（20-30%），才看得到閒置狀態與時脈對齊關係

### 分析要點

1. **確認時脈頻率**
1. Gigabit：TX_CLK 與 RX_CLK 為 125 MHz
1. Fast Ethernet：25 MHz
1. Ethernet：2.5 MHz
1. 檢查抖動（Gigabit 下應小於 1 ns）
1. **把 DDR 資料併回 byte**
1. 上升緣：每個 byte 的低 nibble
1. 下降緣：每個 byte 的高 nibble
1. 併法：byte =（下降緣 \<< 4）| 上升緣
1. 例：上升緣 = 0x5、下降緣 = 0x5 → byte = 0x55（preamble）
1. **解控制訊號**
1. TX_EN = 上升緣的 TX_CTL
1. TX_ER = TX_CTL（上升緣）XOR TX_CTL（下降緣）
1. RX_DV 與 RX_ER 同理
1. 確認錯誤偵測的 XOR 邏輯對得起來
1. **時序分析**
1. 量時脈到資料的延遲（v1.3 或設了延遲的話應該約 2 ns）
1. 檢查建立與保持時間（各最少 1 ns）
1. 確認資料落在時脈視窗中間
1. 注意 Gigabit 速率下的時序違規
1. **訊號完整性**
1. 檢查振鈴、過衝、下衝
1. 確認上升／下降時間（125 MHz 下典型小於 1 ns）
1. 注意資料線之間的串音
1. 監看時脈品質（抖動、工作週期）
1. **訊框結構**
1. Preamble：重複的 0x55（以 nibble 看是 0x5、0x5）
1. SFD：0xD5（以 nibble 看是 0x5、0xD）
1. 之後是一般的乙太網路訊框
1. 整個 preamble 與訊框期間 TX_CTL/RX_CTL 維持高電位
1. **延遲設定**
1. 查 MDIO 暫存器裡的延遲設定
1. 確認 MAC 與 PHY 兩邊設得一致
1. 常見錯誤：兩邊的延遲設定不一致

## 常見問題

**時序違規**

- **症狀**：偶發 CRC 錯誤、Gigabit 下掉訊框
- **原因**：延遲設定不當造成建立／保持時間違規
- **解法**：設對延遲模式（通常是 PHY 延遲約 2 ns），用示波器確認

**延遲設錯**

- **症狀**：Gigabit 接不上，100 Mbps 正常
- **原因**：兩邊都加延遲、兩邊都沒加，或延遲量不對
- **解法**：把延遲設對（通常是啟用 PHY 的 RX/TX 延遲），查資料手冊

**訊號完整性**

- **症狀**：線拉長或溫度到極端時錯誤變多
- **原因**：反射、串音、125 MHz DDR 下頻寬不足
- **解法**：改善 PCB 佈線（阻抗控制、等長、接地層）

**DDR 取樣錯誤**

- **症狀**：解碼器顯示的是亂碼
- **原因**：邏輯分析儀取樣率太低，或沒有取兩個邊緣
- **解法**：取樣率提高到 2 GS/s 以上，並在解碼器啟用 DDR 模式

**時脈偏移**

- **症狀**：偶發錯誤、時序很邊緣
- **原因**：時脈與資料走線之間偏移過大
- **解法**：走線長度差異控制在 0.5 inch 以內，減少 via，佈線要正確

**探棒負載**

- **症狀**：不接探棒正常，接上探棒就失敗
- **原因**：探棒電容對 125 MHz 的 DDR 訊號造成負載
- **解法**：改用高阻抗的主動探棒（小於 1 pF），量測時小心

**模式搞混**

- **症狀**：連不上或只能到 100 Mbps
- **原因**：PHY 還在 MII/GMII 模式，不是 RGMII
- **解法**：檢查 PHY 的模式選擇腳或暫存器

## 設計準則

**PCB 佈線的建議做法**

1. **走線**
1. 時脈走線（TX_CLK、RX_CLK）用差動對
1. 資料走線長度差異控制在 ±0.5 inch 以內
1. 單端訊號做 50Ω 阻抗
1. 減少 via、殘樁與不連續處
1. **時脈對資料的偏移**
1. 不用延遲模式時，時脈走線可以稍長一點
1. 不用 PHY 延遲時，留約 2 ns 的自然偏移
1. 或用 PHY 延遲去補佈線的不足
1. **訊號完整性**
1. 以完整的接地層為參考
1. RGMII 不要走在雜訊源附近
1. 依資料手冊做好終端
1. 做阻抗控制
1. **延遲設定策略**
1. **建議**：啟用 PHY 的 RX 與 TX 延遲（v2.0 的 PHY）
1. 對 MAC 的要求較低
1. 提供約 2 ns 延遲，讓資料落在中間
1. 設定方式請查 PHY 的資料手冊

## RGMII 與 GMII 的取捨

| 項目     | GMII               | RGMII            |
| -------- | ------------------ | ---------------- |
| 腳位     | 24                 | 12               |
| 資料率   | SDR                | DDR              |
| 複雜度   | 單純               | 較複雜           |
| 時序     | 寬鬆               | 吃緊（DDR）      |
| PCB 佈線 | 複雜（腳位多）     | 較單純（腳位少） |
| 除錯     | 較容易             | 較難（DDR）      |
| 成本     | 較高（腳位／封裝） | 較低             |
| 適用場合 | 內部／FPGA         | 晶片對晶片外接   |

## 參考資料

- [RGMII Specification v2.0](http://www.hp.com/rnd/pdfs/RGMIIv2_0_final_hp.pdf)：HP/Marvell 官方規格
- [RGMII Specification v1.3](http://www.hp.com/rnd/pdfs/RGMIIv1_3.pdf)：最初的規格
- [IEEE 802.3-2018](https://standards.ieee.org/standard/802_3-2018.html)：乙太網路標準
- [TI RGMII Design Guide](https://www.ti.com/lit/an/snla269/snla269.pdf)
- [Microchip RGMII Interface Guide](https://ww1.microchip.com/downloads/en/Appnotes/00002260A.pdf)

______________________________________________________________________

**最後更新**：2026-02-02

## 另請參閱

- [MII / RMII / RGMII / GMII — Protocol Analyzer 設定](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/mii/index.md)
