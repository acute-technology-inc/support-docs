# SDQ

Texas Instruments (TI) SDQ (Single-Wire EEPROM interface used by BQ202x devices) is a single-wire protocol for communicating with supported battery/EEPROM ICs. The decode plugin supports BQ2024, BQ2025, and BQ2026 models.

Wrong **Model** or Display mode yields incorrect fields. For channel-prefix differences, see [Settings](https://acute-technology-inc.github.io/support-docs/protocols/settings/index.md).

## Decode Settings

SDQ Decode Settings

- **Channel:** SDQ signal channel**0**.
- **Model:** IC model: BQ2024 / BQ2025 / BQ2026. Default: **BQ2024**.
- **Display:** Show decode results as Byte or Bit on the waveform. Default: **Byte**.

## Result

SDQ decode result
