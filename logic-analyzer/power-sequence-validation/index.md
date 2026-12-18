# Power Sequence Validation

Note

This feature is not supported on [TravelBus series](https://www.acute.com.tw/en/product/217) products.

## Overview

Earlier sections introduced [Waveform Statistics](https://acute-technology-inc.github.io/support-docs/logic-analyzer/navigate-report/#waveform-statistics) and [Cursor](https://acute-technology-inc.github.io/support-docs/logic-analyzer/cursor/index.md) for measurement analysis on your captured data. Both tools apply to a range of debugging tasks.

This matters in modern electronic systems. Common use cases include:

- Power On/Off sequence verification on motherboards
- Repeated measurement sequences
- Design verification

This section shows how to add limits to these measurements so you can confirm that the timing meets your requirements, that power is applied to and removed from each component in the correct order, and that nothing is damaged in the process.

## Step-by-step workflow

1. Find the `Timing Check` button in the **Adv. Capture** tab of the toolbar and click it to open the timing check dialog.
1. Choose the configuration (.csv) file you want to use.
1. Choose which mode to enter, either **Timing Check** or **H/W Strap**.
1. After the configuration is set, start the capture by clicking the **Start** button.
1. Once finished, the software will analyze the results and display the Pass/Fail status for each measurement.

A snapshot of the timing check report is shown below:

## Configuration File Format

This section defines how the configuration file is built. The file is in CSV format and is made up of multiple sections, which define the capture settings you need.

**Configuration file format requirements**

- Field names at the beginning of each section
- Comma-separated values
- Semicolon (;) at the end of each section
- Comments after double slash (//) are ignored

Valid format examples:

```
[SampleRate]
200MHz
;
```

```
[DigitalSampleRate]
25MHz
;
```

If you need sample files for reference, please contact us at [service@acute.com.tw](mailto:service@acute.com.tw).

## Configuration Cheat Sheet

### SampleRate

Input the sample rate value, Units: **MHz**, **KHz**, **Hz**.

Example:

```
[SampleRate]
200MHz
;
```

Note

The maximum sampling rate range that can be used will be affected by the number of channels and trigger types. The minimum sampling rate cannot be lower than **100 kHz**.

If `SampleRate` is set, both `AnalogSampleRate` and `DigitalSampleRate` will be set to the same value.

### AnalogSampleRate

Note

This configuration is only available for [Mixed-Signal Oscilloscope](https://www.acute.com.tw/en/product/214) series.

Input the analog sample rate value, Units: **MHz**, **KHz**, **Hz**.

Example:

```
[AnalogSampleRate]
100MHz
;
```

### DigitalSampleRate

Input the digital sample rate value, Units: **MHz**, **KHz**, **Hz**.

Example:

```
[DigitalSampleRate]
100MHz
;
```

### ChannelNumber

Note

This is only available for [TravelLogic](https://www.acute.com.tw/en/product/218) series.

Note

The number of channels available will vary depending on the sample rate and whether transitional storage mode is enabled/disabled.

Specify the number of channels to use.

| Sample rate     | LA Non-Transition  | LA Transition      |
| --------------- | ------------------ | ------------------ |
| 2 GHz           | 0:3 (4 channels)   | 0:2 (3 channels)   |
| 1 GHz           | 0:7 (8 channels)   | 0:5 (6 channels)   |
| 500 MHz         | 0:15 (16 channels) | 0:11 (12 channels) |
| 250 MHz, 200MHz | 0:31 (32 channels) | 0:23 (24 channels) |

Example:

```
[ChannelNumber]
24
;
```

### RecordLength

Set the recording memory depth. Units: **MB**, **Mb**.

The maximum recording memory depth depends on the different models. The value cannot be lower than 16 Mb.

Example:

```
[RecordLength]
100Mb
;
```

### TransitionalMode

Enable or disable transitional storage mode.

Set to **1** to enable transitional storage mode, **0** to disable.

Example:

```
[TransitionalMode]
1 // Transitional storage mode ON
;
```

Note

This is ignored when analog channels are used with [Mixed-Signal Oscilloscope](https://www.acute.com.tw/en/product/214) series.

### Threshold

Configure voltage thresholds for logic level detection. Unit: **mV** or **V**.

For [TravelLogic](https://www.acute.com.tw/en/product/218) series, the voltage threshold range is ±5V.

For [Mixed-Signal Oscilloscope](https://www.acute.com.tw/en/product/214) series, the voltage threshold range is ±20V.

Example:

```
[Threshold]
1.6V // Ch 00-07
1.5V // Ch 08-15
1.2V // Ch 16-23 or secondary for Ch00-07
2.5V // Ch 24-31 or secondary for Ch08-15
;
```

Note

For TravelLogic series, when the Schmitt circuit function is enabled, Channel 16-31 will turn into the secondary reference threshold voltage. Mixed-Signal Oscilloscope series are not affected.

### UseSchmittCircuit

For [TravelLogic](https://www.acute.com.tw/en/product/218) series, set to **1** to enable Schmitt circuit function, **0** to disable. This will affect the significance of the parameters of the voltage level, and the maximum number of available channels will drop to 16 channels.

For [Mixed-Signal Oscilloscope](https://www.acute.com.tw/en/product/214) series, this parameter is used to enable hardware Schmitt circuit hysteresis function, and the number of available channels will not be affected.

Example:

```
[UseSchmittCircuit]
1 // Input 1 to enable Schmitt circuit
;
```

### Hysteresis

Note

This parameter is only available for [Mixed-Signal Oscilloscope](https://www.acute.com.tw/en/product/214) series.

Enable or disable hardware Schmitt circuit hysteresis function. Set to **1** to enable, **0** to disable.

Example:

```
[Hysteresis]
1 // Input 1 to enable hardware Schmitt circuit hysteresis function
;
```

### Channel

Channel configuration and their properties respectively. Columns are defined as follows:

1. Channel selection: `CH0` (for digital channel 0), `CH(A)0` (for analog channel 0)
1. Label name: Up to 31 alphanumeric characters
1. Mode (*optional*): *TimingCheck*, *HwStrap*, or *TimingCheck+HwStrap*

| Mode                | Description                                             |
| ------------------- | ------------------------------------------------------- |
| TimingCheck         | Channel only for timing check, hidden in H/W strap      |
| HwStrap             | Channel only for hardware strap, hidden in timing check |
| TimingCheck+HwStrap | Available in both modes                                 |

1. Expected maximum voltage (*optional*): For analog channels, units: **mV**, **V**
1. Expected minimum voltage (*optional*): For analog channels, units: **mV**, **V**

Example (for digital channels):

```
[Channel]
CH20, MyData0, HwStrap
CH22, MyData1, TimingCheck
CH24, MyData2, TimingCheck+HwStrap
;
```

Example (for analog channels):

```
[Channel]
// (Analog Channel settings. ONLY for Mixed-Signal Oscilloscope series)
CH(A)1, VCC (1.8V) //Analog CH1, Using the default voltage division and offset
CH(A)2, VDD (1.5V) //Analog CH2, Using the default voltage division and offset
CH(A)3, AAA, TimingCheck, 1.5V // Analog CH3, Set up the max voltage division
CH(A)4, BBB,, 1.0V // Analog CH4, Set up the max voltage division
CH(A)5, CCC,, 2.0V, 1.0V // Analog CH5, Set up the max & min voltage division
;
```

Tip

This section accepts multiple lines of input.

### AnalogChannel

Note

This section is only available for [Mixed-Signal Oscilloscope](https://www.acute.com.tw/en/product/214) series.

Configure analog channels and their properties respectively. Columns are defined as follows:

1. Channel selection: `CH(A)0` (for analog channel 0). for MSO3000 series, use `DSO CH1` for analog channel 1.

1. Label name: Up to 31 alphanumeric characters

1. Voltage division:

   Units: **V**, **mV**

1. Voltage offset:

   Units: **V**, **mV**

1. (*optional*) Probe attenuation

   Note

   Only available for MSO3000 series.

1. (*optional*) Bandwidth Limit: Units: **FULL**, **20MHz**, **100MHz**

   Note

   Only available for MSO3000 series.

1. (*optional*) Coupling: Units: **DC**, **AC**

   Note

   Only available for MSO3000 series.

Example:

```
[AnalogChannel] // MSO3K settings sample
// Analog CH1, display name is MyVolt1, voltage division 1V, voltage offset +1.0 division, x10 probe attenuation, FULL bandwidth, DC coupling
DSO CH1, MyVolt1, 1V, 1.0, 10, FULL, DC

// Analog CH4, display name is MyVolt2, voltage division 500mV, voltage offset -3.0 division, x1 probe attenuation, bandwidth limited to 20MHz, AC coupling
DSO CH4, MyVolt2, 500mV, -3.0, 1, 20MHz, AC
;

[AnalogChannel] // MSO2K settings sample
CH(A)3, MyVolt5, 1V, 1.0 //Analog CH3, display name is MyVolt5, voltage division 1V, voltage offset +1.0 division
;
```

### Trigger

A single line input that defines the trigger conditions. Columns are defined as follows:

1. Trigger channel label: Reference to label defined in `Channel`

1. Trigger type:

   - `CHANNEL_LOW`
   - `CHANNEL_HIGH`
   - `CHANNEL_ANY`
   - `CHANNEL_RISING`
   - `CHANNEL_FALLING`
   - `CHANNEL_CHANGING`
   - `ANALOG_CH_RISING` (only for Mixed-Signal Oscilloscope series)
   - `ANALOG_CH_FALLING` (only for Mixed-Signal Oscilloscope series)

1. Mode (*optional*): *TimingCheck*, *HwStrap*, or *TimingCheck+HwStrap*

1. Voltage (*optional*): For analog channels, units: **mV**, **V**

Example:

Triggered when MyData2 channel label (which corresponds to configuration in [`Channel`](#channel)) rises in HwStrap mode

```
[Trigger] 
MyData1, CHANNEL_RISING, HwStrap
;
```

Triggered when MyData2 channel label (which corresponds to configuration in [`Channel`](#channel)) rises in TimingCheck mode

```
[Trigger] 
MyData2, CHANNEL_RISING, TimingCheck
;
```

Analog channel rising (VCC (1.8V))

```
[Trigger] //Analog Trigger (Only for MSO series)
// Triggered when Analog Ch1 rising equal or more than 1.5V
VCC (1.8V), ANALOG_CH_RISING, TimingCheck, 1.5V
;
```

### TriggerPosition

Set the trigger point position in memory. Units: **%**.

Example:

```
[TriggerPosition]
20% // Set trigger position to 20%
;
```

### RangeStart

Set the measurement start position using cursor reference.

Acceptable values: **CursorA** to **CursorZ**.

Example:

```
[RangeStart]
CursorS // Measurement starts from Cursor S
;
```

### RangeEnd

Set the measurement end position using cursor reference.

Acceptable values: **CursorA** to **CursorZ**.

Example:

```
[RangeEnd]
CursorE // Measurement ends at Cursor E
;
```

### TimingCheck

Multiple lines input that defines the timing measurements and specifications. Columns are defined as follows:

1. Specification name: Only for display purpose

1. Specification description: Only for display purpose

1. Target CH A: Reference to channel label defined in [`Channel`](#channel)

1. Target CH B: Reference to channel label defined in [`Channel`](#channel)

1. Timing check types:

   - `CHA_RISE_TO_CHB_RISE`: First CH A rising edge to first CH B rising edge
   - `CHA_RISE_TO_CHB_FALL`: First CH A rising edge to first CH B falling edge
   - `CHA_FALL_TO_CHB_RISE`: First CH A falling edge to first CH B rising edge
   - `CHA_FALL_TO_CHB_FALL`: First CH A falling edge to first CH B falling edge
   - `CHA_RISE_TO_NEXT_CHB_RISE`: Next CH B rising edge comes after first CH A rising edge
   - `CHA_RISE_TO_NEXT_CHB_FALL`: Next CH B falling edge comes after first CH A rising edge
   - `CHA_FALL_TO_NEXT_CHB_RISE`: Next CH B rising edge comes after first CH A falling edge
   - `CHA_FALL_TO_NEXT_CHB_FALL`: Next CH B falling edge comes after first CH A falling edge
   - `CHA_RISE_TO_PREV_CHB_RISE`: First CH A rising edge to previous CH B rising edge
   - `CHA_RISE_TO_PREV_CHB_FALL`: First CH A rising edge to previous CH B falling edge
   - `CHA_FALL_TO_PREV_CHB_RISE`: First CH A falling edge to previous CH B rising edge
   - `CHA_FALL_TO_PREV_CHB_FALL`: First CH A falling edge to previous CH B falling edge
   - `CHA_RISE_TO_FAREST_CHB_RISE`
   - `CHA_RISE_TO_FAREST_CHB_FALL`
   - `CHA_FALL_TO_FAREST_CHB_RISE`
   - `CHA_FALL_TO_FAREST_CHB_FALL`
   - `CHA_HIGH_TIME`
   - `CHA_LOW_TIME`
   - `CHA_HIGH_PULSE_COUNT`
   - `CHA_LOW_PULSE_COUNT`
   - `CHA_RISE_EDGE_COUNT`
   - `CHA_FALL_EDGE_COUNT`
   - `CHA_EDGE_COUNT`

   The following measurements are only available for [Mixed-Signal Oscilloscope](https://www.acute.com.tw/en/product/214) series.

   - `CHA_SLEW_RATE`
   - `CHA_V_MAX`
   - `CHA_V_MIN`
   - `CHA_V_PP`
   - `CHA_V_HIGH`
   - `CHA_V_LOW`
   - `CHA_V_AMPLITUDE`
   - `CHA_V_MEAN`
   - `CHA_RISE_TIME`
   - `CHA_FALL_TIME`

1. Minimum limit:

   For time measurements, units: **ns**, **us**, **ms**, **s**

   For voltage measurements, units: **mV**, **V**

   For slew rate measurements, units: **mV/us**, **mV/ms**, **V/us**, **V/ms**

   `X` stands for no limitation.

1. Maximum limit:

   For time measurements, units: **ns**, **us**, **ms**, **s**

   For voltage measurements, units: **mV**, **V**

   For slew rate measurements, units: **mV/us**, **mV/ms**, **V/us**, **V/ms**

   `X` stands for no limitation.

1. (*optional*) CH A reference voltage

   For analog channels, units: **mV**, **V**

   Example: 90% means 90% of the reference channel voltage.

   Example: 1.5V for directly set the reference voltage.

   When a voltage measurement is [anchored to a reference channel edge](#ref-anchor), this column is the **Delay** instead: how long after the reference edge the measurement starts. Units: **ps**, **ns**, **us**, **ms**, **s**. The value can be negative. A value without a unit is in ps.

1. (*optional*) CH B reference voltage

   For analog channels, units: **mV**, **V**

   Example: 90% means 90% of the reference channel voltage.

   Example: 1.5V for directly set the reference voltage.

   For an anchored voltage measurement, this column is the voltage that defines an edge on an analog reference channel. The default is `50%`. A digital reference channel does not use it.

1. (*optional*) CH A pass count

   Ignore the first N times the condition is met. Not used by an anchored voltage measurement.

1. (*optional*) CH B pass count

   Ignore the first N times the condition is met.

   For an anchored voltage measurement, this is the number of matching reference edges to skip: `0` (or empty) is the 1st edge, `1` is the 2nd edge.

1. (*optional*) Ref Edge

   For an anchored voltage measurement, the direction of the reference edge:

   | Ref Edge           | Description                          |
   | ------------------ | ------------------------------------ |
   | `CHANNEL_RISING`   | Rising edge                          |
   | `CHANNEL_FALLING`  | Falling edge                         |
   | `CHANNEL_CHANGING` | Rising or falling edge (the default) |

   `ANALOG_CH_RISING` and `ANALOG_CH_FALLING` are the same as `CHANNEL_RISING` and `CHANNEL_FALLING`.

1. (*optional*) Span

   For an anchored voltage measurement, the length of the measurement window, starting at the reference edge + Delay. It must be greater than 0. Units: **ps**, **ns**, **us**, **ms**, **s**. A value without a unit is in ps, so `1000` is 1 ns.

Columns 12 and 13 can be left out. Files with 11 columns still work. On a voltage measurement, column 13 must be empty or a valid time: other text there, such as a note after the 11th column, fails the import. Text in columns 12 and 13 of other rows is ignored, with a message after the import. If a comment follows the last column, put a space before `//`.

Note

Anchored voltage measurements need the Mixed-Signal Oscilloscope software 2.2.3 or later. Older versions (for example 2.2.0) do not report an error for a file with 13 columns: they ignore columns 12 and 13 and measure the whole range, so the values look normal but are not the anchored results. A waveform file (.MSW) saved with anchored measurements cannot load its Timing settings in older versions (`No Valid Timing or H/W Strap Setting!`), but the waveform itself still opens.

Example:

```
[TimingCheck]
Spec_00, Desc_00, MyData0, MyData1, CHA_RISE_TO_CHB_RISE, 1ns, 10ms
Spec_01, Desc_01, MyData1, MyData2, CHA_FALL_TO_CHB_RISE, X, 100ms
Spec_02, Desc_02, MyData2, MyData3, CHA_FALL_TO_CHB_FALL, 100us, X
;
```

Analog channel example (Mixed-Signal Oscilloscope series ONLY)

```
[TimingCheck]
Spec_00, Desc_00, VDD (1.5V), VCC (1.8V), CHA_RISE_TO_CHB_RISE, 10ms, 20ms, 90%, 90%, 0, 0
Spec_01, Desc_01, VDD (1.5V), VCC (1.8V), CHA_RISE_TO_CHB_RISE, 1ms, 5ms, 80%, 80%, 0, 0
Spec_02, Desc_02, CH0 (3.3V), CH0 (3.3V), CHA_SLEW_RATE, 20mV/ms, 50mV/us // Rising
Spec_03, Desc_03, CH0 (3.3V), CH0 (3.3V), CHA_SLEW_RATE, 50mV/ms, 20mV/us // Falling
Spec_04, Desc_04, CH0 (3.3V),, CHA_V_HIGH, 500mV, 600mV // Voltage High 
Spec_05, Desc_05, CH0 (3.3V),, CHA_RISE_TIME, 50ms, 100ms // Rise Time
;
```

#### Anchor a voltage measurement to a reference channel edge

A voltage measurement (`CHA_V_MAX`, `CHA_V_MIN`, `CHA_V_PP`, `CHA_V_HIGH`, `CHA_V_LOW`, `CHA_V_AMPLITUDE`, `CHA_V_MEAN`) can measure only a time window after an edge of a reference channel. Target CH A is the analog channel to measure. Target CH B is the reference channel, which can be analog or digital.

The measurement window starts at the reference edge + Delay and lasts for Span.

**When the window is used**

A voltage measurement uses the anchored window when it has a Span (column 13), a Ref Edge (column 12), or a time in column 8. Without any of these, it measures the whole range as before.

- Span is required. If it is empty or not greater than 0, the import fails and shows the row.
- If column 8 (Delay) is empty or `0`, the Delay is 0. A voltage or a percentage in column 8 fails the import.
- With Target CH B:
  - An empty Ref Edge means `CHANNEL_CHANGING`, and an empty CH B reference voltage means `50%`. After the import, a message lists the rows that use these defaults. With a digital reference channel, the message also lists the CH B reference voltage, but it is not used.
  - `CHANNEL_LOW`, `CHANNEL_HIGH`, and `CHANNEL_ANY` are not edges and fail the import.
- Without Target CH B, the window starts at the start of the measurement range + Delay. A Ref Edge is ignored, with a message after the import.
- A Ref Edge or Span on a measurement that is not a voltage measurement is ignored, with a message after the import. A time in column 8 of such a measurement fails the import.

Warning

With `CHANNEL_CHANGING`, the CH B pass count counts both rising and falling edges. For example, a CH B pass count of `2` is the 3rd edge, not the 3rd rising edge. If the specification is about one direction only, set `CHANNEL_RISING` or `CHANNEL_FALLING`. After the analysis, the Label B Ref Edge column of the report shows the direction used, and the Rule B column shows the calculated voltage in parentheses. Check them to confirm that the defaults are what you expect.

**How a reference edge is found**

- Analog reference channel: a hysteresis band of ±5% of the amplitude around the CH B reference voltage. The signal must fully cross the band to count as an edge. The amplitude is the maximum minus the minimum voltage of the reference channel in the measurement range.
  - The CH B reference voltage must be at least 5% of the amplitude away from both the maximum and the minimum voltage. For example, for a 0 V to 3.3 V reference channel, use a CH B reference voltage between about 0.17 V and 3.13 V.
  - A reference channel with no level change in the measurement range has no edges.
- Digital reference channel: the channel threshold of the capture applies. Every 0/1 change is an edge. The CH B reference voltage is not used.

**Measurement range and window**

- [`RangeStart`](#rangestart) and [`RangeEnd`](#rangeend) limit where the reference edge is searched.
- The window must be fully inside the measurement range and inside the analog waveform of Target CH A. It must contain at least 1 sample (2 for `CHA_V_MEAN`).

**Results that are not valid**

When a result is not valid, the Value column of the report shows the reason, the Pass/Fail column shows `---`, and the report summary counts it as Fail.

| Display                        | Reason                                                                                                                                                                                                                                                                      |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--- (Ref label not found)`    | Target CH B is not a channel in this capture                                                                                                                                                                                                                                |
| `--- (Ref edge not found)`     | Fewer than (CH B pass count + 1) matching reference edges in the range, the reference channel has no level change in the range, or (analog reference) the CH B reference voltage is within 5% of the amplitude from the maximum or minimum voltage of the reference channel |
| `--- (Window out of range)`    | Reference edge + Delay + Span is outside the measurement range (including a negative Delay that goes before the start), outside the analog waveform of Target CH A, or the window has too few samples                                                                       |
| `--- (Ref edge not supported)` | The reference channel has no analog waveform in the capture, or the CH B reference voltage is in volts and the probe data needed to convert it is missing (rare)                                                                                                            |

Example (Mixed-Signal Oscilloscope series only):

```
[TimingCheck]
VCC_MAX,VCC max 10us after EN rises,VCC,EN,CHA_V_MAX,X,3.6V,10us,1.65V,,0,CHANNEL_RISING,1ms
VCC_MIN,VCC min after the 2nd EN change,VCC,EN,CHA_V_MIN,3V,X,0,50%,,1,,500us
VCC_PP,Vpp from range start + 100us,VCC,,CHA_V_PP,X,100mV,100us,,,,,2ms
;
```

- Row 1: from 10 us after the 1st rising edge of EN, for 1 ms, the maximum VCC voltage is 3.6 V or less.
- Row 2: Ref Edge is empty (`CHANNEL_CHANGING`) and the CH B pass count is `1`, so the window starts at the 2nd edge of EN, rising or falling.
- Row 3: no reference channel. The window starts at the start of the measurement range + 100 us and lasts 2 ms.

### HWStrap

A single line input that defines the hardware strap conditions. Columns are defined as follows:

1. Target Channel: `CH0` (for digital channel 0), only for display purpose.

1. Target Channel Label: Reference to label defined in [`Channel`](#channel)

1. Reference Channel Label: Reference to label defined in [`Channel`](#channel)

1. Reference Channel Type:

   | Reference Channel Type |
   | ---------------------- |
   | `CHANNEL_RISING`       |
   | `CHANNEL_FALLING`      |
   | `CHANNEL_CHANGING`     |

1. Specification Value: Enter 0 or 1 for the expected value. The check fails if the result does not match.

1. CH A Ref. Voltage: For analog channels

   Units can be in voltages (**mV**, **V**) or percentages (**%**).

   Example: 90% means 90% of the reference channel voltage.

   Example: 1.5V for directly set the reference voltage.

1. CH B Ref. Voltage: For analog channels

   Units can be in voltages (**mV**, **V**) or percentages (**%**).

   Example: 90% means 90% of the reference channel voltage.

   Example: 1.5V for directly set the reference voltage.

1. CH A Pass Counts:

   Ignore the first N times the condition is met.

1. CH B Pass Counts: Enter 0 or 1 for expected value.

   Ignore the first N times the condition is met.

Example:

```
[HwStrap] 
CH0, MyData0, MyData1, CHANNEL_RISING, 1
CH1, MyData1, MyData2, CHANNEL_RISING, 1
CH2, MyData2, MyData3, CHANNEL_FALLING, 0
;
```

Analog channel example (Mixed-Signal Oscilloscope series ONLY)

```
[HwStrap] //Analog Channel (MSO series ONLY)
CH(A)1, VCC (1.8V), VDD (1.5V), CHANNEL_RISING, 1, 90%, 90%, 0, 0
;
```
