# PLC SR and RS Flip-Flop Control

**Category:** PLC Programming – Basic Control  
**Software:** Siemens TIA Portal  
**Programming Language:** Ladder Diagram (LAD)  
**Control Type:** SR and RS Flip-Flop Latching

## Overview

This exercise demonstrates two PLC flip-flop instructions, **SR (Reset-Dominant)** and **RS (Set-Dominant)**, in Ladder Logic.

Both instructions are used to latch an output state using Set and Reset inputs. Their main difference is the priority applied when both inputs are activated simultaneously:

- **SR:** Reset has priority over Set.
- **RS:** Set has priority over Reset.

## Circuit Diagram

![alt text](SR.png)

![alt text](RS.png)

## Operating Principle

### Network 1 – SR Flip-Flop (Reset-Dominant)

- **Set:** When `%I0.0` becomes `1`, the SR block sets `%Q0.0` to `1`.
- **Reset:** When `%I0.1` becomes `1`, the SR block resets `%Q0.0` to `0`.
- **Priority:** If both Set and Reset inputs are active simultaneously, Reset (`R1`) takes priority, and `%Q0.0` becomes `0`.
- **Output:** The block's `Q` output drives physical output `%Q0.1`.

### Network 2 – RS Flip-Flop (Set-Dominant)

- **Reset:** When `%I0.2` becomes `1`, the RS block resets `%Q0.2` to `0`.
- **Set:** When `%I0.3` becomes `1`, the RS block sets `%Q0.2` to `1`.
- **Priority:** If both Reset and Set inputs are active simultaneously, Set (`S1`) takes priority, and `%Q0.2` becomes `1`.
- **Output:** The block's `Q` output drives physical output `%Q0.3`.

## Input and Output Configuration

| Signal  | Function              |
|---------|-----------------------|
| `%I0.0` | SR Set input (`S`)    |
| `%I0.1` | SR Reset input (`R1`) |
| `%Q0.0` | SR latched bit        |
| `%Q0.1` | SR block output       |
| `%I0.2` | RS Reset input (`R`)  |
| `%I0.3` | RS Set input (`S1`)   |
| `%Q0.2` | RS latched bit        |
| `%Q0.3` | RS block output       |

## Simulation

[Watch the full circuit simulation](Simulation.mp4)

---

This exercise demonstrates the difference between Reset-Dominant and Set-Dominant flip-flops, showing how each block handles simultaneous Set and Reset signals through its built-in priority logic.