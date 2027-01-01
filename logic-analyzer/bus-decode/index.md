# Bus decode settings

Configure bus protocol decoding and create customized decode reports.

Decode parameters, trigger conditions, advanced options, and timing requirements for each bus are covered in the [Protocol Reference](https://acute-technology-inc.github.io/support-docs/supported-protocols/index.md) section, one page per protocol. This page covers the customized decode report, which works the same way for every protocol.

## Customized report settings

Create custom decode reports by combining columns from multiple bus decoders.

### Overview

All bus decoders enabled in the waveform area appear in the customized report settings window. Select columns from each decoder to combine them into a unified custom report.

______________________________________________________________________

### Configuration steps

1. **Enable bus decoders:** Add and configure the bus decode channels you need in the waveform area
1. **Open settings:** Access the customized report settings dialog
1. **Select columns:** Choose which columns to include from each bus decoder report
1. Address columns
1. Data columns
1. Control signal columns
1. Status information
1. Timing information
1. **Preview:** The preview window shows how many columns you've selected and displays the combined report structure
1. **Apply:** Create your customized report with the selected columns

______________________________________________________________________

### Requirements

**Important:** Bus decoders must be set up correctly to fetch the proper column names for the customized report.

**Setup checklist:**

- Configure protocol type correctly
- Assign correct channels to bus signals
- Set appropriate decode parameters
- Verify decode is working before creating custom report

______________________________________________________________________

## Report customization use cases

### Combine multiple protocols

**Example:** I2C + SPI combined report

- Show I2C address and data
- Show SPI chip select and data
- Correlate timing between buses

**Benefits:**

- Single view of multi-bus systems
- Easier correlation between protocols
- Simplified export for documentation

______________________________________________________________________

### Focus on specific data

**Example:** Filter to essential columns only

- Remove redundant status columns
- Keep only address and data
- Simplify report for specific analysis

**Benefits:**

- Cleaner, more focused reports
- Faster visual scanning
- Reduced exported file size

______________________________________________________________________

### Create standardized reports

**Example:** Team-standard report format

- Same columns across all test setups
- Consistent naming and order
- Easier comparison between tests

**Benefits:**

- Team consistency
- Easier review and collaboration
- Standardized documentation

______________________________________________________________________

## Report display options

### Show row numbers

Enable row numbers in the system environment settings to display line numbers on the left side of the report area.

**Benefits:**

- Easier reference to specific transactions
- Better communication when discussing results
- Simpler navigation in large reports

______________________________________________________________________

### Timestamp formats

Choose timestamp display format in system environment settings:

- **Timing info format:** Relative time from trigger
- **Timing info with date/time:** Absolute timestamp (trigger at 0s)
- **Sample count format:** Sample number instead of time

______________________________________________________________________

## Export custom reports

Save customized reports using standard export functions:

- Individual file export (current window)
- Batch report export (multiple files)
- CSV or TXT format
