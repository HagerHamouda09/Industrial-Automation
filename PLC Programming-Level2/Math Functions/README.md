# PLC CALCULATE Instruction – Level 2

**Category:** Industrial Automation – PLC Programming (Level 2)  
**PLC:** Siemens S7-1200  
**Software:** Siemens TIA Portal / S7-PLCSIM V21  
**Programming Language:** Ladder Diagram (LAD)  
**Instruction:** CALCULATE  
**Data Type:** DInt

## Overview

This exercise introduces the `CALCULATE` instruction in Siemens TIA Portal. It performs arithmetic operations using an expression and assigns the calculated result to an output variable.

The exercise demonstrates adding four 32-bit signed integer values and storing their sum in a fifth variable.

## Circuit Diagram

![alt text](Circuit.png)


## Operating Principle

- The `CALCULATE` block is configured with the `DInt` data type.
- Four input values (`IN1`, `IN2`, `IN3`, and `IN4`) are used in the arithmetic expression.
- The expression is:

  `OUT := IN1 + IN2 + IN3 + IN4`

- The result is stored in `OUT` (`tag5`).
- `ENO` indicates whether the instruction executed successfully.

## Input and Output Configuration

| Address | Tag | Description |
|---|---|---|
| `%MD0` | `tag1` | First input value |
| `%MD4` | `tag2` | Second input value |
| `%MD8` | `tag3` | Third input value |
| `%MD12` | `tag4` | Fourth input value |
| `%MD16` | `tag5` | Calculated output |

All addresses are spaced by four bytes, preventing overlap between the DInt variables.

## Data Type Configuration

- **DInt:** A 32-bit signed integer used for the calculation.
- All operands must have compatible data types with the configured instruction type.
- The result must also be compatible with the output variable.
- DInt supports both positive and negative integer values.

**General PLC Programming Note:**

Data type compatibility is important across PLC instructions, not only in the `CALCULATE` block. Inputs, outputs, and operands must use compatible data types according to each instruction's requirements. Furthermore, each instruction serves a specific purpose, so selecting the appropriate block depends on the operation or control function required.

## Simulation

[Watch the full circuit simulation](Simulation.mp4)

![alt text](Instance.png)

![alt text](SimTable.png)

- Add `tag1` through `tag5` to `SimTable_1`.
- Use DEC display format to monitor and modify the values.
- Test different positive and negative input values.
- Verify that `tag5` equals the sum of the four inputs.
- Monitor `ENO` to check the instruction's execution status.

---

This exercise demonstrates how arithmetic instructions can be used in PLC programs to process multiple numerical values and perform calculations as part of industrial control applications.