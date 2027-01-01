# Trigger Settings

The following sections describe the trigger settings so you can choose the one that best suits your capture. Because there are many trigger types, they are split into separate sections for easy reference.

## Trigger Conditions

Trigger Conditions

These are the common conditions that you can find everywhere in the trigger settings. The trigger conditions are:

- **0** - LOW level
- **1** - HIGH level
- **X** - Don't care term (Any value is allowed)
- **↑** - Rising edge
- **↓** - Falling edge
- **Either** - Any edge (Rising or Falling edge)

## Trigger Types

### Single Level Trigger

A single capture will record data until a digital trigger is found on a single channel.

**Configuration**

Per Channel Trigger Settings

All the channels can be configured with the [Trigger Conditions](#trigger-conditions) listed above. You can choose the one that is most suitable for your capture. The most common use case is to trigger on a rising edge of a clock signal.

We also provide trigger from a specific binary pattern from a specific channel label (e.g. I2C).

Trigger from a specific binary pattern

- **Trigger Delay**: The amount of time the condition must hold before triggering. Default is 0 (trigger immediately).
- **Pass Count**: Number of matching trigger events to ignore before triggering. Default is 0 (trigger on first match).

### Multi-level Trigger

Multi Level triggering is composed of multiple single-stage trigger conditions. You can create complex trigger conditions using multiple stages (up to 16 states).

Warning

**Multi-level Trigger** is not supported when sampling frequency is ≥ 2 GHz.

**Configuration**

Multi-level Trigger Settings

Each state is configured like a single-level trigger (as shown in the right side of the figure).

States can be connected with:

**Next IF**

*Continuous* trigger conditions (signals must match on adjacent sample clocks)

- Signals captured by two adjacent sample clocks must meet the conditions
- Typically used with synchronous or state mode measurements
- Signals are in a continuous, predictable state

**Then IF**

*Non-continuous* trigger conditions (signals can match with any number of samples between)

- Triggers when both conditions are met, regardless of signals between them
- Suitable for asynchronous or timing mode
- Ideal when edge transitions must meet conditions but intermediate states don't matter

You can also add an OR (OR IF) statement to run conditions in parallel.

**OR IF**

Establish parallel trigger conditions. Any matching condition will trigger.

An example is shown in the figure below. Either of the two patterns starting with P1 or P2 will trigger in the capture.

OR IF Example

**Sequence by**

By default, the trigger conditions are sampled based on the sampling clock internally. This feature further allows you to set sampling method based on your customization.

**Example**

If signal data is valid only when the clock is rising, you can:

- Set Sequence by to **Custom Rising**
- Select the Clock pin as the valid condition
- Set conditions for other data lines using multi-level triggering

Note

**Sequence by** feature is only supported when sampling frequency is ≤ 250 MHz.

### Width Trigger

Trigger when a channel meets the trigger condition and the pulse width matches the specified length.

Width Trigger Settings

### Timeout Trigger

Trigger when a signal duration exceeds the set time value, without waiting for a complete pulse.

Timeout Trigger Settings

### External Trigger

Use the device's **Trig-In** input pulse signal as the trigger condition.

### Manual Trigger (Force Trigger)

During a capture process, click the **Stop** button to manually set the trigger point in the captured data.

### Protocol Trigger

We support triggering on protocol framing for many buses, which makes it easy to locate errors (complete reference docs are coming soon).

-->
