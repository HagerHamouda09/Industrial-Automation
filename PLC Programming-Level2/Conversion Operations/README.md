# PLC CONV Instruction – Level 2

**Category:** Industrial Automation – PLC Programming (Level 2)  
**PLC:** Siemens S7-1200  
**Software:** Siemens TIA Portal / S7-PLCSIM V21  
**Programming Language:** Ladder Diagram (LAD)  
**Instruction:** CONV  
**Focus:** Data Type Conversion (REAL to INT)

## Overview

This exercise introduces the `CONV` (Convert) instruction in Siemens TIA Portal. It is used to convert a value from one data type to another.

The exercise demonstrates converting a 32-bit floating-point `Real` value into a 16-bit signed `Int` value.

## Circuit Diagram

![alt text](Circuit.png)

## Operating Principle

- **Enable Condition (`EN`):**
  - Connected directly to the left power rail.
  - The conversion instruction executes during every PLC scan cycle.

- **Input (`IN`):**
  - Source: `%MD50` (`Tag_5`).
  - Contains the input value as a `Real` data type.

- **Data Conversion (`REAL` to `INT`):**
  - The `CONV` instruction converts the floating-point value into an integer.
  - Fractional values are rounded to the nearest whole number.

- **Output (`OUT`):**
  - Destination: `%MW20` (`Tag_6`).
  - Stores the converted value as a 16-bit signed integer.
  - `ENO` indicates successful instruction execution.

## Input and Output Configuration

| Address | Tag | Description |
|---|---|---|
| `%MD50` | `Tag_5` | Source REAL value |
| `%MW20` | `Tag_6` | Converted INT value |

## Data Type Configuration

- **REAL:** A 32-bit floating-point data type.
- **INT:** A 16-bit signed integer with a range of −32,768 to 32,767.
- Conversion between data types may result in precision loss or range limitations.
- Values outside the destination type's supported range may cause conversion errors.

**General PLC Programming Note:**

Data type compatibility and conversion are important across PLC instructions. Each instruction has specific data type requirements and serves a particular purpose. When different data types are involved, use the appropriate conversion instruction to ensure the values are interpreted and processed correctly.

## Simulation

[Watch the full circuit simulation](Simulation.mp4)

- Modify `%MD50` with different positive and negative REAL values.
- Monitor `%MW20` to observe the converted integer.
- Test decimal values to observe the rounding behavior.
- Test values near the INT limits and monitor `ENO` for conversion errors.

---

This exercise demonstrates how the CONV instruction allows PLC programs to work with different data types, making it easier to transfer and process numerical values across different instructions and applications.