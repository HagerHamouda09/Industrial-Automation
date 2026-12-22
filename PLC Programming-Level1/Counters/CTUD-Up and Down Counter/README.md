# PLC Count Up/Down Counter (CTUD)

**Category:** PLC Programming – Counter Instructions  
**Software:** Siemens TIA Portal  
**Programming Language:** Ladder Diagram (LAD)  
**Control Type:** Count Up/Down (CTUD)

## Overview

This exercise demonstrates the Count Up/Down (`CTUD`) instruction in PLC Ladder Logic.

The CTUD counter combines both counting directions in one instruction. It can increment or decrement its current value (`CV`) based on separate input signals, with additional inputs for resetting and loading the counter.

## Circuit Diagram

![alt text](Circuit.png)

## Operating Principle

- **Count Up:** Each rising edge at input `%I0.0` (`CU`) increments `CV` by one. Output `QU` (`%Q0.0`) becomes `1` when `CV >= PV`.
- **Count Down:** Each rising edge at input `%I0.1` (`CD`) decrements `CV` by one. Output `QD` (`%Q0.1`) becomes `1` when `CV <= 0`.
- **Reset:** A rising edge at input `%I0.2` (`R`) resets `CV` to `0`.
- **Load:** A rising edge at input `%I0.3` (`LD`) loads the preset value (`PV = 5`) into `CV`.

## Input and Output Configuration

| Signal | Counter Parameter | Function |
|---|---|---|
| `%I0.0` | CU | Increments the counter |
| `%I0.1` | CD | Decrements the counter |
| `%I0.2` | R | Resets the counter to `0` |
| `%I0.3` | LD | Loads the preset value |
| `PV = 5` | Preset Value | Counting threshold and load value |
| `CV` | Current Value | Stores the current count |
| `%Q0.0` | QU | ON when `CV >= PV` |
| `%Q0.1` | QD | ON when `CV <= 0` |
| `%DB1` | Instance DB | Stores counter data |

**Important:**
- Both count inputs respond to rising edges.
- The Reset and Load inputs allow the current value to be cleared or initialized to the preset value.
- Monitor `CV`, `QU`, and `QD` during simulation to observe the counter's behavior in both directions.

## Simulation

[Watch the full circuit simulation](Simulation.mp4)

---

This exercise demonstrates how a single PLC counter can handle bidirectional counting and control separate outputs according to upper and lower counting limits.