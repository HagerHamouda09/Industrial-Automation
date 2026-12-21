# PLC Automatic Forward-Reverse Motor Control Using TON Timers

**Category:** PLC Programming – Motor Control and Timer Instructions  
**Software:** Siemens TIA Portal  
**Programming Language:** Ladder Diagram (LAD)  
**Control Type:** Automatic Forward-Reverse Control with TON Timers

## Overview

This exercise demonstrates an automatic forward-reverse motor control sequence using two On-Delay (TON) timers.

The Forward output is activated first and remains ON during the initial timing period. Once the first timer reaches its preset time, the Forward output is deactivated and the Reverse output is activated. A second timer controls the reverse operating period.

## Circuit Diagram

![alt text](ForwardCircuit.png)

![alt text](ReverseCircuit.png)


## Operating Principle

### Network 1 – Forward Motor Control

- **Motor Start:** Activating the Start input `%I0.0` energizes the Forward output `%Q0.0` through a self-holding circuit.
- **Forward Timing:** TON timer `%DB3` (`T0`) starts counting with a preset time of `T#5s`.
- **Forward Deactivation:** When `T0.Q` becomes `1`, its normally closed contact opens, deactivating the Forward output.
- **Interlocking Conditions:** The Forward rung also includes normally closed contacts of `T1.Q` and `T0.Q` to control its operating sequence.

### Network 2 – Reverse Motor Control

- **Reverse Activation:** When `T0.Q` becomes `1`, the Reverse output `%Q0.1` is activated and maintained through its parallel holding contact.
- **Reverse Timing:** TON timer `%DB4` (`T1`) starts counting with a preset time of `T#10s`.
- **Reverse Timing Completion:** When `T1.Q` becomes `1`, its normally closed contact in the Forward network opens, interrupting the Forward control condition.

## Input and Output Configuration

| Signal | Timer / Instruction | Function |
|---|---|---|
| `%I0.0` – Start | NO | Starts the Forward sequence |
| `%Q0.0` – Forward | Output / Holding Contact | Controls Forward operation |
| `%DB3` – `T0` | TON, `T#5s` | Controls the Forward timing period |
| `T0.Q` | Timer Output | Triggers the Reverse sequence |
| `%Q0.1` – Reverse | Output / Holding Contact | Controls Reverse operation |
| `%DB4` – `T1` | TON, `T#10s` | Controls the Reverse timing period |
| `T1.Q` | Timer Output | Provides the timing completion condition |

**Important:**
- The two TON timers operate in sequence: `T0` controls the Forward timing period, and its output initiates the Reverse sequence.
- The shown logic does not include a dedicated dead-time interval between Forward and Reverse operation.
- The shown LAD does not include cross-interlocking contacts between the Forward and Reverse outputs. For practical motor control, electrical and software interlocking should prevent both directions from being energized simultaneously.
- The timer outputs are preferably referenced symbolically as `T0.Q` and `T1.Q` rather than by directly accessing internal instance DB bits such as `%DB3.DBX6.0` and `%DB4.DBX6.0`.

## Simulation

[Watch the full circuit simulation](Simulation.mp4)


---

This exercise demonstrates the use of sequential TON timers in automatic motor-direction control and introduces timer-based sequencing in PLC applications.