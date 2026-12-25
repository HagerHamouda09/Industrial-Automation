# PLC Comparator Instructions – Level 2

**Category:** Industrial Automation – PLC Programming (Level 2)  
**PLC:** Siemens S7-300  
**Software:** Siemens TIA Portal  
**Programming Language:** Ladder Diagram (LAD)  
**Focus:** Numeric Comparisons and Conditional Output Control

## Overview

This exercise introduces comparator instructions in PLC programming using Siemens TIA Portal. Comparators evaluate two values and determine whether a specified condition is satisfied. Their results are then used to control digital outputs.

The exercise covers Greater Than (`>`) and Equal To (`==`) comparisons using different data types.

## Circuit Diagram

![alt text](Circuit.png)

## Operating Principle

- **Network 1 – Greater Than (`>`):**
  - Compares `%MW0` (`tag1`) with `%MW2` (`tag2`) using the `Int` data type.
  - If `tag1` is greater than `tag2`, output `%Q0.0` (`Tag_1`) is activated.
  - Otherwise, the output remains OFF.

- **Network 2 – Equal To (`==`):**
  - Compares `%MD4` (`tag3`) with `%MD8` (`tag4`) using the `DWord` data type.
  - If both values are equal, output `%Q0.1` (`Tag_2`) is activated.
  - Otherwise, the output remains OFF.

## Input and Output Configuration

| Address | Tag | Description |
|---|---|---|
| `%MW0` | `tag1` | First INT comparison value |
| `%MW2` | `tag2` | Second INT comparison value |
| `%MD4` | `tag3` | First DWORD comparison value |
| `%MD8` | `tag4` | Second DWORD comparison value |
| `%Q0.0` | `Tag_1` | Greater-than comparison result |
| `%Q0.1` | `Tag_2` | Equality comparison result |

## Data Type Configuration

- **INT:** A 16-bit signed integer used in Network 1.
- **DWORD:** A 32-bit bit-string data type used in Network 2.
- Both operands of a comparison must use compatible data types matching the comparator's configured type.

## Simulation

[Watch the full circuit simulation](Simulation.mp4)

---

This exercise introduces the use of comparator instructions to implement conditional logic based on numeric values, forming a foundation for more advanced PLC programming in Level 2.