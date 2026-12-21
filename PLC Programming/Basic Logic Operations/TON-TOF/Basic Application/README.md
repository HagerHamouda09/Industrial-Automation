# PLC On-Delay and Off-Delay Timer Control

**Category:** PLC Programming – Timer Instructions  
**Software:** Siemens TIA Portal  
**Programming Language:** Ladder Diagram (LAD)  
**Control Type:** On-Delay (TON) and Off-Delay (TOF) Timers

## Overview

This exercise demonstrates two commonly used PLC timer instructions: **TON (On-Delay Timer)** and **TOF (Off-Delay Timer)**.

Both timers use a preset time of 5 seconds but behave differently when their input signals change. The TON delays switching its output ON, while the TOF delays switching its output OFF.

## Circuit Diagram

![alt text](Circuit.png)

## Operating Principle

### Network 1 – On-Delay Timer (TON)

- **Timer Activation:** When input `%I0.0` becomes `1`, timer `%DB1` (`Timer0`) starts counting toward the preset time of 5 seconds.
- **Delayed Output:** Output `%Q0.0` remains OFF during the delay and turns ON once the elapsed time (`ET`) reaches the preset time, provided the input remains ON.
- **Timer Reset:** When `%I0.0` returns to `0`, the elapsed time resets and `%Q0.0` immediately turns OFF.

### Network 2 – Off-Delay Timer (TOF)

- **Immediate Activation:** When input `%I0.1` becomes `1`, output `%Q0.1` turns ON immediately.
- **Delayed Deactivation:** When `%I0.1` returns to `0`, the timer starts counting for 5 seconds while keeping `%Q0.1` ON.
- **Timer Reset:** If `%I0.1` becomes `1` again during the delay, the timer resets and the output remains ON. Otherwise, `%Q0.1` turns OFF after 5 seconds.

## Input and Output Configuration

| Signal | Timer / Parameter | Function |
|---|---|---|
| `%I0.0` | TON – `%DB1` (`Timer0`) | Activates the On-Delay timer |
| `T#5S` | Preset Time (`PT`) | TON delay duration |
| `%Q0.0` | TON Output (`Q`) | Turns ON after 5 seconds |
| `%I0.1` | TOF – `%DB2` (`Timer1`) | Activates the Off-Delay timer |
| `T#5S` | Preset Time (`PT`) | TOF delay duration |
| `%Q0.1` | TOF Output (`Q`) | Remains ON for 5 seconds after input turns OFF |

**Important:**
- The two timer networks operate independently; `%I0.0` and `%I0.1` control separate timers and outputs.
- `PT` represents the preset time, while `ET` represents the elapsed time.
- Each timer uses its own instance data block to store its operating state and timing information.

## Simulation

[Watch the full circuit simulation](Simulation.mp4)

---

This exercise demonstrates the difference between delaying output activation and delaying output deactivation using PLC timer instructions.