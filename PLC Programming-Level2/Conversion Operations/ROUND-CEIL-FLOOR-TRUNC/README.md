# PLC Rounding Instructions – Level 2

**Category:** Industrial Automation – PLC Programming (Level 2)  
**PLC:** Siemens S7-1200  
**Software:** Siemens TIA Portal / S7-PLCSIM V21  
**Programming Language:** Ladder Diagram (LAD)  
**Instructions:** ROUND, CEIL, FLOOR, TRUNC  
**Focus:** REAL to INT Conversion and Rounding Operations

## Overview

This exercise demonstrates four mathematical instructions used to convert floating-point `REAL` values into integer values.

Although all four instructions use the same input data type, each applies a different rounding or truncation method to produce an integer result.

## Circuit Diagram

![alt text](Round.png)

![alt text](Ceil.png)

![alt text](Floor.png)

![alt text](Trunc.png)

## Operating Principle

All four instructions use `%MD20` (`Tag_7`) as their common `REAL` input. Each instruction stores its result in a separate `INT` memory location.

- **ROUND:** Rounds the input to the nearest integer. For halfway values, the result follows the configured Siemens rounding behavior.
- **CEIL:** Rounds the input upward to the smallest integer greater than or equal to the input.
- **FLOOR:** Rounds the input downward to the largest integer less than or equal to the input.
- **TRUNC:** Removes the fractional part of the input, rounding toward zero.

### Example: Input = 20.4

| Instruction | Output Address | Result |
|---|---|---:|
| ROUND | `%MW20` (`Tag_Round`) | 20 |
| CEIL | `%MW22` (`Tag_Ceil`) | 21 |
| FLOOR | `%MW24` (`Tag_Floor`) | 20 |
| TRUNC | `%MW26` (`Tag_Trunc`) | 20 |

For a negative input of `-20.4`, the expected results are:

| Instruction | Result |
|---|---:|
| ROUND | -20 |
| CEIL | -20 |
| FLOOR | -21 |
| TRUNC | -20 |

## Input and Output Configuration

| Address | Tag | Data Type | Description |
|---|---|---|---|
| `%MD20` | `Tag_7` | REAL | Common input value |
| `%MW20` | `Tag_Round` | INT | ROUND result |
| `%MW22` | `Tag_Ceil` | INT | CEIL result |
| `%MW24` | `Tag_Floor` | INT | FLOOR result |
| `%MW26` | `Tag_Trunc` | INT | TRUNC result |

## Data Type Configuration

- **REAL:** A 32-bit floating-point data type used for the common input.
- **INT:** A 16-bit signed integer used for all four outputs.
- All four instructions accept the same REAL input and produce INT results.
- Each output uses a separate memory address to prevent one instruction from overwriting another instruction's result.

**General PLC Programming Note:**

Each mathematical instruction has a specific purpose, even when multiple instructions use the same input and output data types. Understanding the difference between rounding, upward rounding, downward rounding, and truncation is important when processing numerical values in PLC applications.

## Simulation

[Watch the full circuit simulation](Simulation.mp4)

- Set `%MD20` to `20.4` and monitor all four outputs.
- Test negative decimal values such as `-20.4`.
- Try whole numbers and other decimal values to compare the results.
- Verify that each instruction writes to its designated output address.

---

This exercise demonstrates how different rounding and truncation instructions process REAL values and convert them into INT values for further use in PLC applications.