# 乙太網路 MAC-PHY 介面

## 概觀

MII（Media Independent Interface）、RMII（Reduced MII）、RGMII（Reduced Gigabit MII）與 GMII（Gigabit MII）是一組標準介面，用來把乙太網路的 MAC（Media Access Control）控制器接到 PHY（Physical Layer）收發器。這些介面最早定義於 IEEE 802.3，提供一套標準化的方式，把 MAC 邏輯（通常整合在 SoC、微控制器或 FPGA 裡）與實際負責乙太網路線上電氣訊號的 PHY 晶片分開。有了這層分隔，不同的 PHY 就能搭配各種 MAC 實作，不必為每個組合另做整合。

每個變體在腳位數、時脈頻率、實作複雜度與成本之間各有取捨。這一系列介面的演進，反映了乙太網路速度不斷提高，以及持續降低系統成本與複雜度的需求：

- **[MII](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/mii/mii/index.md)** - 最初的 10/100 Mbps 介面（1995）
- **[RMII](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/mii/rmii/index.md)** - 減少腳位數的 MII 版本
- **[GMII](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/mii/gmii/index.md)** - MII 的 Gigabit 延伸
- **[RGMII](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/mii/rgmii/index.md)** - 減少腳位數的 Gigabit 介面

## 主要特性

- **標準化介面**：IEEE 定義的規格確保廣泛相容
- **MAC 與 PHY 分離**：清楚的架構邊界，設計更有彈性
- **支援多種速度**：自動協商與速度調整（10/100/1000 Mbps）
- **雙向通訊**：TX 與 RX 資料路徑各自獨立
- **管理介面**：MDC/MDIO 旁路訊號可設定 PHY（IEEE 802.3 Clause 22/45）
- **腳位數選擇**：依變體而定，從 7 腳（RMII）到 24 腳（GMII）
- **時脈彈性**：多種時脈模式（由 MAC 或 PHY 提供）
- **錯誤通報**：RX/TX 錯誤各有專屬訊號
- **業界標準**：所有主要的乙太網路 PHY 與 MAC 廠商都支援

## 變體比較

| 介面  | 資料寬度  | 時脈頻率       | 腳位數 | 速度             | 年份 |
| ----- | --------- | -------------- | ------ | ---------------- | ---- |
| MII   | 4-bit     | 2.5/25 MHz     | 16     | 10/100 Mbps      | 1995 |
| RMII  | 2-bit     | 50 MHz         | 7      | 10/100 Mbps      | 1998 |
| GMII  | 8-bit     | 2.5/25/125 MHz | 24     | 10/100/1000 Mbps | 1998 |
| RGMII | 4-bit DDR | 125 MHz        | 12     | 10/100/1000 Mbps | 2000 |

## 常見應用

**嵌入式系統**

- 以微控制器為核心的乙太網路裝置（常用 RMII）
- IoT 閘道器與邊緣運算裝置
- 工業控制與自動化系統
- 單板電腦（Raspberry Pi、BeagleBone）

**網路基礎建設**

- 乙太網路交換器與路由器
- 網路介面卡（NIC）
- 媒體轉換器
- PoE（Power over Ethernet）裝置

**消費性電子**

- 智慧電視與機上盒
- 遊戲主機
- 家庭自動化集線器
- 網路附加儲存（NAS）

**車用**

- 車載資訊娛樂系統
- ADAS（先進駕駛輔助系統）
- 車用乙太網路閘道器
- 遠端資訊處理控制單元

**工業／商用**

- 工廠自動化設備
- 建築管理系統
- 保全與監控系統
- POS 終端機

**測試與量測**

- 網路分析儀
- 流量產生器
- 協定分析儀
- 嵌入式測試設備

## 怎麼選介面

**在這些情況用 MII：**

- 需要 10/100 Mbps，而且設計要簡單
- PCB 空間與腳位不是瓶頸
- 需要相容既有設計
- 分開的 TX/RX 時脈有好處

**在這些情況用 RMII：**

- 腳位數受限
- 10/100 Mbps 就夠
- 嵌入式微控制器應用
- 共用時脈可以簡化設計

**在這些情況用 GMII：**

- 需要 Gigabit 乙太網路
- 腳位數不受限
- 偏好單純的 SDR 設計
- FPGA/ASIC 內部實作

**在這些情況用 RGMII：**

- 需要 Gigabit，而且腳位要少
- 可以接受較複雜的 PCB 佈線
- MAC 與 PHY 都支援 DDR
- Gigabit 介面最常見的選擇

## 協定文件

點下面的連結看各變體的詳細說明：

- **[MII（Media Independent Interface）](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/mii/mii/index.md)** - 最初的 10/100 Mbps 標準
- **[RMII（Reduced MII）](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/mii/rmii/index.md)** - 低腳位數的 10/100 Mbps
- **[GMII（Gigabit MII）](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/mii/gmii/index.md)** - Gigabit 乙太網路標準
- **[RGMII（Reduced Gigabit MII）](https://acute-technology-inc.github.io/support-docs/zh-TW/protocols/mii/rgmii/index.md)** - 低腳位數的 Gigabit

## 參考資料

- [IEEE 802.3 Standard](https://standards.ieee.org/standard/802_3-2018.html)：乙太網路標準
- [RMII Specification v1.2](http://ebook.pldworld.com/_eBook/-Telecommunications,Networks-/TCPIP/RMII/rmii_rev12.pdf)：RMII Consortium
- [RGMII Specification v2.0](http://www.hp.com/rnd/pdfs/RGMIIv2_0_final_hp.pdf)：HP/Marvell
- [MII Management Interface Guide](https://www.ieee802.org/3/tutorial/mar02/ge_phys_ser_1_0302.pdf)：MDC/MDIO
- [Microchip Ethernet PHY Guide](https://www.microchip.com/)：應用筆記與時序圖

______________________________________________________________________

**最後更新**：2026-02-02

## 另請參閱

- [MII / RMII / RGMII / GMII — Protocol Analyzer 設定](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-analyzer/mii/index.md)
