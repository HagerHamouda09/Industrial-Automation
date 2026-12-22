# PLC Positive and Negative Edge Detection

**Category:** PLC Programming – Basic Control  
**Software:** Siemens TIA Portal  
**Programming Language:** Ladder Diagram (LAD)  
**Control Type:** Positive and Negative Edge Detection with Set Latching

## Overview

This exercise demonstrates positive-edge (`P`) and negative-edge (`N`) detection in PLC Ladder Logic.

The positive-edge instruction detects a transition from `0` to `1`, while the negative-edge instruction detects a transition from `1` to `0`. Each instruction generates a pulse lasting one PLC scan cycle.

Set coils `-(S)-` are used to latch the detected transitions, making them easier to observe during simulation.

## Circuit Diagram

![alt text](Circuit.png)

## Operating Principle

- **Positive Edge (Network 1):** The `P` instruction monitors input `%I0.0` using edge-memory bit `%M0.0`. When the input changes from `0` to `1`, it generates a one-scan pulse that activates the Set coil for `%Q0.0`.
- **Negative Edge (Network 2):** The `N` instruction monitors input `%I0.1` using edge-memory bit `%M0.1`. When the input changes from `1` to `0`, it generates a one-scan pulse that activates the Set coil for `%Q0.1`.
- **Output Latching:** The Set coils retain their ON states after the edge-detection pulses disappear, allowing the detected transitions to remain visible.

## Input and Output Configuration

| Signal | Instruction | Function |
|---|---|---|
| `%I0.0` | P | Detects rising edge (`0` → `1`) |
| `%M0.0` | Edge Memory | Stores previous input state for positive-edge detection |
| `%Q0.0` | Set Coil `-(S)-` | Latches positive-edge detection |
| `%I0.1` | N | Detects falling edge (`1` → `0`) |
| `%M0.1` | Edge Memory | Stores previous input state for negative-edge detection |
| `%Q0.1` | Set Coil `-(S)-` | Latches negative-edge detection |

**Important:**
- Both `P` and `N` instructions generate pulses lasting only one PLC scan cycle.
- Set coils are used in this exercise to retain the detected events so they can be observed during simulation.
- Each edge-detection instruction should have its own dedicated edge-memory bit. Avoid reusing these bits for other purposes.
- The edge instructions must execute consistently so their stored previous states remain accurate.

## Simulation

[Watch the full circuit simulation](Simulation.mp4)


---

This exercise demonstrates how PLC edge-detection instructions identify signal transitions and how Set coils can capture short-duration events for later observation.