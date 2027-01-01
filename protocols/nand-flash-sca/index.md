# NAND Flash SCA (NAND Flash Separate Command Address)

NAND Flash SCA (Separate Command Address) decodes NAND Flash traffic when **Command/Address use a dedicated CA bus**, unlike classic CLE/ALE sharing the data bus in [NAND Flash](https://acute-technology-inc.github.io/support-docs/protocols/nand-flash/index.md). The plugin family is shared, but channel labels, Analysis Mode, and SCA Header are SCA-specific.

Wrong **Analysis Mode**, CA/CLK wiring, or **Channel Phase Delay** mis-decodes commands, addresses, or data. For channel-prefix differences, see [Settings](https://acute-technology-inc.github.io/support-docs/protocols/settings/index.md).

## Decode Settings

NAND Flash SCA Decode Settings

- **Device Width:** **x8** only; **x16** is disabled. ONFI 5.2 defines the SCA data bus as DQ[7:0].
- **I/O Quick Setup/I/O User Defined:** Quick Setup only needs I/O0 (LSB); other I/O channels auto-expand. User Defined opens a dialog for each I/O channel. Default is **I/O Quick Setup**.
- **Channel:** Assign SCA signals to logic analyzer channels (channel numbers omitted from Defaults).
  - **I/O0 (LSB)/I/O range:** Data lines DQ0 to DQ7.
  - **CA_CE:** Chip Enable group. Use **…** to open **CA_CE Groups** (below) for multiple CE channels.
  - **CA[1]/CA\[0\]:** Command/Address bus bits.
  - **CLK:** CA clock.
  - **DQS/DQS2:** Data strobes. SCA is x8 only, so only DQS is used; the DQS2 option and its channel are disabled (grayed out).
  - **RE/R/B:** Read Enable and Ready/Busy.
- **Analysis Mode:** **CA Only** (CA/SCA packets only), **DQ Only** (data path only), or **CA + DQ** (CA packets plus data). Default is **CA + DQ**: a new label decodes both the CA and the DQ bus.
- **SCA Header:** Opens SCA Decode Reference (below) to map Header 0x0–0xF to Kind and decode method. The button is always shown; it has no effect when Analysis Mode is **DQ Only**.
- **Channel Phase Delay:** CA sample-phase sliders for **CA[1]**/**CA[0]**. Default: **CA[1] + 0**, **CA[0] + 0** (shown in ns when sample rate is known).
- **Data Out Cycles (tREA/tDQSQ):** Read-data delay. Default is **tREA + 15.0 ns**, **tDQSQ + 0.0 ns** (shown in ns when sample rate is known). Adjust if sampling on transitions yields bad values.
- **Options:**
  - **Hide Items:** Show/hide report items by condition; use **…** after checking. Field enabled (Enable) when checked. Default is **unchecked**.
  - **Show Erase Count:** Show Erase command/address statistics. Field enabled (Enable) when checked. Default is **unchecked**.
  - **Auto-fill Address Commands:** Auto-fill report Address fields. Field enabled (Enable) when checked. Default is **unchecked**.
  - **SCA Advanced Report:** More detailed SCA report output. Always shown; in an Analysis Mode it does not apply to, it has no effect (e.g. **DQ Only**: the report is the same with it on or off). Field enabled (Enable) when checked. Default is **unchecked**.
- **Device information:**
  - **Vendors:** Select a matching or command-compatible vendor; Custom builds a command table (see [NAND Flash](https://acute-technology-inc.github.io/support-docs/protocols/nand-flash/index.md)). Default vendor is **Hynix**. Changing the vendor selects its first model; Device Width stays **x8** and Analysis Mode is not changed.
  - **Model:** Supported spec/model list. Default is the first model in the list. Clicking a model also replaces tREA and tDQSQ with the model's own values when the model lists them; adjust **Data Out Cycles** after you pick the model.
- **Bytes per report row:** 8/16/24/32. Default is **16**.

### CA_CE Groups

Open with **…** next to CA_CE. Assign Channel and Used for CE0–CE7. **Group 1 (primary CA_CE) is always enabled**; other groups are enabled (Enable) when Used is checked. Default: only Group 1 enabled; other group channels are 0.

### SCA Header (SCA Decode Reference)

Opens from **SCA Header**. Maps Header **0x0–0xF** to **Kind (CA Packet Type)** and decode method (Output/Input/VSP/Reserved). Saved as `sca_decode_reference.txt` in the work directory; **Restore Default** reloads the built-in table (e.g. 0x0 = CA Data Output/Output, 0x2 = Command/Input, 0x8 = CA Data Input/Input).

Shared Custom command tables (`AqNFCustom.txt`) are described under [NAND Flash](https://acute-technology-inc.github.io/support-docs/protocols/nand-flash/index.md).

## Report

The report ends with an **Error** column followed by **Information**.

| Column      | Content                                                                                                                                                                                                                                         |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Error       | Empty = no error. `<tParam> over spec (max <limit>)` (e.g. `tR over spec (max 24.90 us)`) when an R/B# busy period exceeds the selected model's limit; `Incomplete Packet` when CA_CE# goes high before a CA packet is complete. Red background |
| Information | Measured busy time only, e.g. `tR: 40.00 us`; a time beyond the counter range starts with `>`                                                                                                                                                   |

Rows at the top of the report (Information column): `Device: <vendor> <part number>` names the model whose limits judge the busy times; `(model index N out of range - using first part; …)` means the saved model position is past the end of the list and the first model is used (select the model again in Settings); `Pin Auto-Detection Result` and `RE# polarity Auto: detected …` appear when RE# polarity is Auto and the detected polarity differs from a standard bus. `UNKNOWN (xx)` in the Command column is not an error.

## Limitations

- Live mode is not supported.

## See also

- [NAND Flash — Decode settings](https://acute-technology-inc.github.io/support-docs/protocols/nand-flash/index.md)
- [NAND Flash — Trigger settings](https://acute-technology-inc.github.io/support-docs/trigger/nand-flash/index.md)
- [NAND Flash — Protocol Analyzer settings](https://acute-technology-inc.github.io/support-docs/protocol-analyzer/nand-flash/index.md)
- [NAND Flash — Measurement guide](https://acute-technology-inc.github.io/support-docs/solutions/nand-flash/index.md)
