# PWM-VID (NVIDIA OpenVReg PWM-VID Dynamic Voltage Control)

PWM-VID is how an NVIDIA GPU tells its voltage regulator (VR) controller which output voltage to produce: **one PWM wire, and the duty cycle is the voltage**. It is defined in Chapter 3 of the NVIDIA OpenVReg specifications (Type 2, Type 2+1, Type 4, and Console). The wire carries no frame, address, or checksum, so this decode **measures** every PWM period instead of reading bytes:

| Per period | How it is obtained                                                    |
| ---------- | --------------------------------------------------------------------- |
| **N**      | High time ÷ period × Steps (Nmax), rounded to the nearest step        |
| **VOUT**   | Vmin + N × (Vmax − Vmin) / Nmax (OpenVReg Table 3.1)                  |
| **State**  | `Normal` while PWM runs; `Boot`, `Standby`, or `No PWM` when it stops |

The waveform area draws VOUT as a curve over the captured signal, so a DVID ramp (a change of the target voltage) reads as a staircase.

## Connecting the probes

| Signal              | Where to probe                                                                                                                                | Threshold                                                | Needed                                                     |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- | ---------------------------------------------------------- |
| **VID**             | The VID pin of the VR controller (the PWM before the RC filter). The filtered REFIN / REFADJ node is an analog voltage and cannot be decoded. | 1.8 V signaling: **0.7 V**. 3.3 V signaling: **1.65 V**. | Always                                                     |
| **Standby control** | The External Control signal that switches the standby resistor (OpenVReg Figure 3.3), or the STDBY pin of a Console controller                | Same as VID                                              | Only to tell `Boot` from `Standby`                         |
| **Hi-Z detect**     | **The same VID wire** on a second channel that sits in **another threshold group**                                                            | 1.8 V signaling: about **1.1 V**                         | Only to tell an undriven VID line (`Z`) from a driven High |

- **Why 0.7 V and not half of 1.8 V.** A VR controller may bias an undriven VID line to about 0.8–1.05 V. A threshold of 0.9 V sits inside that band: while the GPU is not driving VID, the line crosses the threshold at random and the decode reports a stream of short periods. At 0.7 V an undriven line reads as High.
- **Hi-Z detect needs two thresholds on one wire.** The VID channel reads an undriven line as High; the Hi-Z channel, with its threshold above the undriven level, reads it as Low. Whether the two can be told apart depends on how far the controller's undriven level is from 1.1 V.
- **Threshold groups differ by model:**

| Model                       | Threshold groups                                                     | Hi-Z detect channel                                               |
| --------------------------- | -------------------------------------------------------------------- | ----------------------------------------------------------------- |
| TravelBus, MSO, TravelLogic | CH0–CH7 and CH8–CH15                                                 | VID on CH0 → Hi-Z on CH8                                          |
| BusFinder, LA3000, LA4000   | One threshold per slot; per 8 channels with **Set threshold by tip** | VID on A0 → Hi-Z on A8 with Set threshold by tip, otherwise on B0 |

The Decode Settings dialog shows the wiring hint for the model in use.

### Setting the two thresholds for Hi-Z detect

Example: TravelLogic, 1.8 V VID signaling.

1. Plug the **CH0** and **CH8** leads into one clip and clip it onto the VID test point (clip tips below).
1. On the **Capture** tab, click **Threshold**. Set **CH0-CH7** to **0.7 V** and **CH8-CH15** to **1.1 V**, then click **OK**.
1. In the PWM-VID Decode Settings, check **Hi-Z detect** and select **CH 8**.

Threshold Settings (TravelLogic, the two groups used): CH0-CH7 at 0.7 V (VID), CH8-CH15 at 1.1 V (Hi-Z detect)

One VID wire, two thresholds: what each channel reads, and the state in the report

On BusFinder, LA3000, and LA4000, connect the Hi-Z channel as the table above shows and set the threshold of its tip (with **Set threshold by tip**) or its slot to 1.1 V.

Clip tips:

- **One clip, both leads**: plug the VID channel's and the Hi-Z channel's leads into the same clip, so both channels measure the same point.
- **Clip before the RC filter** (the VID pin side); after the filter the signal is an analog voltage and cannot be decoded.
- Clip ground to the GND nearest the test point.

One clip carries both channels' leads, on the VID line before the RC filter

## Sample rate

The shortest time on the wire is one **Tu** (27 ns in OpenVReg 1.0): at N = 1 the High part is one Tu, at N = Nmax − 1 the Low part is. The decode measures the period it actually sees and turns off the checks the sample rate cannot support, instead of reporting a good signal as faulty. When the rate is too low for N to be exact, the report says the decode may be unreliable and gives the sample rate needed.

| Sample rate (Tu = 27 ns) | What is decoded                                                               | Note in the report                                                |
| ------------------------ | ----------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| 600 MHz and above        | Everything: N, frequency, grid and glitch checks, and narrow pulses           | —                                                                 |
| 150 – 600 MHz            | Grid check is off                                                             | `Grid check off` (with Timing check on)                           |
| 74 – 150 MHz             | N may be off by one step; glitches are listed in Information instead of Error | `Sample rate too low (need >= 149 MHz): decode may be unreliable` |
| Below 74 MHz             | Narrow-pulse handling is also off: every rising edge starts a period          | same                                                              |

## Decode Settings

Decode Settings

| Setting                                  | What it does                                                                                                                                                                                 | Default            |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ |
| **PWMVID**                               | Channel of the VID wire.                                                                                                                                                                     | CH 0               |
| **Standby control**                      | Read the standby control line on a second channel. Without it, a stopped PWM is reported as `No PWM`; with it, as `Boot` (control inactive) or `Standby` (control active).                   | unchecked, CH 1    |
| **Active**                               | Level of the standby control line that means Standby.                                                                                                                                        | Active high        |
| **Hi-Z detect**                          | Read the same VID wire on a channel in another threshold group, to tell an undriven line (`Z`) from a driven High. Read only while no PWM runs.                                              | unchecked, CH 8    |
| **Unit pulse Tu** (Timing check)         | Check every period against the expected timing: frequency, Tu grid, and glitches. Enter the board's Tu. Off by default because Tu is programmable and a board need not use 27 ns.            | unchecked, 27.0 ns |
| **Collapse same N**                      | Consecutive periods with the same N become one report row, with the period count in **Cnt** and the mean values. Uncheck to see every period.                                                | checked            |
| **Show VOUT wave**                       | Draw VOUT as a curve in the waveform area. Unchecked, each period block shows its text only.                                                                                                 | checked            |
| **No PWM after (periods)**               | How many periods without a rising edge count as PWM stopped. A period here is the last measured period. 1 – 63.                                                                              | 2                  |
| **Preset**                               | **OpenVReg 1.0** fills Steps, Vmin, Vmax, and Tu with the values below. Change any of them and the box shows **Custom**. For other OpenVReg revisions, enter the board's values with Custom. | OpenVReg 1.0       |
| **Steps (Nmax)**                         | Number of steps in 100 % duty. 0 = do not quantize: VOUT comes straight from the duty, and the timing checks and narrow-pulse handling are off.                                              | 128                |
| **Vmin (0% duty)**, **Vmax (100% duty)** | Output voltage at 0 % and 100 % duty.                                                                                                                                                        | 0.600 V, 1.200 V   |
| **Vboot**, **Vstandby**                  | Output voltage shown for `Boot` and `Standby`. Enabled when Standby control (Vboot also with Hi-Z detect) is checked.                                                                        | 0.900 V, 0.300 V   |

- **Steps set lower than the board uses** shows up on a clean signal as `Narrow pulse` rows (as `Glitch` errors with Timing check on): a step of the board is narrower than the decode expects. Set Steps to the board's value.
- **OpenVReg 1.0 values** follow the Table 3.1 formula (4.6875 mV per step, 289.4 kHz). Table 3.4 of the same specification lists 5 mV and 300 kHz; if the board follows those numbers, use Custom.

## Result

Default settings: N steps from 43 to 80, one report row per N

Standby control on: Boot, Normal, Boot, Standby, Boot

Timing check on: a 5 ns glitch and one period off the Tu grid

The report starts with the sample rate and the settings in use, one line each, then one row per period (or per run of equal N) and one row per state:

| Column                                   | Content                                                    |
| ---------------------------------------- | ---------------------------------------------------------- |
| **State**                                | `Normal`, or the state while PWM is stopped (next table)   |
| **Period**, **Freq**, **High**, **Duty** | Measured values of the period; the mean on a collapsed row |
| **N**, **VOUT**                          | Step number and output voltage                             |
| **dV**                                   | Change of VOUT from the previous row                       |
| **Cnt**                                  | Number of periods on the row (up to 65535)                 |
| **Error**                                | Timing-check failures and wiring problems (red)            |
| **Information**                          | Notes that are not faults                                  |

| State                      | Meaning                                                                                                                                                |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `No PWM (L)`, `No PWM (H)` | No PWM and no Standby control channel. The line sits Low / High: 0 % or 100 % duty, PWM stopped, or not driven. The wire alone cannot tell them apart. |
| `Boot (L/H/Z)`             | No PWM, standby control inactive. VOUT shows Vboot.                                                                                                    |
| `Standby (L/H/Z)`          | No PWM, standby control active. VOUT shows Vstandby.                                                                                                   |

The letter in brackets is the line level: L, H, or Z (undriven, with Hi-Z detect).

| Message                                            | Column      | Meaning                                                                                                                                 |
| -------------------------------------------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `Freq 241.1 kHz (expect 289.4 kHz)`                | Error       | The period differs from Tu × Nmax by more than 10 %. A row with an error is not collapsed with its neighbors.                           |
| `Off grid 43.52 step`                              | Error       | The High time is more than 0.25 step away from a whole number of Tu.                                                                    |
| `Glitch 5.000 ns`, `Glitch (Low) …`                | Error       | A High pulse or Low gap shorter than half a step. It does not split the period.                                                         |
| `Thresholds swapped? (VID L, Hi-Z H)`              | Error       | Hi-Z detect: the VID channel reads Low while the Hi-Z channel reads High: the two channels or their thresholds are the wrong way round. |
| `Narrow pulse …`, `Narrow gap …`                   | Information | Same as a glitch, with Timing check off or at a sample rate too low to judge it.                                                        |
| `Period assumed`                                   | Information | The last period before PWM stopped has no closing edge; its length is taken from the previous period.                                   |
| `Single pulse`                                     | Information | One isolated pulse with no period around it.                                                                                            |
| `STBY active`                                      | Information | PWM runs while the standby control is active.                                                                                           |
| `No edges: 0% or 100% duty / stopped / not driven` | Information | On a `No PWM` row.                                                                                                                      |
| `Not driven; may be Standby (no Standby control)`  | Information | Hi-Z detect sees an undriven line, and there is no control channel to tell Boot from Standby.                                           |

## Notes

- **Live mode** decodes every period, with two limits:
  1. The VOUT curve is not drawn; the period blocks show their text instead.
  1. After the signal stops, the state row appears on the next signal change or when you press Stop.
- In live mode the sample-rate note (`Sample rate too low …`) appears in Information on the first row where it applies, because the report header is written before any period is measured.
- **An inverted signal cannot be detected**: duty d and 1 − d are both valid. Probe VID directly, not through an inverting buffer.
