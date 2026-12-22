# PLC Count Down Counter (CTD)

**Category:** PLC Programming – Counter Instructions  
**Software:** Siemens TIA Portal  
**Programming Language:** Ladder Diagram (LAD)  
**Control Type:** Count Down (CTD)

## Overview

This exercise demonstrates the Count Down (`CTD`) instruction in PLC Ladder Logic.

The counter loads a preset value into its current value (`CV`) and decrements it by one whenever it detects a rising edge at its count-down input. When the current value reaches or falls below zero, the counter output becomes ON.

## Circuit Diagram

![alt text](Circuit.png)

## Operating Principle

- **Loading:** A rising edge at input `%I0.1` (`LD`) loads the preset value (`PV = 5`) into `CV`.
- **Counting:** Each rising edge at input `%I0.0` (`CD`) decrements `CV` by one.
- **Output Activation:** Output `Q` (`%Q0.0`) becomes `1` when `CV <= 0`.
- **Initial State:** Before activating `LD`, `CV` may be `0`, which means `Q` is already ON because the current value is less than or equal to zero.

## Input and Output Configuration

| Signal | Counter Parameter | Function |
|---|---|---|
| `%I0.0` | CD | Decrements the counter |
| `%I0.1` | LD | Loads the preset value |
| `PV = 5` | Preset Value | Initial countdown value |
| `CV` | Current Value | Stores the remaining count |
| `%Q0.0` | Q | ON when `CV <= 0` |
| `%DB2` | Instance DB | Stores counter data |

**Important:**
- Activate the Load input before testing the countdown sequence to initialize `CV` to `5`.
- The CTD instruction decrements on rising edges, not while the input remains continuously ON.
- The output becomes ON when the current value reaches zero or goes below zero.

## Simulation

[Watch the full circuit simulation](Simulation.mp4)


---

This exercise demonstrates how a PLC Count Down counter tracks input pulses while decrementing a loaded value until the specified zero-count condition is reached.