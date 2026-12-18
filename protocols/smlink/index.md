# SMLink (System Management Link)

SMLink is the system-management link of Intel Platform Controller Hubs (PCH). The PCH provides two interfaces, SMLink0 and SMLink1, both controlled by the Intel CSME. SMLink0 mainly connects the integrated LAN PHY. SMLink1 connects an Embedded Controller (EC) or Baseboard Management Controller (BMC); on platforms with integrated USB-C it connects the USB-C PD controllers and re-timers, which alert the PCH through PMCALERT#. Each interface is an SMBus/I2C-compatible pair of a clock line (SMLCLK) and an open-drain data line (SMLDATA) and supports up to 1 MHz; Intel recommends 100 kHz for USB-C use (Intel 500 Series Chipset Family PCH Datasheet, Volume 1, 631119-007, section 25).

The decoder shows what is visible on SMLCLK and SMLDATA: START and repeated START, the 7-bit address, the R/W direction, the data bytes, ACK/NACK and STOP. It can also decode the active-low PMCALERT# / ALERT# line. Data bytes are shown as raw values; they are not interpreted as the registers, byte counts or commands of any particular device.

## Decode Settings

SMLink Decode Settings

| Setting                                      | What it does                                                                                                                                                                                                                                                                                                                                                                                                                                      | Default            |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ |
| **Decode active-low alert intervals**        | Decodes the **PMCALERT# / ALERT#** channel as an active-low alert. Adds an **Alert** row for the level at the start of the decode, for every assertion (low) and for every deassertion; the deassertion row carries the low time in ms and in samples. When cleared, the alert channel is not decoded.                                                                                                                                            | Cleared            |
| **Validate ACK/NACK and transaction ending** | Reports these errors in the **Error** column: **Address NACK**: the target does not ACK the address. **Unexpected data NACK**: a write byte is NACKed, or a read byte other than the last one is NACKed. **Read ended without master NACK**: the master ACKs the last read byte. **Incomplete transaction (missing STOP)**: the capture ends before STOP. When cleared, none of these is reported; the **ACK** column still shows every ACK/NACK. | Checked            |
| **Glitch filter**                            | Ignores pulses on SMLCLK and SMLDATA that are shorter than the number of samples set in **Pulse < … samples** (2–17).                                                                                                                                                                                                                                                                                                                             | Checked, 2 samples |

## Result

The report starts with two rows that are not bus traffic: **Capture** gives the measured SMLCLK rate in the **Information** column, and **Settings** gives the channel assignment and whether alert decoding and validation are on. After that, each address phase is one **Transfer** row; a phase started by a repeated START is its own row, marked `Repeated START` in the **Information** column.

| Column          | Content                                                                                            |
| --------------- | -------------------------------------------------------------------------------------------------- |
| **Type**        | `Capture`, `Settings`, `Transfer`, `Alert`, or `Error` (an error outside any transfer)             |
| **Address**     | 7-bit address in hex, e.g. `0x2C`                                                                  |
| **R/W**         | `Write` or `Read`                                                                                  |
| **Data**        | All data bytes of the phase in hex, separated by spaces                                            |
| **ACK**         | ACK/NACK of the address and of each data byte: `Addr:A D0:A D1:N` (`A` = ACK, `N` = NACK)          |
| **Error**       | Errors found by **Validate ACK/NACK and transaction ending**; the cell is red when it is not empty |
| **Information** | `Repeated START`, alert state and low time, measured rate                                          |

The figure below shows a three-byte write to 0x2C, a one-byte write to 0x44 followed by a repeated-START read of two bytes from 0x44, and one 40 µs alert pulse. The master NACKs the last read byte (`D1:N`), which is the normal end of a read.
