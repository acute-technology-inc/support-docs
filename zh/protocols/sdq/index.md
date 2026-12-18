# SDQ

Texas Instruments（TI）的 SDQ 接口（BQ202x 等器件使用的单线 EEPROM 通信）用于与支持的电池／EEPROM IC 通信。解码插件支持 BQ2024、BQ2025、BQ2026。

**Model** 或 Display 模式设错会解码失败。通道前缀差异见 [Settings](https://acute-technology-inc.github.io/support-docs/zh/protocols/settings/index.md)。

## Decode Settings

SDQ Decode Settings

- **通道设置:** 设置 SDQ 信号接在逻辑分析仪的通道。
- **Model:** IC 型号：BQ2024／BQ2025／BQ2026。Default 为 **BQ2024**。
- **Display:** 波形区解析结果以 Byte 或 Bit 显示。Default 为 **Byte**。

## Result

SDQ 解码结果
