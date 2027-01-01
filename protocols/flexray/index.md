# FlexRay

FlexRay is an in-vehicle network (ISO 17458) with two channels, A and B, each running at up to 10 Mbps. Frames are sent in a static segment, where every slot belongs to one node, and a dynamic segment, where nodes send on demand. The decode reads the communication-layer signals between the FlexRay controller and its transceiver: **TxD + TxEN**, or **RxD** (optionally with **RxEN**).

## Decode Settings

FlexRay Decode Settings

| Setting                         | Description                                                                                                                                                                                                                                                                                                                                                                                                               | Default                        |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ |
| **Decode mode** (Channel group) | **Communication Data (TxD):** two channels, the transceiver's **TxD** and **TxEN** (the frame is sent while TxEN is low). **Communication Data (RxD):** the transceiver's **RxD**, one channel; with **RxEN** checked, a second channel carries RxEN.                                                                                                                                                                     | Communication Data (RxD)       |
| **RxEN**                        | RxD mode only. Check it to add the RxEN channel.                                                                                                                                                                                                                                                                                                                                                                          | Cleared                        |
| **Auto detect Data Rate**       | Measure the bit rate from the signal. Clear it to select 2.5 / 5 / 10 Mbps or type a rate from 1 to 20 Mbps.                                                                                                                                                                                                                                                                                                              | Checked (manual value 10 Mbps) |
| **FlexRay Channel**             | Which channel's initial value the 24-bit frame CRC uses: **Channel A** (0xFEDCBA), **Channel B** (0xABCDEF) or **Auto**. With **Auto**, every frame is checked against both; the Information column shows `CRC Channel A (auto)` or `CRC Channel B (auto)` on the first frame that passes and again whenever the channel changes. A fixed channel that does not match the bus reports `Trailer CRC Error` on every frame. | Auto                           |
| **Show scale in the waveform**  | Show the bit scale on the decoded waveform.                                                                                                                                                                                                                                                                                                                                                                               | Cleared                        |

## Report

One frame starts a row; a payload longer than 8 bytes continues on the following rows, 8 bytes per row.

| Column           | Content                                                                                             |
| ---------------- | --------------------------------------------------------------------------------------------------- |
| **RPNCS**        | The five indicator bits in order: Reserved, Payload preamble, Null frame, Sync frame, Startup frame |
| **Frame Id**     | 11-bit frame ID                                                                                     |
| **Pay Len**      | Payload length in 2-byte words                                                                      |
| **HCRC(h)**      | 11-bit header CRC                                                                                   |
| **Cyc Cnt**      | Cycle counter, 0 to 63                                                                              |
| **D0..D7**       | Payload bytes, in the value format selected for the label                                           |
| **CRC(h)**       | 24-bit frame CRC, on the frame's last row                                                           |
| **DTS**          | `X` when the frame ends with a Dynamic Trailing Sequence (dynamic segment)                          |
| **ASCII(D0-D7)** | The row's payload bytes as text                                                                     |
| **Information**  | Error messages and notes, listed below                                                              |

| Information                                     | Meaning                                                                                                           |
| ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `Unable to detect TSS`                          | The low level at the frame start is not 3 to 15 bits long                                                         |
| `Unable to detect FSS`                          | The Frame Start Sequence after the TSS is missing                                                                 |
| `Unable to detect BSS`                          | A Byte Start Sequence is missing; the frame stops at that byte                                                    |
| `Unable to detect FES`                          | The frame ends before its CRC and Frame End Sequence are complete                                                 |
| `Header CRC Error`                              | The header CRC does not match                                                                                     |
| `Trailer CRC Error`                             | The frame CRC does not match the selected FlexRay Channel                                                         |
| `CRC Channel A (auto)` / `CRC Channel B (auto)` | FlexRay Channel is Auto: the channel whose CRC passed. Shown on the first such frame and when the channel changes |

## Result

FlexRay Communication Data (RxD) at 10 Mbps with FlexRay Channel set to Auto.

FlexRay Communication Data (RxD)
