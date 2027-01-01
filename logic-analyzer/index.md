# Logic Analyzer Mode

The Logic Analyzer mode allows you to capture and analyze digital signals with advanced triggering, timing analysis, and bus decoding capabilities.

**New to Logic Analyzer?** Follow our [Quick Start Tutorial](https://acute-technology-inc.github.io/support-docs/logic-analyzer/quick-start/index.md) for a complete step-by-step walkthrough from connection to export.

## Key Features

### Robust Analysis Tools

- Bus Decoding

  ______________________________________________________________________

  Decode I2C, SPI, UART, I3C, and many other protocols

  [Learn more](https://acute-technology-inc.github.io/support-docs/logic-analyzer/bus-decode/index.md)

- Cursor

  ______________________________________________________________________

  Place up to 25 cursors for precise timing analysis

  [Learn more](https://acute-technology-inc.github.io/support-docs/logic-analyzer/cursor/index.md)

- Waveform Statistics

  ______________________________________________________________________

  Measure period, frequency, pulse width, delays, and more

  [Learn more](https://acute-technology-inc.github.io/support-docs/logic-analyzer/navigate-report/#waveform-statistics)

- Timing Check

  ______________________________________________________________________

  Import CSV timing configuration files to automate power sequence validation

  [Learn more](https://acute-technology-inc.github.io/support-docs/logic-analyzer/power-sequence-validation/index.md)

### Powerful Trigger Options

The Logic Analyzer supports numerous trigger types for different capture scenarios:

- Trigger Settings

  ______________________________________________________________________

  Single-level / Multi-level / Width / Timeout / External triggers

  [Learn more](https://acute-technology-inc.github.io/support-docs/logic-analyzer/trigger-settings/index.md)

- Protocol Triggers

  ______________________________________________________________________

  Configure trigger conditions for protocol events

  [Learn more](https://acute-technology-inc.github.io/support-docs/logic-analyzer/trigger-settings/index.md)

### Various Capture Configurations

- Storage Modes

  ______________________________________________________________________

  Store to Device RAM / PC RAM / PC HDD (Waveform Logger) along with Transitional Storage for long captures

  [Learn more](https://acute-technology-inc.github.io/support-docs/logic-analyzer/capture-settings/#storage-modes)

- Capture Modes

  ______________________________________________________________________

  Asynchronous (Timing analysis) mode / Synchronous (State analysis) mode

  [Learn more](https://acute-technology-inc.github.io/support-docs/logic-analyzer/advanced-capture/index.md)

### Integration

- Stack Oscilloscope

  ______________________________________________________________________

  Combine logic and analog analysis by connecting to supported oscilloscopes

  [Learn more](https://acute-technology-inc.github.io/support-docs/logic-analyzer/stack-oscilloscope/index.md)

- Various Export Options

  ______________________________________________________________________

  Save as VCD, binary, MATLAB, or DGW/PGV formats

  [Learn more](https://acute-technology-inc.github.io/support-docs/logic-analyzer/export-data/index.md)

## Typical Workflows

### Basic Signal Capture and Measurement

1. [Configure channels](https://acute-technology-inc.github.io/support-docs/logic-analyzer/channel-labels/index.md) and [trigger](https://acute-technology-inc.github.io/support-docs/logic-analyzer/trigger-settings/index.md)
1. [Capture waveform](https://acute-technology-inc.github.io/support-docs/logic-analyzer/capture-settings/index.md)
1. [Place cursors](https://acute-technology-inc.github.io/support-docs/logic-analyzer/cursor/index.md) to measure timing
1. [Save results](https://acute-technology-inc.github.io/support-docs/logic-analyzer/export-data/index.md)

**Use case:** Measuring clock frequency, pulse width, or timing relationships.

### Protocol Debugging

1. Use [Quick Setting](https://acute-technology-inc.github.io/support-docs/logic-analyzer/quick-start/#step-2-capture-settings) for your protocol
1. [Capture protocol transactions](https://acute-technology-inc.github.io/support-docs/logic-analyzer/capture-settings/index.md)
1. [Review decode results](https://acute-technology-inc.github.io/support-docs/logic-analyzer/navigate-report/index.md) in report area
1. [Export decode report](https://acute-technology-inc.github.io/support-docs/logic-analyzer/export-data/#export-decode-reports) for documentation

**Use case:** Debugging I2C, SPI, UART, or other bus protocols.

### Horizontal Timing Verification

1. [Import CSV](https://acute-technology-inc.github.io/support-docs/logic-analyzer/power-sequence-validation/index.md) with timing specifications
1. Configure [automated measurements](https://acute-technology-inc.github.io/support-docs/logic-analyzer/navigate-report/#waveform-statistics)
1. Capture and verify results
1. [Export report](https://acute-technology-inc.github.io/support-docs/logic-analyzer/export-data/index.md) with pass/fail status

**Use case:** Production testing, design verification, compliance testing.

### Signal Integrity Analysis

1. Enable [hardware glitch filter](https://acute-technology-inc.github.io/support-docs/logic-analyzer/advanced-capture/#hardware-glitch-filter)
1. Capture with [high sample rate](https://acute-technology-inc.github.io/support-docs/logic-analyzer/capture-settings/index.md)
1. Use [Stack Oscilloscope](https://acute-technology-inc.github.io/support-docs/logic-analyzer/stack-oscilloscope/index.md) for analog view
1. Compare filtered vs. unfiltered with [software filter](https://acute-technology-inc.github.io/support-docs/logic-analyzer/advanced-capture/#software-glitch-filter)

**Use case:** Identifying noise, glitches, or signal quality issues.

## Documentation Structure

**Getting Started**

- [Understanding the Interface](https://acute-technology-inc.github.io/support-docs/logic-analyzer/interface-guide/index.md): Learn the UI components and layout
- [Quick Start Tutorial](https://acute-technology-inc.github.io/support-docs/logic-analyzer/quick-start/index.md): Step-by-step walkthrough for beginners

**Capturing Data**

- [Capture Settings](https://acute-technology-inc.github.io/support-docs/logic-analyzer/capture-settings/index.md): Configure triggers, memory, and thresholds
- [Trigger Settings](https://acute-technology-inc.github.io/support-docs/logic-analyzer/trigger-settings/index.md): Configure trigger type and conditions
- [Advanced Capture Settings](https://acute-technology-inc.github.io/support-docs/logic-analyzer/advanced-capture/index.md): Asynchronous/Synchronous modes and glitch filters

**Analyzing Waveforms**

- [Navigate the data](https://acute-technology-inc.github.io/support-docs/logic-analyzer/navigate-data/index.md): Navigate the captured data

- [Channel labels](https://acute-technology-inc.github.io/support-docs/logic-analyzer/channel-labels/index.md): Customize the channel labels

- [Cursor measurements](https://acute-technology-inc.github.io/support-docs/logic-analyzer/cursor/index.md): Precise timing measurements with cursors

- [Navigate the report](https://acute-technology-inc.github.io/support-docs/logic-analyzer/navigate-report/index.md): Navigate the analysis results

**File Operations**

- Open & Save Files: Manage waveform files and import data

- Export Data: Export to various formats and batch operations

**Advanced Features**

- [Power Sequence Validation](https://acute-technology-inc.github.io/support-docs/logic-analyzer/power-sequence-validation/index.md): Automate horizontal timing validation with custom timing configuration files
- [Stack External Oscilloscope](https://acute-technology-inc.github.io/support-docs/logic-analyzer/stack-oscilloscope/index.md): Bring external oscilloscope data into your analysis

**Preferences**

- [Environment options](https://acute-technology-inc.github.io/support-docs/logic-analyzer/preferences/index.md): A collection of environment settings
- [Keyboard Shortcuts](https://acute-technology-inc.github.io/support-docs/logic-analyzer/keyboard-shortcuts/index.md): Manage your favorite shortcuts
