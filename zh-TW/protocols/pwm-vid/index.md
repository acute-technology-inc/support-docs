# PWM-VID (NVIDIA OpenVReg PWM-VID Dynamic Voltage Control)

PWM-VID 是 NVIDIA GPU 告訴電壓調節器(VR)控制器要輸出多少電壓的方式:**一條 PWM 線，工作週期(duty cycle)就是電壓**。定義在 NVIDIA OpenVReg 規格(Type 2、Type 2+1、Type 4、Console)的 Chapter 3。這條線不傳送位元組，也沒有位址或檢查碼，所以這個解碼不是讀取資料，而是**量測**每一個 PWM 週期:

| 每個週期  | 怎麼得到                                                        |
| --------- | --------------------------------------------------------------- |
| **N**     | 高準位時間 ÷ 週期 × Steps (Nmax),四捨五入到最近的階             |
| **VOUT**  | Vmin + N × (Vmax − Vmin) / Nmax(OpenVReg Table 3.1)             |
| **State** | 有 PWM 時為 `Normal`;PWM 停止時為 `Boot`、`Standby` 或 `No PWM` |

波形區會在訊號上畫出 VOUT 曲線，所以 DVID(改變目標電壓)看起來就是一段階梯。

## 探棒接法

| 訊號                | 接在哪裡                                                                                        | 觸發準位                                      | 是否必要                                    |
| ------------------- | ----------------------------------------------------------------------------------------------- | --------------------------------------------- | ------------------------------------------- |
| **VID**             | VR 控制器的 VID 接腳(RC 濾波之前的 PWM)。濾波後的 REFIN / REFADJ 是類比電壓，無法解碼。         | 1.8 V 訊號:**0.7 V**。3.3 V 訊號:**1.65 V**。 | 必要                                        |
| **Standby control** | 切換 standby 電阻的 External Control 訊號(OpenVReg Figure 3.3),或 Console 型控制器的 STDBY 接腳 | 與 VID 相同                                   | 只在要分辨 `Boot` 與 `Standby` 時           |
| **Hi-Z detect**     | **同一條 VID 線**接到第二個通道，該通道要在**另一個觸發準位群組**                               | 1.8 V 訊號：約 **1.1 V**                      | 只在要分辨未驅動(高阻抗，`Z`)與驅動高準位時 |

- **為什麼是 0.7 V,不是 1.8 V 的一半**:有些 VR 控制器會把未驅動的 VID 線偏壓在約 0.8 ~ 1.05 V。觸發準位設 0.9 V 正好落在這個範圍內,GPU 沒有驅動 VID 時線會隨機跨過觸發準位，報告就出現一連串短週期。設 0.7 V 時，未驅動的線讀成高準位。
- **Hi-Z detect 是同一條線用兩個觸發準位**:VID 通道把未驅動的線讀成高準位;Hi-Z 通道的觸發準位高於未驅動準位，讀成低準位。能否分辨，取決於控制器的未驅動準位離 1.1 V 多遠。
- **觸發準位群組依機種而不同**:

| 機種                        | 觸發準位群組                                                           | Hi-Z detect 通道                                            |
| --------------------------- | ---------------------------------------------------------------------- | ----------------------------------------------------------- |
| TravelBus、MSO、TravelLogic | CH0 ~ CH7 與 CH8 ~ CH15                                                | VID 接 CH0 → Hi-Z 接 CH8                                    |
| BusFinder、LA3000、LA4000   | 每個 slot 一個觸發準位;開啟 **Set threshold by tip** 時每 8 個通道一個 | VID 接 A0 → 開 Set threshold by tip 時 Hi-Z 接 A8,否則接 B0 |

解碼設定對話框會顯示目前機種的接線提示。

### 設定 Hi-Z detect 的兩個觸發準位

以 TravelLogic、1.8 V 的 VID 訊號為例:

1. **CH0** 與 **CH8** 的線接在同一個夾子上，夾在 VID 測試點(夾子的建議見下方)。
1. 在 **擷取** 頁點 **觸發準位**,把 **CH0-CH7** 設為 **0.7 V**、**CH8-CH15** 設為 **1.1 V**,按 **確定**。
1. 在 PWM-VID 的解碼設定勾選 **Hi-Z detect**,通道選 **CH 8**。

觸發準位設定(TravelLogic,只截相關的兩組):CH0-CH7 為 0.7 V(VID)、CH8-CH15 為 1.1 V(Hi-Z detect)

同一條 VID 線、兩個觸發準位：各通道讀到什麼，以及報告顯示的狀態

BusFinder、LA3000、LA4000:Hi-Z 通道照上表接，再把它所在的 tip(開啟 **Set threshold by tip** 時)或 slot 的觸發準位設為 1.1 V。

夾子的建議:

- **一個夾子接兩條線**:VID 通道與 Hi-Z 通道的線接在同一個夾子上，兩個通道量測到的就是同一個點。
- **夾在 RC 濾波之前**(VID 接腳那一側);濾波後是類比電壓，無法解碼。
- 地線夾在離測試點最近的 GND。

一個夾子接兩個通道的線，夾在 RC 濾波之前的 VID 線上

## 取樣率

VID 線上最短的時間是一個 **Tu**(OpenVReg 1.0 為 27 ns):N = 1 時高準位只有一個 Tu,N = Nmax − 1 時低準位只有一個 Tu。解碼會依實際量測到的週期，自動關閉取樣率不足以判斷的檢查，不會把正常的訊號報成錯誤。取樣率低到 N 可能不準時，報告會註明取樣率太低、解碼可能不可靠，並寫出需要的取樣率。

| 取樣率(Tu = 27 ns) | 可解出什麼                                            | 報告註記                                                          |
| ------------------ | ----------------------------------------------------- | ----------------------------------------------------------------- |
| 600 MHz 以上       | 全部:N、頻率、格點(Tu 的整數倍)與 Glitch 檢查、窄脈波 | —                                                                 |
| 150 ~ 600 MHz      | 格點檢查關閉                                          | `Grid check off`(勾選 Unit pulse Tu 時)                           |
| 74 ~ 150 MHz       | N 可能差一階;Glitch 改列在 Information,不列在 Error   | `Sample rate too low (need >= 149 MHz): decode may be unreliable` |
| 74 MHz 以下        | 窄脈波處理也關閉：每個上升緣都開始一個新週期          | 同上                                                              |

## Decode Settings

解碼設定

| 設定                                     | 作用                                                                                                                                             | 預設             |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------- |
| **PWMVID**                               | VID 線的通道。                                                                                                                                   | CH 0             |
| **Standby control**                      | 用第二個通道讀 standby 控制線。不勾時,PWM 停止報成 `No PWM`;勾選時報成 `Boot`(控制線未作用)或 `Standby`(控制線作用)。                            | 不勾、CH 1       |
| **Active**                               | standby 控制線哪個準位代表 Standby。                                                                                                             | Active high      |
| **Hi-Z detect**                          | 用另一個觸發準位群組的通道讀同一條 VID 線，分辨未驅動(`Z`)與驅動高準位。只在沒有 PWM 時讀。                                                      | 不勾、CH 8       |
| **Unit pulse Tu**(時序檢查)              | 逐週期檢查時序：頻率、Tu 格點與 Glitch。請輸入待測板的 Tu。預設不勾，因為 Tu 可程式設定，待測板不一定使用 27 ns。                                | 不勾、27.0 ns    |
| **Collapse same N**                      | 連續同 N 的週期合併成報告的一列，**Cnt** 欄是週期數，其他欄是平均值。不勾則逐週期列出。                                                          | 勾選             |
| **Show VOUT wave**                       | 在波形區畫 VOUT 曲線。不勾時每個週期區塊只顯示文字。                                                                                             | 勾選             |
| **No PWM after (periods)**               | 幾個週期沒有上升緣就算 PWM 停止;這裡的週期是最後量測到的週期。1 ~ 63。                                                                           | 2                |
| **Preset**                               | **OpenVReg 1.0** 會把 Steps、Vmin、Vmax、Tu 填成下列數值;改了任何一個，欄位就顯示 **Custom**。其他版本的 OpenVReg 請選 Custom 填入待測板的數值。 | OpenVReg 1.0     |
| **Steps (Nmax)**                         | 工作週期 100 % 等於幾階。0 = 不量化:VOUT 直接由工作週期換算，時序檢查與窄脈波處理都關閉。                                                        | 128              |
| **Vmin (0% duty)**、**Vmax (100% duty)** | 工作週期 0 % 與 100 % 時的輸出電壓。                                                                                                             | 0.600 V、1.200 V |
| **Vboot**、**Vstandby**                  | `Boot` 與 `Standby` 狀態顯示的輸出電壓。勾 Standby control 時可輸入(Vboot 勾 Hi-Z detect 時也可)。                                               | 0.900 V、0.300 V |

- **Steps 設得比待測板少**時，正常的訊號也會出現 `Narrow pulse` 列(勾選 Unit pulse Tu 時則是 Error 欄的 `Glitch`):待測板的一階比解碼預期的窄。請把 Steps 設成待測板的值。
- **OpenVReg 1.0 的數值**依 Table 3.1 的公式計算(每階 4.6875 mV、289.4 kHz)。同一份規格的 Table 3.4 寫 5 mV、300 kHz;待測板若依這組數字，請用 Custom。

## Result

預設設定:N 從 43 升到 80,每個 N 一列

勾 Standby control:Boot、Normal、Boot、Standby、Boot

勾選 Unit pulse Tu(時序檢查):一個 5 ns 的 Glitch 與一個不在 Tu 格點上的週期

報告開頭幾列是取樣率與目前的設定，接著每個週期(或一段同 N 的週期)一列、每個狀態一列:

| 欄位                                     | 內容                                 |
| ---------------------------------------- | ------------------------------------ |
| **State**                                | `Normal`,或 PWM 停止時的狀態(見下表) |
| **Period**、**Freq**、**High**、**Duty** | 該週期的量測值;合併列為平均值        |
| **N**、**VOUT**                          | 階數與輸出電壓                       |
| **dV**                                   | VOUT 與上一列的差                    |
| **Cnt**                                  | 這一列包含的週期數(最多 65535)       |
| **Error**                                | 時序檢查失敗與接線問題(紅底)         |
| **Information**                          | 不是錯誤的說明                       |

| 狀態                       | 意義                                                                                                                             |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `No PWM (L)`、`No PWM (H)` | 沒有 PWM,也沒有 Standby control 通道。線停在低準位／高準位:可能是工作週期 0 % 或 100 %、PWM 停止或未驅動，單看這條線分辨不出來。 |
| `Boot (L/H/Z)`             | 沒有 PWM,standby 控制線未作用。VOUT 顯示 Vboot。                                                                                 |
| `Standby (L/H/Z)`          | 沒有 PWM,standby 控制線作用。VOUT 顯示 Vstandby。                                                                                |

括號內是 VID 線的狀態:L(低準位)、H(高準位),或 Z(未驅動，需勾選 Hi-Z detect)。

| 訊息文字                                           | 欄位        | 意義                                                                                    |
| -------------------------------------------------- | ----------- | --------------------------------------------------------------------------------------- |
| `Freq 241.1 kHz (expect 289.4 kHz)`                | Error       | 週期與 Tu × Nmax 相差超過 10 %。有錯誤的列不與前後列合併。                              |
| `Off grid 43.52 step`                              | Error       | 高準位時間與整數個 Tu 相差超過 0.25 階。                                                |
| `Glitch 5.000 ns`、`Glitch (Low) …`                | Error       | 短於半階的高準位脈波或低準位間隙。它不會把週期切開。                                    |
| `Thresholds swapped? (VID L, Hi-Z H)`              | Error       | Hi-Z detect:VID 通道讀到低準位、Hi-Z 通道讀到高準位，表示兩個通道或兩個觸發準位接反了。 |
| `Narrow pulse …`、`Narrow gap …`                   | Information | 與 Glitch 相同，但未勾選 Unit pulse Tu,或取樣率不足以判斷。                             |
| `Period assumed`                                   | Information | PWM 停止前的最後一個週期沒有結束的邊緣，長度取上一個週期。                              |
| `Single pulse`                                     | Information | 前後都沒有週期的單一脈波。                                                              |
| `STBY active`                                      | Information | standby 控制線作用中，但 PWM 仍在送。                                                   |
| `No edges: 0% or 100% duty / stopped / not driven` | Information | 出現在 `No PWM` 列。                                                                    |
| `Not driven; may be Standby (no Standby control)`  | Information | Hi-Z detect 看到線未驅動，但沒有控制線可分辨 Boot 與 Standby。                          |

## 說明事項

- **Live 模式**會解出每個週期，但有兩項限制:
  1. 不畫 VOUT 曲線，週期區塊改顯示文字。
  1. 訊號停止後的狀態列，會在下一次訊號變化或按下 Stop 時才顯示。
- Live 模式下，取樣率太低的註記(`Sample rate too low …`)會出現在第一次發生那一列的 Information 欄，因為報告的開頭幾列在量測到任何週期之前就已寫出。
- **無法偵測訊號反相**:工作週期 d 與 1 − d 都合法。請直接量測 VID 接腳，不要量測經過反相電路(inverting buffer)之後的訊號。
