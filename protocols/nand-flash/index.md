# NAND Flash

Flash memory includes NOR and NAND types. NAND Flash offers higher density and lower cost per bit than NOR, but its I/O interface has no random-access external address bus and must be read in blocks. NAND Flash is common in USB drives and most memory cards.

Wrong Device Width, startup mode, or tREA/tDQSQ settings misread data. For channel-prefix differences, see [Settings](https://acute-technology-inc.github.io/support-docs/protocols/settings/index.md).

## Decode Settings

NAND Flash Decode Settings

- **Channel:** Assign CLE, ALE, RE, WE, CE, R/B, DQS, and I/O channels. CE and R/B each have a **…** button that opens **CE Groups** / **R/B Groups** (4 groups). On a board that switches between up to 4 CE#, enable one group per CE#; when one R/B# line serves 2 to 4 CE#, enter the same channel in each of their R/B groups, and each busy period is attached to the command that started it.
- **Device Width:** Select 8/16-bit data width. Default is **x8**.
- **I/O Quick Setup/I/O User Defined:** Quick Setup only needs I/O0 (LSB); other I/O channels auto-expand. User Defined opens a dialog to set each I/O channel. Default is **I/O Quick Setup**.

I/O User Defined

- **Flash Startup/Analysis Mode:** **SDR** or **Toggle / ONFI DDR**. Default is **SDR**. Clicking a model sets this mode from the model (SyncMode models → Toggle / ONFI DDR, other models → SDR), together with Device Width and DQS2 (checked only for x16 DDR models). A SyncMode device usually runs in SDR after power-up until the host switches the interface (ONFI 5.2 §6.31.1 Table 6-15; the device datasheet decides); to decode that SDR part of a capture, set Analysis Mode back to **SDR** after clicking the model.
- **tDS/tDH (Command Latch Cycle):** Sampling-point offset for command, address and write data, to compensate skew between LA channels. The byte is read from the sample at latch edge − tDS + tDH; the labels read `tDS - x.x ns` / `tDH + x.x ns` (5 ns per step, rounded to whole samples). Default is **0 ns** (on the latch edge). There is no tDS/tDH timing check and they never appear in the Error column; an offset that reaches the neighboring byte reads that byte. Read data is not affected (tREA/tDQSQ). Labels saved by 2.5.4 or earlier (where these sliders were `(not used)`) open with tDS/tDH reset to 0 ns, so their decode does not change; set the offset again in Settings to use it.
- **tREA/tDQSQ (Data Out Cycles):** Read-data sampling delay. SDR: RE# rising edge + tREA (5 ns per step). Toggle / ONFI DDR: every DQS edge + tDQSQ (0.5 ns per step); the decoder does not search for the center of the data eye. If read data shows glitches or is one byte late, set tDQSQ to the device datasheet value (example: a capture saved with 0 ns decoded cleanly only with about 4.5–16.5 ns). Read ID, Get Features and Read Status show every byte twice in DDR mode. Default is **tREA + 15.0 ns**, **tDQSQ + 0.0 ns**. In the MFC dialog before 2.5.5, reopening Settings did not restore the tDQSQ slider and OK saved 0; check tDQSQ on labels saved that way.
- **Save the NAND Flash Data:** Save Read/Write data as Bin under the LA work directory. Field enabled (Enable) when checked.
- **Don't show BUSY state:** Show/hide BUSY START/BUSY END in the report. Field enabled (Enable) when checked.
- **Show Erase Count:** Show Erase command/address statistics. Field enabled (Enable) when checked. Default is **unchecked**.
- **Hide Items:** Show/hide report items by condition. Field enabled (Enable) when checked. Default is **unchecked**.
- **Invert RE# (W/R#)/Invert DQS:** Use when RE/DQS# are inverted in DDR mode. Field enabled (Enable) when checked.
- **Not filled address/Auto-fill Address:** When auto-fill is off, addresses are computed and filled; when on, address fields are not filled. Default: Auto-fill Address **unchecked**.
- **Don't care ALE/CE#/RB#:** Ignore selected pins; ignoring ALE requires 2 or 3 byte Row Address. Field enabled (Enable) when checked.
- **Bytes per report row:** 8/16/24/32. Default is **16**.
- **Saved file name example:** e.g. `NF_DI_Row017821h_Col0000h_CE1_1.bin`; compare with the report.
- **Device information:**
  - **Vendors:** Select a matching or command-compatible device; Custom builds a command table (below). Default vendor is **Hynix**. Changing the vendor selects its first model and applies only that model's Device Width; Analysis Mode and DQS2 stay unchanged.
  - **Model:** Supported NAND Flash model. Default is the first model in the list. Clicking a model applies its Analysis Mode, Device Width and DQS2 (see Analysis Mode). It also replaces tREA and tDQSQ with the model's own values when the model lists them, so set tDQSQ from the datasheet after you pick the model, not before. Opening a file, Cancel, and OK without changes leave every setting as it is.
- **Default:** Restores every setting, including the CE# / R/B# pin options, to the values of a new label (MFC and Qt give the same result since 2.5.5).
- **Custom command table:** Create **AqNFCustom.txt** in the LA work directory when Vendor is Custom. Keywords Manufacturer, PartNo, #CE/RB, X16, SyncMode, and Cmd are required and must not be changed.
- **Example lines:** `Cmd=Read, Read, tR, 60, , , N, N, N, 00, 30`; `Cmd=Read Status, Read Stat., , , , , Y, N, Y ,70`; `Cmd=Two-Plane Page Program, TPP Prog., tDBSY, 1, tPROG, 5000, N, Y, N, 80, 11, 81, 10`.
- **Field notes:**
  - **Full/abbreviated names:** e.g. Read Status/Two-Plane Page Program vs Read Stat./TPP Prog. for short waveform labels.
  - **Busy Time Check:** e.g. tDBSY = 1 µs, tPROG = 5000 µs; a busy period over the limit appears in the report's Error column. Leave blank with commas to skip; names are user-defined.
  - **Three flags:** For `Cmd=Read Status, Read Stat., Y, N, Y ,70`: 1st Y = allowed during Busy; 2nd N = insertion restricted; 3rd Y = may insert into multi-step commands (e.g. 70h between 11h and 81h of Two-Plane Page Program). Custom shows the file vendor/model and decodes by the command list.

## Result

NAND Flash decode result

### Report columns

| Column                 | Content                                                                                                                                                                                                                         |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CE                     | CE group(s) the row belongs to, numbered from 0                                                                                                                                                                                 |
| Command                | Command name and opcode, e.g. `READ ID (90)`. Each command appears once: a following row that only carries more data of the same command leaves Command empty                                                                   |
| Row / Column / Feature | Every address cycle the host sent; the number of row and column cycles depends on the device (e.g. 2 column + 4 row) and is not truncated                                                                                       |
| D0–Dn, ASCII           | Data bytes, *Bytes per report row* bytes per row                                                                                                                                                                                |
| Error                  | Empty = no error. An R/B# busy period longer than the selected model's limit shows `<tParam> over spec (max <limit>)`, e.g. `tR over spec (max 24.90 us)`, on a red background. Busy time is the only timing the decoder judges |
| Information            | Measured busy time only, e.g. `tR: 40.00 us` (no `(Error)` suffix); a time beyond the counter range starts with `>`                                                                                                             |

Rows at the top of the report (Information column):

| Row                                                                                            | Meaning                                                                                                                                                                                                                                                                                    |
| ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `Device: <vendor> <part number>`                                                               | The model whose limits judge the busy times                                                                                                                                                                                                                                                |
| `(model index N out of range - using first part; busy limits may not match the real device)`   | The saved model position is past the end of the model list, so the first model is used and the Error column can report busy times that are within the real device's limits. Select the model again in Settings; OK without changing the model keeps the out-of-range position and this row |
| `Pin Auto-Detection Result`, `WE# polarity Auto: detected …` / `RE# polarity Auto: detected …` | WE# / RE# polarity is set to Auto and the detected polarity differs from a standard bus                                                                                                                                                                                                    |

Command names:

- `UNKNOWN (xx)` in the Command column is not an error: a model's command table cannot list every command, so an opcode the table lacks, or an incomplete sequence, shows `UNKNOWN (xx)` and the Error column stays empty.
- A standard ONFI command that the model's table lacks shows its ONFI 5.2 name, e.g. `Read Status Enhanced (78)`, instead of `UNKNOWN`. These commands have no busy limit.
- A multi-plane block erase shows one row per plane.
- Since 2.5.5 the decoder uses the same model list and selection rule as Settings, so command names and the number of `UNKNOWN` rows can differ from earlier versions.
- Since 2.5.6 the command statistics count each command once (continuation rows are not counted again).

## Limitations

- Live mode is not supported.
- ONFI NV-DDR (first generation, CLK + W/R#) is not supported; Toggle / ONFI DDR decodes the DQS-based interfaces.
- A file saved by an older version is upgraded when it is opened; Settings → OK saves it in the current format.

## See also

- [NAND Flash SCA — Decode settings](https://acute-technology-inc.github.io/support-docs/protocols/nand-flash-sca/index.md)
- [NAND Flash — Protocol Analyzer settings](https://acute-technology-inc.github.io/support-docs/protocol-analyzer/nand-flash/index.md)
- [NAND Flash — Measurement guide](https://acute-technology-inc.github.io/support-docs/solutions/nand-flash/index.md)
