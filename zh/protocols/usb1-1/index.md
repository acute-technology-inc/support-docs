# USB 1.1 (Universal Serial Bus)

USB（Universal Serial Bus，通用串行总线）由 Intel、微软、国家半导体、康柏、北方电讯、NEC、AT&T 等推动（约 1994 起）；1.1（1998）约 12 Mbps，2.0（2000）可达 480 Mbps。协议以两条**差分**信号 **D+**／**D-** 作为装置与主机沟通。

速度（Low／Full／Auto）或描述符解码选项设错会影响报告。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

Protocol Trigger 说明：[USB 1.1 Trigger](https://acute-technology-inc.github.io/support-docs/zh/trigger/usb1-1/index.md)

## Decode Settings

USB 1.1 Decode Settings

- **D+:** USB 1.1 数据传输之 D+。
- **D-:** USB 1.1 数据传输之 D-。
- **USB 1.1 参数设置:** 设置为 Low-Speed／Full-Speed，或 **Auto**；并可选择是否解码 USB 标准请求与描述符。Default 速度为 **Auto**；解码描述符 Default 为**未勾选**。
- **标示 PID:** 依所选 PID 种类在报告以特别颜色标注。Default 为索引 **0**。
- **显示数据方式:** 报告数据列 8／16。Default 为索引 **0**（8 列）。
- **过滤 PID:** 可不显示特定 PID。Default 各过滤项为**未勾选**。
- **波形中显示刻度:** 在波形显示刻度。勾选时**栏位启用（Enable）**。Default 为**未勾选**。

## Result

USB 1.1 解码结果
