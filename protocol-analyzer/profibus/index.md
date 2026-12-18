# Profibus (Profibus)

Profibus Protocol Analyzer settings. For Channel UI differences by product family, see [Settings](https://acute-technology-inc.github.io/support-docs/protocol-analyzer/settings/index.md).

## Supported Models

### TravelBus

TB1000/TB2000/TB3000 is supported only on B series.

### LA3000/LA4000

LA3000/LA4000 is supported only on B series.

### TravelLogic

TL3000/TL4000 is supported only on B series.

### BusFinder

BF6000 is supported only on B series, all BF7000 models are supported.

### Protocol Exerciser

PX2816B is supported.

### MSO2000/3000

| MSO2008E | MSO2116E | MSO2116B | MSO2216B | MSO2216B+ | MSO2416B+ |
| -------- | -------- | -------- | -------- | --------- | --------- |
|          |          | ●        | ●        | ●         | ●         |

| MSO2216M+ | MSO2116E+ | MSO2116B+ |
| --------- | --------- | --------- |
| ●         |           | ●         |

All MSO3000 models are supported.

### TravelScope 3000

All TS3000 models are supported.

## Settings

Profibus Protocol Analyzer settings (TravelLogic series)

- **Settings:**
  - **Baud Rate:** Profibus bit rate in bps. A wrong setting can scramble decoding; choose from the list. Default: **9600**.
  - **Start bit is Low** / **Start bit is High:** Start-bit level polarity. A wrong setting inverts frame-boundary detection. Default: **Start bit is Low**.

## See also

- [PROFIBUS — Decode settings](https://acute-technology-inc.github.io/support-docs/protocols/profibus/index.md)
- [PROFIBUS — Trigger settings](https://acute-technology-inc.github.io/support-docs/trigger/profibus/index.md)
