# CMIS (SPIMCI) (Common Management Interface Specification, SPI variant)

CMIS is the management interface of pluggable optical modules, maintained by the [OIF](https://www.oiforum.com/). A host reads a module's identity, temperature, supply voltage, and the applications it supports, and writes configuration and firmware through it. CMIS defines two Management Communication Interface variants, and this decode handles **SPIMCI**, the SPI one, with four wires (CSn, CLK, IOTI, and IITO), used by co-packaged optics where the I2C variant's two wires cannot carry the required rate. SPIMCI is **full duplex**: IOTI and IITO are two independent one-bit streams running in opposite directions, both sampled on the same clock edge. Every transaction carries its own bank, page, and byte address in its header, so unlike the I2C variant a transaction can be read on its own without knowing what came before it.

## Decode Settings

Decode Settings

| Setting                                            | What it does                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Default                |
| -------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| **CSn**, **CLK**, **IOTI (MOSI)**, **IITO (MISO)** | The four SPI signals: chip select, the clock, and the two data lines. IOTI carries host-to-module data (MOSI), IITO carries module-to-host data (MISO).                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | CH 0, CH 1, CH 2, CH 3 |
| **View**                                           | Which analysis layer this label shows. **Transaction** is one row per bus transaction. **Field** is one row per named field of the CMIS memory map, so a two-byte temperature reads as one value instead of two unrelated bytes. This selects what is *shown*, not what is decoded; to see both at once, add the decode twice, one per view.                                                                                                                                                                                                                                                                                 | Transaction            |
| **CSn active / CLK idle**                          | These describe the *probe*, not the protocol. Each offers **Auto**, **Low**, and **High**. The specification fixes CSn active low and the clock idling low, so **Low** is the specification's choice; set **High** only when the probe sits after an inverting buffer.                                                                                                                                                                                                                                                                                                                                                       | Auto for both          |
| **Flow Control**                                   | How many bytes the flow control phase occupies: **Auto**, or a fixed length from **1** to **15** bytes. The specification says the module announces this and that it depends on the configured bus speed, so it is **not visible on the wire**. **Auto** assumes the specification's minimum of 2 and reconciles that against the transaction length when chip select is released; when the two disagree the report names *both* readings (a longer flow control phase, or a chip select held open) instead of picking one and presenting shifted data as fact. Pick a fixed value when you know what the module advertises. | Auto                   |
| **Auto-detect swapped IOTI/IITO**                  | The clock carries far more edges than any data line, which makes the wiring testable without knowing the traffic. When the data pair is swapped the decode corrects it and **says so in the report header**. A CSn/CLK mix-up is reported rather than repaired, because it usually means the whole probe order is wrong. A capture too short to decide is left alone and nothing is claimed either way.                                                                                                                                                                                                                      | Checked                |

## Result

Transaction view: one row per bus transaction

The first two rows of every report state what the decode determined before reading any traffic: the **measured clock rate**, and the **wiring** verdict: whether the probe pair was found correct, was corrected, or could not be judged from this capture.

Both views share one set of columns (**Op**, **Bank**, **Page(h)**, **Byte(h)**, **Len**, **Ack**, **Data(h)**, **Field**, **Value**, **Error**, and **Information**), and the view decides which of them are filled. A column whose heading ends in `(h)` is always hexadecimal; **Data(h)** follows the Value Type setting and its heading changes with it.

**Transaction view** gives one row per transaction and fills everything up to **Data(h)**, leaving **Field** and **Value** empty.

Field view: one row per named register field

**Field view** names the bytes. A read of two bytes at 00h:0Eh is one row reading `TempMonValue` and `34.5 C`, not two rows of hex: a signed 16-bit value in 1/256 degree steps, of which neither byte alone is a temperature.

Only **Lower Memory (00h–7Fh)** is named. That region is never paged, so it means the same thing whatever page is selected. Upper Memory depends on the page and this release does not carry the per-page tables, so those bytes appear as `(unnamed)` with their address and value.

Each transaction's field rows are followed by one **summary row** carrying its **Len** and **Ack**. The verdict belongs to the transaction, not to any one field inside it, so it is shown once rather than repeated on every row.

### A named field does not always have a value

Two different things leave the value empty, and the report distinguishes them:

- The field arrived **in full** but the decode does not translate it. `SFF8024Identifier` is the example; its code table lives in SFF-8024, which this release does not implement, so the raw byte is shown and no meaning is claimed.
- The field was **cut short** by the end of the transaction or the end of the capture. Half of a two-byte signed value is not a number, so the name is shown and the value is left empty rather than filled in from one byte.

### Error and Information

The **Error** column shows one of exactly two messages, because there are only two bus faults:

| Message                                    | Meaning                                                                                                                                                                                      |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Flow control byte is neither 00h nor FFh` | The flow-control phase carried a byte the specification does not define. Either the target is misbehaving or the assumed flow-control length is wrong; see **Flow Control** in the settings. |
| `STOP off an 8-bit boundary (ABORT)`       | Chip select was released part-way through a byte. The specification calls that an ABORT, and the transaction is discarded.                                                                   |

Everything else is **Information**: a busy target that NACKed, a chip select held open past the length the header announced, or a capture window that closed mid-access.

## Notes

- **All four channels are required.** There is no single-wire or three-wire mode, and the two data lines are independent: a transaction's command travels on IOTI while the target's answer travels on IITO at the same time.
- **Sampling.** Data changes on the falling clock edge and is sampled on the rising edge (SPI mode 0), on both data lines at once.
- **The flow control length is not on the wire.** It comes from the module's own advertisement and the configured bus speed, neither of which a capture contains. See the Flow Control setting above.
- **Addresses wrap inside a 128-byte segment.** A transaction that runs past 7Fh continues at 00h, and one that runs past FFh continues at 80h, and it does not carry on into the next page. Pages that use automatic page increment are an exception the bus does not reveal, so on such a page a long transaction is named against the wrong addresses.
- **Data column.** The payload is shown 16 bytes per row, matching the memory map, so a whole-page read renders as 8 rows of 16.
- **Firmware update (CDB) is not decoded in this release.** The CDB command block still appears as ordinary reads and writes.
- **Live mode is fully supported.** Every SPIMCI transaction carries its own bank, page and byte address, so nothing depends on traffic that may already have left the live window.
