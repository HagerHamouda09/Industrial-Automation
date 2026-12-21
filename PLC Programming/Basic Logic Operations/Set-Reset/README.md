# PLC Set-Reset Latching Control

**Category:** PLC Programming – Basic Control  
**Software:** Siemens TIA Portal  
**Programming Language:** Ladder Diagram (LAD)  
**Control Type:** Set-Reset Latching

## Overview

This exercise implements a basic Start-Stop control function using PLC Set `-(S)-` and Reset `-(R)-` instructions in Ladder Logic.

The Set instruction activates the output and retains its state after the Start signal is released. The Reset instruction deactivates the output and maintains its OFF state until the Set condition is triggered again.

Unlike the conventional seal-in circuit, this implementation does not require a parallel holding contact.

## Circuit Diagram

![alt text](Circuit.png)

## Operating Principle

- **Set (Start):** When the Start input `%I0.0` becomes `1`, the Set instruction activates output `%Q0.0` and stores its ON state.
- **Latching:** The output remains ON even after the Start input returns to `0`, without requiring a self-holding contact.
- **Reset (Stop):** When the Reset input `%I0.1` becomes `1`, the Reset instruction deactivates `%Q0.0` and stores its OFF state.

## Input and Output Configuration

| Signal           | Ladder Instruction | Function |
|------------------|----------------------|--------|
| Start (`%I0.0`)  | NO | Activates Set   |
| Reset (`%I0.1`)  | NO | Activates Reset |
| Output (`%Q0.0`) | Set / Reset Coil     | Stores the output state |

**Important:**
- Both input contacts are NO Ladder Logic instructions in this exercise.
- If a physical NC Stop push button is used, its input is normally `1` when unpressed and changes to `0` when pressed. The Reset network must account for this signal polarity, typically using an NC Ladder Logic instruction.
- If both Set and Reset conditions are active during the same PLC scan, the Reset instruction takes priority because it is executed in the second network.

## Simulation

[Watch the full circuit simulation](Simulation.mp4)

---

This exercise demonstrates the use of PLC Set and Reset instructions to maintain output states, providing an alternative to conventional self-holding logic in basic Start-Stop control applications.