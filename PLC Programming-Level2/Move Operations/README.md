# PLC MOVE Instruction – Level 2

**Category:** Industrial Automation – PLC Programming (Level 2)  
**PLC:** Siemens S7-1200  
**Software:** Siemens TIA Portal / S7-PLCSIM V21  
**Programming Language:** Ladder Diagram (LAD)  
**Instruction:** MOVE  
**Focus:** Data Transfer Between Memory Locations

## Overview

This exercise introduces the `MOVE` instruction in Siemens TIA Portal. It is used to copy a value from a source operand to a destination operand when the instruction's enable condition is satisfied.

The exercise demonstrates transferring a 16-bit memory value between two memory locations using a digital input as the execution condition.

## Circuit Diagram

![alt text](Circuit.png)


## Operating Principle

- **Enable Condition (`EN`):**
  - Controlled by normally open contact `%I0.0` (`Tag_3`).
  - When `%I0.0` is TRUE, the `MOVE` instruction executes.
  - When `%I0.0` is FALSE, the instruction does not execute, and the destination retains its previous value.

- **Data Transfer (`IN` → `OUT1`):**
  - Source: `%MW100` (`Tag_2`).
  - Destination: `%MW200` (`Tag_1`).
  - When enabled, the value of `%MW100` is copied to `%MW200`.
  - `ENO` indicates successful instruction execution and can enable subsequent instructions.

## Input and Output Configuration

| Address | Tag | Description |
|---|---|---|
| `%I0.0` | `Tag_3` | Enables the MOVE instruction |
| `%MW100` | `Tag_2` | Source memory word |
| `%MW200` | `Tag_1` | Destination memory word |

## Data Type Configuration

- `%MW` represents a 16-bit memory word.
- The source and destination must have compatible data types.
- The interpretation of the transferred value depends on the selected data type (e.g., `Word` or `Int`).
- The `MOVE` instruction copies the value; it does not perform an arithmetic operation or modify the source operand.

**General PLC Programming Note:**

As with other PLC instructions, data type compatibility must be considered when configuring the operands. Each instruction has a specific purpose, and the appropriate instruction should be selected according to the required operation.

## Simulation

[Watch the full circuit simulation](Simulation.mp4)

- Monitor `%I0.0`, `%MW100`, and `%MW200`.
- Change the value of `%MW100`.
- Set `%I0.0` to TRUE and verify that `%MW200` receives the source value.
- Set `%I0.0` to FALSE and verify that `%MW200` retains its previous value.

---

This exercise demonstrates how the MOVE instruction transfers data between PLC memory locations, an essential operation when handling and managing values within a PLC program.