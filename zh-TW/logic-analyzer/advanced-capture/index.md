# 進階擷取設定

除了上一節介紹的基本擷取設定外，我們也提供以下進階擷取設定供您選擇。詳細說明如下：

進階擷取設定

## Asynchronous Mode / Synchronous Mode

非同步模式 / 同步模式清單

### Asynchronous Mode (Timing Analysis)

非同步模式（Asynchronous Mode）使用裝置內部時脈作為取樣時脈。此模式在大多數情況下為預設模式。它會以固定時脈速率持續取樣，並要求訊號經過過取樣（oversampling）才能取得準確的時序。

Tip

一般建議取樣率至少為訊號頻率的 5 至 10 倍。取樣率低於訊號頻率的 5 倍會造成訊號失真。

**Compound Mode**

我們也支援複合時脈（compound clocks），將外部時脈與內部時脈結合形成新的取樣時脈。

支援兩種模式：

- **Asynchronous Mode (Record When CK0 = 0)**：僅在外部時脈為 LOW 時錄製
- **Asynchronous Mode (Record When CK0 = 1)**：僅在外部時脈為 HIGH 時錄製

**範例：** 當 SPI Chip Select (CS) 為 0 時擷取訊號：

- 選擇非同步模式（CK0 = 0 時錄製）
- 限定條件會將擷取篩選為僅在 CK0 符合條件時進行

### Synchronous Mode (State Analysis)

與非同步模式不同，同步模式（Synchronous Mode）使用外部輸入時脈作為取樣時脈。

同步模式提供以下預設模式：

- **Synchronous Mode (Latch on CK0 Rising)**：在外部時脈上升邊緣取樣
- **Synchronous Mode (Latch on CK0 Falling)**：在外部時脈下降邊緣取樣
- **Synchronous Mode (Latch on CK0 Either)**：在外部時脈上升或下降邊緣取樣

**設定：**

- 訊號線上的 CK0 通道為外部時脈輸入
- 外部時脈停止時，訊號擷取也會停止
- 在裝置與外部時脈之間建立同步運作

### Advanced Settings

設定多組邊緣條件以同時取樣。

**運作方式：**

每組邊緣條件包含兩組限定條件（qualifier sets）。任一限定條件符合時即立即取樣。

**條件範例：**

- CK0 ↑ → 立即取樣

- CK0 ↑ + CK1 = 0 → 立即取樣

## Glitch Filter

我們提供毛刺濾波器（Glitch Filter）功能，用於抑制錄製資料中的短脈衝，並消除這些短脈衝造成的錯誤邏輯狀態。這是錄製過程中常見的問題，因為我們無法保證環境中不會引入雜訊。

Tip

使用示波器分析訊號品質。盡可能消除雜訊以取得更好的結果。

### Hardware Glitch Filter

此功能在開始擷取前套用低通濾波。濾波由硬體完成，因此資料擷取完成後無法停用。

硬體毛刺濾波器設定

**濾波範圍**：5ns 至 35ns

使用硬體毛刺濾波器的通道會在通道標籤上以 **紅點** 標示，方便識別。

### Software Glitch Filter

擷取完成後濾除訊號，不影響觸發或時序。

軟體毛刺濾波器設定

**濾波範圍**：1ps 至 1ms

**特性**

- 僅變更顯示與解碼內容
- **不會** 影響觸發
- **不會** 影響可錄製時間
- 停用濾波器可還原原始未濾波波形

**相較硬體濾波器的優點**：

- 更寬的濾波範圍（1ps 至 1ms，相對硬體的 5ns 至 35ns）
- 非破壞性：保留原始錄製資料
- 可切換 ENABLE 或 DISABLE 以比較濾波前後結果
