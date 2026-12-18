# MIPI I3C Protocol Exerciser

*Supports MIPI I3C specification version 1.2 and below*

The MIPI I3C Protocol Exerciser allows you to generate and respond to I3C bus traffic, including legacy I2C compatibility.

## Overview

Use MIPI I3C Protocol Exerciser to:

- Act as an I3C controller with dynamic address assignment
- Simulate I3C target devices
- Test I3C Common Command Codes (CCC)
- Support legacy I2C devices on the same bus
- Create virtual internal nodes for multi-device testing

**Key features:**

- Dynamic address assignment (DAA)
- In-band interrupts (IBI)
- Hot-join capability
- HDR (High Data Rate) modes
- Backward compatible with I2C

______________________________________________________________________

## Specification support

**MIPI I3C version:** 1.2 and below

**Supported features:**

- SDR (Single Data Rate) mode
- HDR-DDR, HDR-TSP, HDR-TSL modes
- Dynamic address assignment (ENTDAA)
- Common Command Codes (CCC) - Broadcast and Direct
- Legacy I2C device support
- In-band interrupts (IBI)
- Hot-join

______________________________________________________________________

## Getting started

Follow the [Quick Start](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/i3c/quick-start/index.md) guide for step-by-step setup instructions.

______________________________________________________________________

## Documentation sections

- [Quick Start](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/i3c/quick-start/index.md) - Step-by-step setup guide
- [Bus Select](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/i3c/bus-select/index.md) - Choose bus configuration
- [Px Pair Settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/i3c/px-pair-settings/index.md) - Configure mode, voltage, and pull-up resistors
- [Controller Mode](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/i3c/controller/index.md) - Send I3C and CCC commands
- [Target Mode](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/i3c/target/index.md) - Respond to controller transactions
- [Internal Node](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/i3c/internal-node/index.md) - Create virtual I3C/I2C devices
- [Wizard](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/i3c/wizard/index.md) - Quick send and packet builder interface
