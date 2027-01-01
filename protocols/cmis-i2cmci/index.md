# CMIS (I2CMCI) (Common Management Interface Specification, I2C variant)

CMIS is the management interface of pluggable optical modules, maintained by the [OIF](https://www.oiforum.com/). A host reads a module's identity, temperature, supply voltage, and the applications it supports, and writes configuration and firmware through it; QSFP-DD and OSFP modules are managed this way. CMIS defines two Management Communication Interface variants, and this decode handles **I2CMCI**, the I2C one: two wires, SCL and SDA, with the device address fixed at 1010000b so that the control byte is always A0h for a write or A1h for a read. Module memory has Lower Memory at 00h–7Fh that is never paged, plus Upper Memory at 80h–FFh whose contents depend on the page and bank selected by an earlier transaction.

## Decode Settings

Decode Settings

| Setting                         | What it does                                                                                                                                                                                                                                                                                                                                                                  | Default         |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| **SCL**, **SDA**                | The two I2C signals.                                                                                                                                                                                                                                                                                                                                                          | CH 0, CH 1      |
| **ModSelL**                     | The checkbox adds the module-select line to the label; the box beside it sets its channel. The decode samples the line but does not use its level, so the report is the same with or without it.                                                                                                                                                                              | Unchecked, CH 2 |
| **ModSelL is active high**      | Available only while **ModSelL** is checked; grayed out otherwise. ModSelL is active low by the specification's own naming. Check this only if the probe sits after an inverting buffer. It has no effect on the report today, because the level is not used.                                                                                                                 | Unchecked       |
| **View**                        | Which analysis layer this label shows. **Transaction** is one row per CMIS register access. **Field** is one row per named field of the memory map. This selects what is *shown*, not what is decoded; to see both at once, add the decode twice, one per view.                                                                                                               | Transaction     |
| **Auto-detect swapped SCL/SDA** | CMIS fixes the I2C address, so "is the byte after every START A0h or A1h" is a stronger test than a checksum. When the pair is swapped the decode corrects it and **says so in the report header**; when there is too little traffic to decide, the header says that instead of guessing.                                                                                     | Checked         |
| **Show I2C bus layer**          | Draw the underlying I2C transport (address, read/write bit, acknowledge, and data blocks) in the waveform area. A label row cannot show two layers at once, so with this on the waveform is the transport picture and the CMIS reading is in the report; with it off the CMIS layer has the row to itself. The Field view overrides this and always hides the transport.      | Checked         |
| **Flag out-of-spec accesses**   | Add a report line when the measured SCL rate is above the 1 MHz maximum of the specification's own timing section. Note that the module's MciMaxSpeed advertisement has a code for up to 3.4 MHz, so the two parts of the specification disagree and a real module may run faster than 1 MHz. The rate is always measured and always printed; this option only adds the note. | Checked         |

## Result

Transaction view: one row per CMIS register access

The first rows of every report state what the decode determined before any traffic: the **measured SCL clock**, the **view**, and the **wiring** verdict.

**Transaction view** gives one row per CMIS register access: **Op**, **Bank**, **Page**, **Byte(h)**, **Len**, **Data(h)**, **ACK**, **Error**, and **Information**. A random read is two I2C transactions (an address write, a repeated START, then the read), but it is one CMIS access, so it is one row.

**What the colors say.** Direction is itself a color: a write and a read are painted differently, so a capture's read/write pattern reads at a glance. The acknowledge block has three states, and only one of them is a fault:

| Color             | Meaning                                                                                                         |
| ----------------- | --------------------------------------------------------------------------------------------------------------- |
| Green             | ACK: the byte was acknowledged.                                                                                 |
| Red               | The byte was **refused**. The same red the report's Error column uses, so both displays agree.                  |
| Peach (`#FDE2C8`) | The NACK that ends a normal read. The initiator sends it on purpose: **not a fault**, and deliberately not red. |

Every other block takes the color of its field: frame (START / repeated START / STOP), byte address, data, and the resolved page and bank.

Field view: one row per named field

**Field view** names the bytes. A field wider than one byte is one row: `TempMonValue` at 00h:14-15 is a signed 16-bit value in 1/256 degree steps, so `22h 80h` reads **34.5 C** and neither byte alone is a temperature. Voltages use the engineering prefix that keeps the digits in front of you: `3.3 V`, `1.7 mV`, `100 uV`.

Only **Lower Memory (00h–7Fh)** is named. It is never paged, so its meaning is the same whatever page is selected. Upper Memory depends on the page, and this release does not carry the per-page tables, so those bytes are shown with their address and value.

### Bank and Page have three states

| Shown     | Meaning                                                                                                             |
| --------- | ------------------------------------------------------------------------------------------------------------------- |
| *(blank)* | No address appeared on the bus at all: a current-address read, or an access whose control byte was not acknowledged |
| `-`       | Lower Memory, which is **never paged**                                                                              |
| `?`       | Upper Memory, but **no page select has been seen**: genuinely unknown                                               |

`?` is not a failure. An I2CMCI transaction carries only a byte address; which page it belongs to was decided by an earlier transaction. If that transaction is not in the capture, the page is unknown. The decode does not assume 00h, and those bytes are not named while it is.

### Error and Information

The **Error** column shows one of exactly three messages:

| Message                         | Meaning                                                                                                                                                                                                                                                                                                                              |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `Control byte not A0h/A1h`      | Not CMIS traffic. CMIS fixes the device address at 1010000b, so the control byte can only be A0h (write) or A1h (read). The decode stops interpreting and resyncs at the next STOP; the bytes are still shown raw, marked `Not CMIS traffic - payload not decoded`, so the report and the waveform agree about what was on the wire. |
| `Control byte not acknowledged` | The module did not answer its own address: absent, unpowered, or not selected by ModSelL on a shared bus.                                                                                                                                                                                                                            |
| `Data byte not acknowledged`    | A byte of a **write** was refused by the module.                                                                                                                                                                                                                                                                                     |

Everything else is in **Information**:

| Message                                  | Meaning                                                                                                                      |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `Read terminated by NACK`                | The initiator NACKs the last byte of every read on purpose. **Every correct read ends this way.**                            |
| `Page unknown - waiting for page select` | The page this access belongs to was decided by an earlier access that is not in the capture. The decode does not assume 00h. |

## Notes

- **Data column.** The payload is shown 16 bytes per row, matching the memory map, so a whole-page read renders as 8 rows of 16.
- **Live mode is partial.** An I2CMCI transaction carries only a page-local byte address, so page and bank come from an earlier transaction that may already have scrolled out of the live window. While that is the case, **the page and bank of Upper Memory (80h–FFh) are reported as `?`, and those bytes are not named**. The Field view can only name Lower Memory there. Both recover as soon as a page select is observed. Lower Memory is never paged and is therefore fully decoded in live mode at all times.
- **The live report header.** In live mode the report header is written before any traffic arrives, so **the SCL rate is not measured** (it reads `not measured in live mode`, and the over-the-SCL-maximum note does not appear), and **the SCL/SDA wiring check is based on the first 32 START conditions of the session** rather than on the whole capture.
- **Firmware update (CDB) is not decoded in this release.** The CDB command block of the specification's chapter 9 is not interpreted; its traffic still appears as ordinary reads and writes.
- **Capture depth.** A non-volatile write can hold the bus off for up to 80 ms, and a module may stretch the clock for up to 500 µs. A firmware update is therefore far longer than a typical capture buffer. Use **live mode** for those, not a one-shot capture.
- **ModSelL.** Without it, a transaction on a bus shared by more than one module cannot be attributed to one of them; the decode still reads the traffic, it just cannot say which module answered.
