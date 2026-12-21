# PLC Motor Start Control with Centralized Protection

**Category:** PLC Programming – Motor Control and Protection  
**Software:** Siemens TIA Portal  
**Programming Language:** Ladder Diagram (LAD)  
**Control Type:** Motor Latching with Centralized Protection Permissive

## Overview

This exercise implements a motor seal-in (latching) circuit with centralized protection logic using a PLC Marker (`%M0.0`).

Three protection conditions are evaluated in Network 1 and combined into a single internal permissive signal. Network 2 uses this signal to enable the motor control circuit. If any protection condition is triggered, the permissive signal drops and the motor stops.

## Circuit Diagram

![alt text](Circuit.png)

## Operating Principle

- **Protection Evaluation:** In Network 1, three NC Ladder Logic contacts (`%I0.0`, `%I0.1`, and `%I0.2`) are connected in series to control the internal Marker `%M0.0`.
- **Protection Permissive:** When all three protection inputs are `0` (healthy), `%M0.0` becomes `1`. If any input becomes `1` (fault), `%M0.0` becomes `0`.
- **Motor Start:** In Network 2, activating the Start input `%I0.3` energizes output `%Q0.0`, provided the protection permissive is active.
- **Self-Holding:** A parallel holding contact of `%Q0.0` maintains the motor's ON state after the Start input is released.
- **Protection Trip:** If any protection input is triggered, `%M0.0` drops to `0`, opening the permissive contact and stopping the motor.

## Input and Output Configuration

| Signal | Ladder Instruction | Function |
|---|---|---|
| `%I0.0` – Overload | NC | Overload protection condition |
| `%I0.1` – CB | NC | Circuit-breaker protection condition |
| `%I0.2` – Thermal Protection | NC | Thermal protection condition |
| `%M0.0` – Protection | Internal Coil / NO Contact | Centralized protection permissive |
| `%I0.3` – Start | NO | Starts the motor |
| `%Q0.0` – Motor1 | Output Coil / NO Holding Contact | Controls and maintains the motor state |

**Important:**
- `%M0.0` is an internal PLC memory bit (Marker), not a physical output. It has no field terminals or physical wiring.
- General-purpose Markers can store intermediate conditions and be reused across multiple control networks.
- The protection logic assumes each protection input is `0` when healthy and `1` when faulted. Verify that this matches the actual sensor and wiring behavior.


## Simulation

[Watch the full circuit simulation](Simulation.mp4)


---

This exercise demonstrates how PLC Markers can centralize protection conditions and simplify motor-control logic by allowing a single permissive signal to be reused across multiple networks.