# PLC Analog Output Scaling for VFD Frequency Control – Level 2

**Category:** Industrial Automation – PLC Programming (Level 2)  
**PLC:** Siemens S7-1200  
**Software:** Siemens TIA Portal / S7-PLCSIM V21  
**Programming Language:** Ladder Diagram (LAD)  
**Instructions:** MUL, DIV, CONV  
**Focus:** Analog Output Scaling and VFD Frequency Reference

## Overview

This exercise demonstrates how to scale a frequency setpoint into a numerical value suitable for a PLC analog output channel.

The objective is to convert a desired motor frequency (e.g., 0–50 Hz) into a corresponding analog output value (0–27648), which the PLC's analog output hardware converts into a proportional 0–10 V DC signal.

The VFD receives this voltage as its frequency reference and generates the appropriate variable-frequency AC output to control the motor.

## Circuit Diagram

![alt text](Circuit.png)

## Operating Principle

### Network 1 – Calculate the Analog Output Value

The PLC receives a frequency setpoint and performs the required scaling calculation.

The intended scaling relationship is:

$$
RawOutput = \frac{FrequencySetpoint \times 27648}{50}
$$

For a 0–50 Hz frequency range:

- At 0 Hz, the output value is 0.
- At 25 Hz, the output value is 13824.
- At 50 Hz, the output value is 27648.

The resulting value is converted into an integer suitable for the analog output channel.

**Important:** The scaling calculation should use `REAL` arithmetic when fractional frequency setpoints are required. Using `DInt` division can truncate fractional results.

### End-to-End Signal Chain

1. **Frequency Setpoint:**
   - The desired frequency is defined by the PLC program or HMI.
   - Example: `50.0 Hz`.

2. **PLC Scaling:**
   - Converts the frequency setpoint into a raw output value between 0 and 27648.
   - Can be implemented using REAL arithmetic or `NORM_X` and `SCALE_X`.

3. **PLC Analog Output (DAC):**
   - The analog output hardware converts the numerical value into a proportional analog voltage.
   - Example: 0–27648 corresponds to 0–10 V, assuming the configured output range.

4. **VFD Analog Input:**
   - Receives the 0–10 V DC signal.
   - Uses the voltage as a frequency reference according to its configured analog input scaling.
   - Example: 0 V = 0 Hz and 10 V = 50 Hz.

5. **VFD Output Stage:**
   - The VFD generates variable-frequency, variable-voltage three-phase AC using PWM.
   - This controls the motor's operating frequency and speed.

## Input and Output Configuration

| Signal | Description | Data Type |
|---|---|---|
| Frequency Setpoint | Desired motor frequency in Hz | REAL |
| Scaled Output | Numerical analog output value | REAL |
| Analog Output | PLC output value (0–27648) | INT |

**Example Output Mapping:**

| Address | Description |
|---|---|
| `%QW112` | Analog output channel |

## Data Type Configuration

- **REAL:** Used for frequency setpoints and intermediate scaling calculations.
- **DInt:** A 32-bit signed integer that can be used for intermediate calculations when appropriate.
- **INT:** A 16-bit signed integer used for the final analog output value when required by the hardware channel.

**General PLC Programming Note:**

A PLC analog input does not directly receive frequency in Hz through a 0–10 V signal. It receives an analog voltage amplitude, which is converted by the ADC into a numerical representation.

Similarly, an analog output does not directly generate a frequency signal. It generates a voltage or current signal that can be used as a reference by external equipment such as a VFD.

If the application requires measuring an actual frequency signal, a suitable frequency input or High-Speed Counter should be used instead of a standard analog input.

## Simulation

[Watch the full circuit simulation](Simulation.mp4)

- Modify the frequency setpoint.
- Monitor the intermediate scaling values.
- Verify the final analog output value.
- Test different setpoints, including fractional values.
- Verify that the output remains within the configured range of 0–27648.

## Practical Notes

- The example assumes a 0–50 Hz frequency reference and a 0–10 V analog signal.
- The analog output channel must be configured for the required voltage range in the PLC hardware configuration.
- `%QW112` must correspond to the actual configured analog output address.
- The VFD analog input must be configured to interpret the voltage signal using the same frequency range.
- Apply limits to the setpoint and scaled output to prevent values outside the intended operating range.
- The PLC's analog output address and hardware configuration must be verified before using the circuit with physical equipment.

---

This exercise demonstrates how PLC analog output scaling connects an engineering setpoint to a VFD, allowing the PLC to control motor frequency through an analog reference signal.
