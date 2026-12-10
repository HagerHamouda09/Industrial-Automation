# Three-Phase Conveyor Belt Control with Manual and Automatic Operation

**Category:** Classic Control – Instrumentation – Limit Switch Control  
**Software:** Automation Studio 7.0  
**Control Supply:** 230 V AC  
**Power Supply:** 400 V AC, Three-Phase  
**Circuit Type:** Manual and Automatic Forward-Reverse Motor Control

## 1. Overview

This circuit demonstrates the control of a three-phase conveyor belt motor with both manual and automatic operating modes.

In manual mode, the operator selects the motor direction using dedicated Forward and Reverse pushbuttons. In automatic mode, two limit switches detect the conveyor's travel positions and initiate direction changes.

The circuit combines manual motor control, automatic limit-switch operation, and electrical interlocking.

## 2. Circuit Diagram

![alt text](Circuit.png)

## 3. Operating Principle

The conveyor is driven by a three-phase induction motor controlled through a forward-reverse contactor arrangement.

The circuit supports two operating modes:

- **Manual Mode:** The operator controls the conveyor direction using the Forward and Reverse pushbuttons.
- **Automatic Mode:** The limit switches detect the conveyor's travel positions and trigger the corresponding direction change.

Reversing the motor is achieved by switching two of the three supply phases through the reversing contactor arrangement.

## 4. Limit Switch-Based Direction Control

Two limit switches are installed at opposite ends of the conveyor's travel path.

- **Limit Switch 1:** Detects the conveyor reaching the first travel endpoint and initiates a direction change.
- **Limit Switch 2:** Detects the conveyor reaching the opposite endpoint and initiates a direction change.

This allows the limit switches to control motor direction according to the conveyor's position.

## 5. Protection and Safety Functions

- **Circuit Breakers (-QA1 to -QA3):** Provide circuit protection and isolation for the motor branches, according to their ratings and application.
- **Thermal Overload Relays (-FC1 to -FC3):** Detect motor overload conditions and interrupt the corresponding control circuit.
- **Electrical Interlocking:** Prevents the forward and reverse contactors from being energized simultaneously, avoiding an incorrect phase connection.
- **No-Volt Release:** Prevents automatic restarting after a control power interruption.

6. Simulation Video

[Watch the full circuit simulation](Simulation.mp4)

---

*This circuit is part of my Industrial Automation learning portfolio, documenting practical control circuit designs and simulations using Automation Studio 7.0.*