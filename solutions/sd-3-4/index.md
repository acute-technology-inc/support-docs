# SD 3.0 / 4.0

## Feature

Supported Models:

| BF6264B | BF7264B | BF7264B+ | BF7264 Pro |
| ------- | ------- | -------- | ---------- |
| ●       | ●       | ●        | ●          |

BF7264B/B+/Pro has two USB holes at the front.

**BF7264B/B+/Pro, 32Gb RAM**

- **With SD 4.0 / SD 3.0 probe, SD3.0 signal can be measured.**

- **With SD 4.0 probe, SD4.0 signal can be measured.**

**SD 3.0 solution supports SD 3.0 SDR104 / SD6.0 Legacy mode SDR104, DDR200/ SDIO 3.0 signal measurement.**

**SD4.0 solution supports SD 4.0 signal measurement.**

- Can display SD 3.0 / SD 4.0 protocol packet data in tabular form, including command parsing

- **SD 3.0**

- **SD 4.0**

- **Use 32Gb RAM as the buffer to stream all SD 3.0 / SD 4.0 data into the SSD HD in order to record all data flow from Low Power Mode to High Speed Mode.**

- **“Data Filter” filters unwanted data to save memory.**

- **“Search” searches specific data.**

- **“CRC Packet” displays and counts CRC**

- **SD 3.0 / SD 4.0 command statistics include numbers of packets, individual command, different data length, and errors**

- **SD 3.0**

**SD 4.0**

- **SD 3.0 command trigger**

- **SD 3.0**

  - Trigger parameters include commands and data in order to cover all kinds of packets.
  - Command or 16 byte Data.
  - CRC7, CRC16, End Bit Error.
  - CRC Status timeout, CRC Status pattern.
  - VCC drop, VCCQ2 drop.
  - The Trigger-Out port is to trigger a DSO to capture waveforms

- SD 4.0

  - Trigger parameters include commands and data in order to cover all kinds of packets.
  - Command, Message, Response
  - CRC16, Packet Type Error.
  - VDD1 drop, VDD2 drop.
  - The Trigger-Out port is to trigger a DSO to capture waveforms

- **Report area**

- Statistics list: Quickly categorize and track the location of data with statistical functions

- SD 3.0

- SD 4.0

- **Settings**

- **SD 3.0**

- **Sample Rate:** Choose the sampling rate. To enable the Secondary Protocol Analyzer – NAND Flash option, the sampling rate must be set below 1 GHz.

- **Primary Protocol Analyzer:** Choose the probe type, and set the channel and trigger level.

- **Secondary Protocol Analyzer or I/O:** Open an additional logic analysis set to analyze the remaining available pins at the same time.

- **Filter:** Each Data Frame can specify a capture size; data larger than the set value is not recorded.

- **Trigger on:** You can set CMD, DATA, ERROR, Voltage, Timeout, and CRC Status trigger conditions.

- **Option:**

  - **3 Pin mode:** After connecting CLK, CMD, and D0, you can analyze the protocol flow and status.
  - **Startup:** Set it to the mode of the current capture, matching how the device under test is running. It also has a Tuning function.
  - **Tuning setting:** Adjust the channel phase.
  - **Vendor CMD:** Rename the command group yourself, with or without data.
  - **CLK Detect:** Detect whether CLK is active.
  - **Two sets of voltage detection** **SD 4.0**

## FAQ

- **What SD version is supported?**
- A: Supports SD 3.0 SDR104, SD 6.0 Legacy mode SDR104 / DDR200, and SD 4.0.
- **Will the signal quality be affected during measurement?**
- A: The measurement of the external instrument will inevitably have some load effect. We use the active probe to reduce the interference of the object to be measured and improve the signal quality.
- **Is Tx supported?**
- A: No
- **Precautions during measurement** Make the connections as described in "Probe and test object connection" on page 9.
- **Can I specify an SD 3.0 / SD 4.0 packet as the trigger point function?**

A: You can specify specific SD 3.0 / SD 4.0 packet or Error to trigger.

- **Is it possible to set an SD 3.0 / SD 4.0 starting point, and specify how much time to capture Data?**

A: You can set the starting condition to the trigger item and adjust to the data monitor mode in the working mode menu. And specify the length of acquisition time.

- **Secondary Protocol Analyzer or I/O**

- While using the SD3.0 protocol analyzer, you can additionally enable the NAND Flash logic analyzer function or additional I/O pins for analysis.

To use this function, turn on "Show Waveform" on the main screen of the protocol analyzer.

- Since the analysis of NAND Flash requires the use of more channels, an LA probe needs to be connected to Slot A, and it can only be turned on using a sampling rate of 1GHz.

## BusFinder and Probe connection

The BusFinder can only use Slot B as the probe connection slot.

## Probe and test object connection

SD 3.0

SD 4.0

SD 4.0 has one more high-speed cable than SD 3.0, which must be connected when in use.

## SD4.0 adapter board test point:

When to use:

a. When you need to use the oscilloscope to view the waveform at the same time

b. To check whether the transfer board's flexible circuit is working, use a multimeter to verify that the front-end gold fingers are connected to the test points.

## See also

- [SDIO / SD 3.0 — Decode settings](https://acute-technology-inc.github.io/support-docs/protocols/sdio-sd3/index.md)
- [SD 3.0 — Protocol Analyzer settings](https://acute-technology-inc.github.io/support-docs/protocol-analyzer/sd-3-0/index.md)
- [SD 4.0 (UHS-II) — Protocol Analyzer settings](https://acute-technology-inc.github.io/support-docs/protocol-analyzer/uhs-ii/index.md)
