# IPMB (Intelligent Platform Management Bus)

IPMB is the management bus that carries IPMI messages between the intelligent devices of a platform: the BMC, power-supply controllers, front-panel controllers, backplane controllers. Intel defined it in the IPMB Communications Protocol Specification v1.0 as a subset of I2C: 100 kbps, **Master Write transactions only**, one slave address per transaction, no repeated START.

One message is one I2C write transaction, START to STOP. The first byte on the wire is the I2C address byte, so it is the **destination** of the message.

|        | Request                  | Response                          |
| ------ | ------------------------ | --------------------------------- |
| Byte 1 | rsSA (responder address) | rqSA (requester address)          |
| Byte 2 | netFn (even) / rsLUN     | netFn (odd) / rqLUN               |
| Byte 3 | chk1                     | chk1                              |
| Byte 4 | rqSA                     | rsSA                              |
| Byte 5 | rqSeq / rqLUN            | rqSeq / rsLUN                     |
| Byte 6 | Command                  | Command                           |
| Byte 7 | Data (0 or more bytes)   | Completion Code                   |
| then   | chk2                     | Data (0 or more bytes), then chk2 |

- netFn is the upper 6 bits of byte 2 and the LUN the lower 2 bits. An **even** netFn is a request, an **odd** one is a response.
- **chk1** covers the address byte and byte 2. **chk2** covers everything between chk1 and itself, so it does **not** include either address. Each is the two's complement of the byte sum: a covered range plus its checksum sums to zero.
- Command names, NetFn names and Completion Codes come from IPMI v2.0, to which IPMB 1.0 defers their definition.
- A **Broadcast** message, used for Broadcast Get Device ID, is prefixed with the general-call address `00h`; the next byte is then the responder's address.

## Decode Settings

Decode Settings

| Setting                | What it does                                                                                                                                                                                                                                                                                                | Default    |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| **SCL**, **SDA**       | The two I2C signals.                                                                                                                                                                                                                                                                                        | CH 0, CH 1 |
| **Flag out-of-spec**   | A message that takes longer than 20 ms from START to STOP (IPMB 1.0 Table 4-1, T1) is reported as a fault in the **Information** column. When the measured SCL rate is above 100 kHz, the report header gets a note; it is a note and not an error, because the traffic on a faster bus can be well formed. | checked    |
| **Show I2C bus layer** | Draw the underlying I2C blocks (START, repeated START, acknowledge, STOP) in the waveform area next to the IPMB blocks.                                                                                                                                                                                     | checked    |
| **Show R/W field**     | Show each address as a 7-bit value plus the R/W bit instead of the 8-bit byte. For example the byte `56h` is shown as `2Bh W`. Only the display changes.                                                                                                                                                    | unchecked  |
| **Write / Address**    | The color of the address blocks. Colors for NetFn, Seq, Command, Completion Code and Data are set beside it.                                                                                                                                                                                                | per field  |

- The display type of the label (Hex, Dec, Oct, Bin, ASCII) applies to every value, in the waveform area and in the report. An address carries its radix as a suffix: `h` for hex, `o` for octal, `b` for binary; decimal and ASCII have none.
- The colors of the checksum blocks in the waveform area are fixed: green when the checksum matches, red when it does not.
- A **read** (the address byte's lowest bit is 1) is drawn in red. IPMB uses writes only, so a read on the bus is not an IPMB message. The color cannot be changed.

## Result

Requests and responses: one row per message

The first rows of every report describe the decode:

| Row  | Example                            | Meaning                                                                                                                                                                                         |
| ---- | ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | `SCL Clock: 100 kHz (measured)`    | The clock rate measured from the capture's own edges. `none - no full byte` means the capture holds no complete byte to measure between. During a live session it reads `not measured in live`. |
| 2    | `IPMB 1.0 frame / IPMI v2.0 names` | The documents the framing and the names come from.                                                                                                                                              |
| then | `Above 100 kHz (IPMB 1.0 1.11)`    | Only when **Flag out-of-spec** is checked and the measured rate is above 100 kHz.                                                                                                               |

Each message is one row:

| Column               | Content                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Type**             | `Request`, `Response`, `Broadcast`, or `Non-IPMB` for a transaction that is not an IPMB message.                                                                                                                                                                                                                                                                                                                                              |
| **Dest**, **Source** | The node the message is for and the node it came from, with the radix of the label, each followed by its LUN: `56h:0`. The destination's LUN is the lower 2 bits of the netFn byte, the source's the lower 2 bits of the Seq byte.                                                                                                                                                                                                            |
| **NetFn**            | The netFn value and its name, for example `06h Application`.                                                                                                                                                                                                                                                                                                                                                                                  |
| **Seq**              | The requester's sequence number. A retry keeps the same Seq.                                                                                                                                                                                                                                                                                                                                                                                  |
| **Command**          | The command code and its name, for example `01h Get Device ID`. A code that is not in IPMI Table G-1 (OEM and newer codes) is shown as the number only. A trailing alias in the table, such as "(a.k.a. 'Event Message')" or "(optional)", is left out.                                                                                                                                                                                       |
| **Completion**       | The Completion Code and its meaning, on responses only. A non-zero code is the responder's answer; it is not reported as an error.                                                                                                                                                                                                                                                                                                            |
| **Data**             | The payload. A long payload continues on further rows; the number of bytes per row depends on the radix (8 in hex).                                                                                                                                                                                                                                                                                                                           |
| **Information**      | A fault comes first and turns the cell red: an address or byte that was not acknowledged, a message longer than 20 ms, or a checksum that does not match (`chk1 mismatch`, `chk2 mismatch`). Notes follow, after `;`: why a transaction is Non-IPMB, a message that ends early, a command that is not in the table, a reserved netFn, a broadcast. For example `Byte NACK by target; Msg ends before chk2`. A row with notes only is not red. |

A checksum mismatch, an address nobody acknowledged, and a read

### What counts as an IPMB message

IPMB uses write transactions only, and other I2C devices may share the bus, so each transaction is classified:

| Transaction                                          | Type                           | Note                                                                            |
| ---------------------------------------------------- | ------------------------------ | ------------------------------------------------------------------------------- |
| A write with 6 or more bytes after the address       | Request / Response / Broadcast | The checksums are judged and a mismatch is shown as a fault in **Information**. |
| A write with 2 to 5 bytes whose chk1 verifies        | Request / Response             | `Msg ends before chk2`. Not a fault: a capture cut short is not a bus fault.    |
| A write with 2 to 5 bytes whose chk1 does not verify | Non-IPMB                       | `Not IPMB: short - chk1 fails`.                                                 |
| A write with exactly one data byte                   | Non-IPMB                       | `Not IPMB: 1 data byte`.                                                        |
| A write with no data bytes                           | Non-IPMB                       | `Addr only - no data bytes`.                                                    |
| A read, or a transaction with a repeated START       | Non-IPMB                       | `Not IPMB: Rd (IPMB is Wr only)` / `Not IPMB: repeated START`. Not a fault.     |

A Non-IPMB row shows its bytes in **Data**. A read is also marked by a red **Dest** cell.

### Waveform blocks

| Block                      | Content                                                                                                      |
| -------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `Dest:`, `Addr:`, `Bcast:` | The address byte. `Dest` for a message, `Addr` for a Non-IPMB transaction, `Bcast` for the broadcast prefix. |
| `NetFn:`, `Seq:`           | The upper 6 bits of the netFn byte and of the Seq byte.                                                      |
| `LUN:`                     | The lower 2 bits of the same byte, as a block of its own.                                                    |
| `Src:`                     | rqSA or rsSA.                                                                                                |
| `Cmd:`, `CC:`              | The command code and the Completion Code.                                                                    |
| `CHK1:`, `CHK2:`           | The checksums, green or red.                                                                                 |
| value only                 | A data byte.                                                                                                 |

### When SCL and SDA are the wrong way round

A capture with the two probes exchanged decodes to nothing. The report then says so and names what to change:

```
SCL Clock: none - no full byte
SCL/SDA swapped? SDA edges > 2x
Swap SCL and SDA in Ch settings
```

The decode does not exchange the channels itself. The note appears only when no byte was decoded at all and the data line carries more than twice the edges of the clock line.

### Limitations

| Item                                                      | Behavior                                                                                                       |
| --------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Live session                                              | A message is decoded once, when its STOP arrives, and is not revised afterwards. The SCL rate is not measured. |
| Bridge messages (netFn `02h`/`03h`)                       | The Send Message payload is shown as data; the message inside it is not decoded.                               |
| Group Extension (netFn `2Ch`/`2Dh`)                       | The command is shown as a number; the group code is not interpreted.                                           |
| Request and Response matching, response time, Seq retries | Not reported.                                                                                                  |
