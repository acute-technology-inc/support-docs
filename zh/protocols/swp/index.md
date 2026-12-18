# SWP (Single Wire Protocol)

SWP（Single Wire Protocol）由 European Telecommunications Standards Institute（ETSI）制定，用于 SIM 卡与 NFC 之间的通信。

**S2** 须将电流信号转为电压后再测量；层级（MAC／LLC）选错会解码失败。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

SWP Decode Settings

- **S1:** 待测物电压信号通道。
- **S2:** 待测物电流信号通道；需自行将电流转为电压后再用逻辑分析仪测量。勾选时\*\*栏位启用（Enable）\*\***未勾选**。
- **Data Link Layer:** 按 MAC 或 LLC 规则解码。Default 为 **MAC**。

## Result

MAC：

SWP MAC 解码结果

LLC：

SWP LLC 解码结果
