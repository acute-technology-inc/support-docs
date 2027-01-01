# UBM (Universal Backplane Management, SFF-TA-1005)

UBM is the storage-backplane management interface defined by [SNIA](https://www.snia.org/) in SFF-TA-1005. A host uses a two-wire sideband — SCL and SDA — to ask a **UBM Controller** on the backplane about each **DFC** (Drive Facing Connector): whether a drive is present, whether it is SAS or PCIe, how power and PERST# are managed, and how the status LEDs should behave.

Three kinds of device share that sideband, and **only the first has an address fixed by the specification**:

| Device                                                      | Address                                                                | Source     |
| ----------------------------------------------------------- | ---------------------------------------------------------------------- | ---------- |
| **UBM FRU** (an EEPROM holding the backplane's description) | `AEh` write, `AFh` read                                                | §3         |
| **2Wire Mux**                                               | `E0h`–`EFh`                                                            | §4.5       |
| **UBM Controller**                                          | **not fixed** — chosen by the backplane vendor and recorded in the FRU | §5.3.2.2.1 |

The specification also defines **two frame formats, and they are different protocols rather than variants of one**. A §5.1 FRU access is an ordinary EEPROM transaction and carries **no transaction checksum**; a §6.1 Controller command carries a command checksum on the write and a read checksum on the reply.

## Decode Settings

Decode Settings

| Setting                                       | What it does                                                                                                                                                                                                                                                                                                                                                                                                  | Default                   |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------- |
| **SCL**, **SDA**                              | The two sideband signals of §4.1 Table 4-1. Both are mandatory; UBM has no phase option because 2Wire has no CPOL/CPHA.                                                                                                                                                                                                                                                                                       | CH 0, CH 1                |
| **View**                                      | Which analysis layer this label shows. **Transaction** is one row per UBM transaction; **Field** is one row per named field of the payload. This selects what is *shown*, not what is decoded — to see both at once, add the decode twice, one per view.                                                                                                                                                      | Transaction               |
| **Learn controller address from the UBM FRU** | Read the FRU content in the capture, follow the IPMI record chain to the Overview Area, and take the UBM Controller address from it. The report header states which source was used.                                                                                                                                                                                                                          | checked                   |
| **Controller address**                        | The 8-bit address to treat as the UBM Controller, for captures that contain no FRU read. Enabled only when ticked, and it overrides the learned value.                                                                                                                                                                                                                                                        | unchecked                 |
| **Flag out-of-spec accesses**                 | Add a line to the report header when the measured SCL rate is above 400 kHz. That is the UBM Controller rate of Appendix C item 1, which is *informative*: SFF-TA-1005 sets no mandatory bus rate, so a faster bus is outside the envelope UBM was written for rather than in breach of a requirement. It is therefore a note and never an error, and the traffic on such a bus may be perfectly well formed. | checked                   |
| **Show I2C bus layer**                        | Draw the underlying transport — START, repeated START, acknowledge, STOP — in the waveform area alongside the UBM blocks.                                                                                                                                                                                                                                                                                     | checked                   |
| **Color**                                     | One palette slot each for Start/Stop, Target, Read, Command, Data, Field and Value. The checksum verdict is **not** here: it is fixed green for pass and red for fail, so that a verdict can never be configured into invisibility.                                                                                                                                                                           | per protocol              |
| **Range**                                     | Which part of the buffer to decode.                                                                                                                                                                                                                                                                                                                                                                           | Buffer Head → Buffer Tail |

## Result

Transaction view — one row per UBM transaction

Every report opens with what was **measured**, then with how it was **read**:

| Row  | Example                                           | What it tells you                                                                                                                                                                                                                                                                                                          |
| ---- | ------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | `SCL Clock: 101.8 kHz (measured)`                 | The clock frequency taken from the capture's own edges — never the figure in any setting. A bus running at a rate nobody expected is the single most common reason a decode looks wrong, and this is where it shows. `not detected - no complete byte` means the capture contains no acknowledged byte to measure between. |
| 2    | `View: Transaction / Flag out-of-spec accesses`   | The view the rows below were built for, and any non-default toggle that is on. Two reports from the same capture, one per view, are otherwise indistinguishable on paper.                                                                                                                                                  |
| then | `UBM Controller address learned from the UBM FRU` | Where the UBM Controller address came from — "UBM Controller C0" means something different when it was read out of the FRU than when it was typed into the settings.                                                                                                                                                       |

Further header lines appear only when they apply: a failed FRU header checksum, a Field view with nothing to show, and the 2Wire Mux note below.

**Transaction view** gives one row per UBM transaction: **Target**, **R/W**, **Command**, **Len**, **Data**, **Checksum**, **Error** and **Information**. A Controller read is two bus phases — a write of the command, a repeated START, then the read — and each phase is its own row, because each carries its own address and its own checksum.

Field view — a controller command broken into its named fields

**Field view** gives one row per named field, with **Command**, **Field** and **Value**. Two bytes of `33h Capabilities` become eleven rows: `35h 05h` says nothing on its own, while `2WIRE_RESET# Operation = 3h Slave Reset + FRU + Controller + Mux` says what the backplane can do. Target and R/W are left blank here on purpose — the subject of this view is what the bytes *mean*, and the address is already on every row of the other view.

### The DFC Status and Control Descriptor, and the SES-4 element inside it

`40h DFC Status and Control Descriptor` is the command that carries what an operator usually wants: which drive is installed, and what the enclosure is saying about it. Its first two bytes are UBM's own — Drive Type Installed, Bifurcate Port, PCIe Reset, DFC Change Count — and the **last four are a SES-4 Array Device Slot element, reproduced verbatim**. SFF-TA-1005 does not restate what those bits mean; it points at SES-4, so the decode reads them from SES-4 (Table 74).

Field view names all of them, which is the difference between eight hex digits and an answer:

| Field                                                               | What it tells you                                                                                                                                     |
| ------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SES Element Status Code`                                           | The slot's overall verdict, as a code *and* its name — `2h Critical` and `5h Not Installed` look alike as digits and mean completely different things |
| `SES IDENT`, `SES FAULT REQSTD`, `SES FAULT SENSED`                 | Which indicator the enclosure asked for, and which one it believes — an LED lit on the wrong bay is visible here                                      |
| `SES REBUILD/REMAP`, `SES IN CRIT ARRAY`, `SES IN FAILED ARRAY`     | What the array thinks this slot is doing                                                                                                              |
| `SES DO NOT REMOVE`, `SES APP CLIENT BYPASSED A/B`, `SES HOT SPARE` | Why a slot that looks healthy is not being used                                                                                                       |

Without this view those four bytes are two hex columns, and the LED and fault reporting that UBM exists to carry cannot be read off the capture at all.

Field view over the UBM FRU — the 256-byte image broken into its IPMI and UBM records

The same view reads the **UBM FRU's own content**. A FRU access carries no command byte, so the Command column names the *area* the field belongs to — `FRU Common Header`, `FRU MultiRecord Header`, `UBM Overview Area` or `UBM Port Route Info Descriptor` — rather than a command.

Where each area begins is read out of the FRU itself: the Common Header gives the MultiRecord area's offset, and each record's length gives where the next one starts. The decode follows that chain across **all** the FRU reads in the capture, which is what makes the result the same whether the host read the FRU in one go or in pieces — Appendix C item 2 recommends reading it as 8 × 32 bytes, so a single 7-byte route descriptor is routinely split across two transactions.

Fields whose stored number is not the thing it names are expanded, because that is where this view earns its place: a Link Width of `0h` is **1 lane**, a Maximum Power of `0` is **no limit**, an area offset of `1` is **byte 8**, a DFC index of `FFh` means **no DFC is routed here**, and `UBM FRU Invalid = 0` means the FRU is **valid**.

Only bytes that were actually captured are reported. A capture containing the first eight bytes of the FRU gets the Common Header and nothing else — every offset and length further in is read out of bytes that are not there, so nothing is assumed for them.

Overview Area bytes that SFF-TA-1005 R1.3 marks *Reserved* are left unnamed, even though at least one vendor implementation defines fields there.

### When SCL and SDA are the wrong way round

A 2Wire capture with the two probes exchanged decodes to nothing: the clock edges arrive on the data line, so no byte is ever framed. The decode does not correct this for you - it says so, and names what to change:

```
SCL Clock: not detected - no complete byte
SCL and SDA may be swapped - SDA carries far more edges than SCL
No byte was decoded - exchange SCL and SDA in the Channel setting
```

Fix it in the **Channel** group of the Decode Settings dialog by exchanging the two selectors. The probes may well be on the right pins with the two channels simply assigned the wrong way round.

The note is only ever raised on a capture where **no byte was decoded at all**, and only when the data line carries more than twice the edges of the clock line. On a working bus SCL toggles twice per bit while SDA changes at most once, so a capture that decoded anything cannot produce this message. A capture with no signal in it does not produce it either: a ratio measured from a handful of edges means nothing, so below 64 edges the decode says nothing rather than guessing.

### A 2Wire Mux channel that cannot be attributed

§4.5 puts a mux's channel selection in a **separate, earlier transaction**. When that transaction is not inside the decoded range — the range was set to start part way in, or the recording simply began later — the traffic in front of the first mux write belongs to whatever channel was selected before, and that cannot be known from the bus. The report says so rather than leaving the channel to be assumed:

`2Wire Mux channel is unknown - the channel select is outside the window`

It appears only when a mux **answered its address** somewhere in the range, because that is the only evidence a mux exists at all. A write to a mux address that nobody acknowledged is a host probing for a mux and finding none, and is not counted. A FRU access ahead of the first mux write raises nothing either: §4.5 forbids putting a UBM FRU behind a 2Wire Mux, so FRU traffic is never in doubt.

### Addresses are shown as 8 bits

SFF-TA-1005 writes every address as eight bits with the R/W# bit included — the FRU is `AEh` and `AFh`, a mux is `E0h`–`EFh` — so this decode does the same, and the Target block in the waveform area covers the whole address byte. An I2C decode on the same capture shows the 7-bit form instead, so the same device reads as `57h` there and `AEh`/`AFh` here. They are the same address: `AEh = 57h << 1`.

This is also why one transaction shows two Targets. `AEh`/`C0h` is the write phase and `AFh`/`C1h` the read phase of the same device, not two devices.

### Checksum is blank on FRU accesses

§5.1 states that FRU content is protected by checksums *inside the content structure*, so a FRU transaction has no checksum of its own. The Checksum column is therefore empty on those rows **by design**, and the Information column says so. Applying the §6.1 rule there would mark every FRU read as failed.

### Error and Information

| Message                                                                                                      | Meaning                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `UBM Controller address learned from the UBM FRU`                                                            | The address was read out of the FRU content in this capture.                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `UBM Controller address taken from the settings`                                                             | The address came from the **Controller address** box.                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `No UBM Controller address known - UBM layer not decoded`                                                    | Neither source was available. Controller traffic is reported as `Non-UBM`.                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `UBM FRU access - the FRU protocol carries no transaction checksum`                                          | See above; not a fault.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `UBM FRU header checksum failed - the FRU content is unreliable and no controller address was taken from it` | The IPMI common header does not sum to zero. The decode refuses to learn an address from content it cannot trust. It does not say whether the EEPROM holds bad data or the capture misread good data — on a recording with marginal signal quality the second is the more likely.                                                                                                                                                                                                                                               |
| `Capture ended before the transaction completed`                                                             | The capture window closed mid-transaction. This is a property of the **recording**, not of the bus, which is why it is Information and not Error.                                                                                                                                                                                                                                                                                                                                                                               |
| `Command code is not defined in SFF-TA-1005 Rev 1.3`                                                         | The command byte is outside Table 6-6.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `Checksum does not match`                                                                                    | A §6.1 command or read checksum failed. This one is an Error.                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `All bytes FFh - the controller reports an invalid command or checksum`                                      | §6.1 Table 6-5: when the UBM Controller detects an invalid command or an invalid command checksum, it answers with every read byte set to FFh — **including the Read Checksum**. This row appears *beside* the checksum Error above, and the two say different things: the Error states that the bytes do not add up, and this states what the pattern means. The checksum is **meant** to fail here; that is how the host is designed to notice. So the thing to go and look at is what the host sent, not the signal quality. |

## Notes

- **The UBM Controller address is not fixed by the specification.** §5.3.2.2.1 leaves it to the backplane vendor, who records it in the FRU. If a capture contains no FRU read, enter the address in the settings — otherwise the Controller's traffic is reported as `Non-UBM`, which is the decode saying it has no basis for calling it anything else.

- **Data column.** The payload is shown 16 bytes per row, so a whole FRU image renders as rows of 16 aligned with the IPMI structure.

- **Live mode decodes the same as offline, with four stated limits.** Both the report and the waveform area carry the UBM layer during a live session, and the text matches a stopped capture group for group. What live cannot do:

  1. **A transaction is decoded once and not revisited.** It is published when its STOP arrives, and publication is final. So controller traffic that appears *before* the FRU read that names the controller stays `Non-UBM`, where a stopped capture re-reads the records and calls it `UBM Controller`. The report header says so on every live session.
  1. **The report header is written before any traffic arrives**, so it states what was known at that moment — the address source in particular — rather than what the finished capture knows.
  1. **The SCL rate is not measured**, so row 1 reads `not measured during a live session`.
  1. **The transaction still in progress appears only when the capture is stopped**, because its checksum verdict and byte roles are not yet knowable.

- **Capture quality matters on this bus.** A backplane sideband often carries short glitches on SCL, and a glitch on a clock edge changes where a byte starts. Enable the software glitch filter when the decode disagrees with what the bus should be doing.
