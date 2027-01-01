# Quick start

Follow these steps to set up and use MIPI I3C Protocol Exerciser:

## Setup steps

### 1. Select bus

Activate the bus by clicking the left box in the topology dialog.

See: [Bus Select](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/i3c/bus-select/index.md)

______________________________________________________________________

### 2. Configure PX pair parameters

Set up pull-up resistance, Vdd, threshold, and operating mode.

See: [PX Pair Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/i3c/px-pair-settings/index.md)

______________________________________________________________________

### 3. Controller-specific settings

**Note:** These settings are only available in Controller mode, not in Target mode.

Configure:

- **[Address Table](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/i3c/controller/#address-table)** - Define I3C and I2C device addresses
- **[Timing Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/i3c/controller/#timing-settings)** - Adjust I3C timing parameters

______________________________________________________________________

### 4. Configure decode settings

Set up [Decode Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/i3c/controller/#decode-settings) for Logic Analyzer waveform decoding.

This ensures captured I3C signals are properly interpreted.

______________________________________________________________________

### 5. (Optional) Add internal nodes

Create virtual I3C or I2C devices using [Internal Nodes](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/i3c/internal-node/index.md).

**Use cases:**

- Simulate multiple target devices
- Test with mixed I3C and legacy I2C devices
- Verify dynamic address assignment behavior

______________________________________________________________________

### 6. (Optional) Enable DC power supply

Turn on the [DC Power Supply](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/#power-supply) to power your device under test.

______________________________________________________________________

### 7. Run

Press [Run](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/i3c/controller/#run) to activate the exerciser and upload the topology configuration.

**What happens:**

- Topology is validated
- Settings are uploaded to the device
- Exerciser becomes active on the bus
- Status indicators show progress

______________________________________________________________________

### 8. Send commands (Controller mode only)

Use the [MIPI I3C Wizard](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/i3c/wizard/index.md) to send:

- CCC (Common Command Codes)
- Private READ/WRITE transactions
- Legacy I2C transactions
- HDR mode transfers
