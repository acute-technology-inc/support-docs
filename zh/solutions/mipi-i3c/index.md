# MIPI I3C

\*\* \*\*支持MIPI I3C方案的机种是 MSO/ TravelLogic4000 /LA3000+系列产品。

目前支持的MIPI I3C规格是 Ver. 1.1.1.

**软件功能**

**协议分析仪功能**

**Channel:**

设置SCL以及SDA 通道。

**Options:**

\*\* Trigger On:\*\*

\*\* \*\*触发功能可透过Trig-out发送触发讯号触发外部示波器。

- **SDR Error:**
- **TE0/TE1/TE2/TE3/TE4/TE5**
- \*\* \*\*可触发规格中定义的6种Target error。
- **DDR Error:**
- \*\* CRC/Parity/Preamble\*\*
- \*\* \*\*可触发HDR-DDR模式中的 CRC error, Parity error以及
- Preamble error。
- **I3C Packet:** 可触发MIPI I3C封包中的 Address, CCC以及 Data栏位。

**Startup I2C Static Address:**

设置I2C static address来告知软件那些属于I2C的装置。

**SCL Clock Freq.:**

\*\* \*\*设置欲测量的I3C讯号频率。

**Threshold:**

设置门限电平,范围是 -6 V ~ 6 V,预设是 0.9 V。

**Report area:**

- Detail窗口可以显示封包细节。

Navigator窗口会将装置读写次数, CCC, Target error以及HDR-DDR模式的error次数之统计结果显示出来。

- Hide Items窗口可根据所设置的条件将报告窗口的内容显示/隐藏。

- Statistics list可以快速分类和追踪封包位置

总线解码功能

**Channel:**

设置SCL以及SDA 通道。

\*\* Startup I2C Static Address:\*\*

设置I2C static address来告知软件那些属于I2C的装置。

**注:** 此设置会另外储存在工作目录里, 预设路径是:

C:\\Users\\User\\Documents\\Acute\\MSO\\I3C_StatAddr.bin

此bin档必须连同波形档才可保存I2C static address的设置,

当载入波形档时,须将此bin档复制到工作目录里。

**Color:**

设置封包背景颜色。

**Range:**

设置解码范围。

Result:

总线触发功能

**Channel:**

设置SCL以及SDA 通道。

**Timing Violation:**

\*\* \*\*设置触发MIPI I3C Timing,若波形的Timing比设置的Timing小则触发,单位

是ns。

**Simple Trigger:**

设置触发Start/Repeated Start/Stop frame。

**Error Trigger:**

设置触发TE0~ TE5以及HDR-DDR模式下的CRC/Parity/Preamble

errors。

**Clause Trigger:**

\*\* \*\*设置触发 Address/CCC/Data。

**Result:**

Trigger the TE1 error.

- Trigger the HDR-DDR CCC(20h)

- Trigger the tSU;STO / tCBP = 700 ns timing violation

**FAQ**

- **支持I3C的规格版本是 ?**
- A: 支持的规格版本是 I3C Version 1.1.1.
- **是否支持 I3C HDR模式?**
- A: 是,支持HDR-DDR, HDR-TSP 以及 HDR-TSL模式
- **是否支持I3C规格定义的 target errors ?**
- A: 是,支持TE0 ~ TE5等target errors
- **是否支持发送(Tx)?**
- A: 不支持

## 另请参阅

- [MIPI I3C — 解码设置](https://acute-technology-inc.github.io/support-docs/zh/protocols/mipi-i3c/index.md)
- [MIPI I3C — 触发设置](https://acute-technology-inc.github.io/support-docs/zh/trigger/mipi-i3c/index.md)
- [MIPI I3C — Protocol Analyzer 设置](https://acute-technology-inc.github.io/support-docs/zh/protocol-analyzer/mipi-i3c/index.md)
