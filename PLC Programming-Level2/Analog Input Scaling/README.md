# PLC Analog Input Scaling – Level 2

**Category:** Industrial Automation – PLC Programming (Level 2)  
**PLC:** Siemens S7-1200  
**Software:** Siemens TIA Portal / S7-PLCSIM V21  
**Programming Language:** Ladder Diagram (LAD)  
**Instructions:** CONV, MUL, DIV  
**Focus:** Analog Signal Scaling and Engineering Unit Conversion

## Overview

This exercise demonstrates how to convert a raw analog input value into an engineering measurement using arithmetic instructions.

The raw analog input is converted from an integer into a floating-point value, multiplied by the desired engineering range, and divided by the nominal analog input range to obtain the final scaled measurement.

In this example, the input represents a pressure signal with an engineering range of 0.0–10.0 bar.

## Circuit Diagram

![alt text](Circuit.png)

## Operating Principle

**Network 1 – Convert and Multiply:**

- **CONV (INT to REAL):**
  - Reads the raw analog input `%IW64` (`Tag_1`).
  - Converts the integer value into a floating-point value.
  - Stores the result in `%MD10` (`Tag_5`).

- **MUL (REAL):**
  - Multiplies `Tag_5` by `10.0`, representing the desired engineering range.
  - Stores the intermediate result in `%MD14` (`Tag_4`).

**Network 2 – Divide and Scale:**

- **DIV (REAL):**
  - Divides `Tag_4` by `27648.0`, representing the nominal maximum raw analog value.
  - Stores the final scaled pressure value in `%MD18` (`PressureValue`).

The scaling equation is:

$$
PressureValue = \frac{RawInput \times 10.0}{27648.0}
$$

At full scale:

$$
PressureValue = \frac{27648 \times 10.0}{27648} = 10.0
$$

## Input and Output Configuration

| Address | Tag | Data Type | Description |
|---|---|---|---|
| `%IW64` | `Tag_1` | INT | Raw analog input |
| `%MD10` | `Tag_5` | REAL | Converted floating-point input |
| `%MD14` | `Tag_4` | REAL | Intermediate multiplication result |
| `%MD18` | `PressureValue` | REAL | Final scaled pressure value |

## Analog Input Configuration

- `%IW64` is the address assigned to the analog input channel available on the Siemens S7-1200 CPU used in this exercise.
- If a different analog input address is required, the corresponding hardware configuration must be set up first in TIA Portal.
- The configured address must match the actual analog input channel used by the program.
- The nominal raw input range of `0–27648` assumes the selected analog input channel uses this Siemens representation. The actual range and diagnostic behavior must be verified against the selected module and channel configuration.

## Data Type Configuration

- **INT:** 16-bit signed integer representing the raw analog input.
- **REAL:** 32-bit floating-point data type used for intermediate calculations and the final engineering value.
- `CONV` converts the raw integer into REAL.
- `MUL` and `DIV` operate using REAL values to preserve fractional precision.
- Each REAL variable occupies four bytes, so the memory addresses are spaced to avoid overlap.

## Simulation

[Watch the full circuit simulation](Simulation.mp4)

- Modify `%IW64` using the `IW64:P` input in `SimTable_1`.
- Monitor `Tag_5`, `Tag_4`, and `PressureValue`.
- Test different input values between 0 and 27648.
- At full scale (`27648`), verify that `PressureValue` equals `10.0`.
- Ensure that REAL variables use Floating-point display format.

## Practical Notes

- Values above 27648 may indicate an overrange condition and should be checked before using the scaled value in control logic.
- For a 4–20 mA transmitter, the scaling equation must account for the non-zero lower input value.
- Siemens `NORM_X` and `SCALE_X` instructions provide an alternative approach to analog signal normalization and scaling.

---

This exercise demonstrates how raw analog input signals can be converted into meaningful engineering measurements, an essential concept when interfacing PLCs with industrial sensors and instrumentation.
