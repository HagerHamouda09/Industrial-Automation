# PLC Count Up Counter (CTU)

**Category:** PLC Programming – Counter Instructions  
**Software:** Siemens TIA Portal  
**Programming Language:** Ladder Diagram (LAD)  
**Control Type:** Count Up (CTU)

## Overview

This exercise demonstrates the Count Up (`CTU`) instruction in PLC Ladder Logic.

The counter increments its current value (`CV`) by one whenever it detects a rising edge at its count-up input. When the current value reaches or exceeds the preset value (`PV`), the counter output becomes ON.

## Circuit Diagram

![alt text](Circuit.png)

## Operating Principle

- **Counting:** Each rising edge at input `%I0.0` (`CU`) increments the current value (`CV`) by one.
- **Preset Value:** The preset value (`PV`) is set to `3`.
- **Output Activation:** Output `Q` (`%Q0.0`) becomes `1` when `CV >= PV`.
- **Reset:** When reset input `%I0.1` (`R`) becomes `1`, the counter resets `CV` to `0` and deactivates `Q`.

## Input and Output Configuration

| Signal | Counter Parameter | Function |
|---|---|---|
| `%I0.0` | CU | Increments the counter |
| `%I0.1` | R | Resets the counter |
| `PV = 3` | Preset Value | Target counting value |
| `CV` | Current Value | Stores the accumulated count |
| `%Q0.0` | Q | ON when `CV >= PV` |
| `%DB3` | Instance DB | Stores counter data |

**Important:**
- The CTU instruction counts rising edges, not the duration of the input signal.
- Holding the count input at `1` does not continuously increment the counter.
- Reaching the preset value activates `Q` but does not automatically stop counting.

## Simulation

[Watch the full circuit simulation](Simulation.mp4)

---

This exercise demonstrates how a PLC Count Up counter tracks input pulses and activates an output when a specified counting threshold is reached.