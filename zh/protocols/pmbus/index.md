# PMBus (Power Management Bus)

PMBus（Power Management Bus）由 Artesyn 等厂商于 2005 年发布，为电源管理通信开放标准，涵盖数据传输、命令与数据格式。

地址模式或 PEC 选项与器件不符时报告会错。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

Protocol Trigger 说明：[PMBus Trigger](https://acute-technology-inc.github.io/support-docs/zh/trigger/pmbus/index.md)

## Decode Settings

PMBus Decode Settings

- **通道:**
  - **Clock Channel (SCK):** PMBus 时钟。
  - **Data Channel (SDA):** PMBus 数据。
- **Options:**
  - **8-bit addressing (Including R/W in Address):** 显示 8-bit 地址（7-bit＋Rd／Wr）。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
  - **PEC decode:** 数据是否含 PEC。勾选时**栏位启用（Enable）**。Default 为**未勾选**。
- **Clock Stretching:** 设置 clock stretching。勾选时**栏位启用（Enable）**。Default 为**未勾选**（超时文字空白）。
- **Ignore Glitch:** 忽略转态过缓造成的噪声。勾选时**栏位启用（Enable）**。Default 为**勾选**，< **2** sample points。

## Result

PMBus 解码结果
