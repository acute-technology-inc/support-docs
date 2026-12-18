# Quick start

Follow these steps to set up and use I2C Protocol Exerciser:

## Setup steps

1. **[Select bus](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/i2c/bus-select/index.md)** - Choose which bus to use for your I2C communication
1. **[Configure PX pair parameters](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/i2c/px-pair-settings/index.md)** - Set controller/target mode, voltage, and pull-up resistors
1. *(Optional)* **[Add internal nodes](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/i2c/add-internal-node/index.md)** - Create virtual I2C devices in your topology
1. *(Optional)* **[Configure DC output](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/#power-supply)** - Power your device under test
1. **[Configure decode settings](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/i2c/controller/#decode-settings)** - Set Logic Analyzer parameters for I2C signal analysis
1. **[Assign topology](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/i2c/controller/#assign)** - Upload configuration to the exerciser device

## Controller mode operations

In [Controller mode](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/i2c/controller/index.md), you can perform additional operations:

1. *(Optional)* **[Scan for devices](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/i2c/controller/#scan-external-node)** - Scan all available addresses (0x08 ~ 0x77) to detect connected devices
1. **[Send commands](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/i2c/controller/#send-packets)** - Use the I2C wizard to send READ/WRITE transactions
