# PLC Pulse Timer (TP) Control

**Category:** PLC Programming – Timer Instructions  
**Software:** Siemens TIA Portal  
**Programming Language:** Ladder Diagram (LAD)  
**Control Type:** Pulse Timer (TP)

## Overview

This exercise demonstrates the Pulse Timer (`TP`) instruction in PLC Ladder Logic.

The TP timer generates an output pulse with a fixed duration whenever its input detects a rising edge (`0` → `1`). In this exercise, the preset time is 10 seconds, meaning the output remains ON for 10 seconds regardless of how long the input signal stays active.

## Circuit Diagram

![alt text](Circuit.png)

## Operating Principle

- **Pulse Trigger:** When input `%I0.0` changes from `0` to `1`, the TP timer `%DB1` (`IEC_Timer_0_DB`) is triggered.
- **Immediate Activation:** The timer output `Q` immediately becomes `1`, activating output `%Q0.0`.
- **Fixed Pulse Duration:** The output remains ON for the preset duration of `T#10s`, even if `%I0.0` returns to `0` before the timer finishes.
- **Pulse Completion:** After 10 seconds, the timer output `Q` becomes `0`, deactivating `%Q0.0`.
- **Re-triggering:** A new rising edge during an active pulse does not restart or extend the current pulse. Another pulse can be triggered after the current pulse has finished and the input returns to `0` before rising again.

## Input and Output Configuration

| Signal | Timer / Parameter | Function |
|---|---|---|
| `%I0.0` – Tag_1 | TP Input (`IN`) | Triggers the pulse |
| `%DB1` – IEC_Timer_0_DB | TP Instance DB | Stores timer operating data |
| `T#10s` | Preset Time (`PT`) | Sets the pulse duration |
| `Q` | Timer Output | Remains ON for 10 seconds |
| `%Q0.0` – Tag_2 | Output Coil | Activated by the timer output |

**Important:**
- The TP timer generates a fixed-duration pulse following a rising edge at its input.
- Returning the input to `0` during an active pulse does not terminate the pulse.
- A rising edge occurring while the timer is active does not retrigger the standard TP pulse.
- If the input remains `1` after the pulse finishes, the output stays OFF. The input must return to `0` and transition to `1` again to generate another pulse.

## Simulation

[Watch the full circuit simulation](Simulation.mp4)

---

This exercise demonstrates how the TP instruction generates fixed-duration output pulses and how it differs from TON and TOF timer behavior.