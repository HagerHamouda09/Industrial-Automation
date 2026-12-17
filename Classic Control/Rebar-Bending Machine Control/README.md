# Rebar-Bending Machine Control – Manual and Automatic Operation

**Category:** Classic Control – Instrumentation – Limit Switch Control  
**Software:** Automation Studio 7.0  
**Control Supply:** 230 V AC  
**Power Supply:** 400 V AC, Three-Phase  
**Circuit Type:** Manual Jog and Automatic Forward-Reverse Motor Control

## 1. Overview

This circuit demonstrates the control of a three-phase motor used in a rebar-bending machine.

It supports two operating modes: manual jogging, allowing the operator to control the motor direction using pushbuttons, and automatic operation, where limit switches control a predefined forward–reverse–stop sequence.

## 2. Circuit Diagram

![alt text](Circuit.png)

## 3. Operating Modes

The operating mode is selected using the mode selector switch (-SF2).

**Manual Mode – Jog Control**

The operator controls motor movement using two pushbuttons:

- **Forward (-SF3):** Runs the motor in the forward direction while the button is held.
- **Reverse (-SF4):** Runs the motor in the reverse direction while the button is held.

Releasing either pushbutton stops the motor. Electrical interlocking prevents both direction contactors from being energized simultaneously.

**Automatic Mode – Forward, Reverse, and Stop**

The automatic sequence operates as follows:

1. Pressing Start (-SF5) activates the forward movement and latches the automatic control relay (-KF7).
2. When the machine reaches the first limit switch (-LS1), the control circuit transitions to reverse operation through relay (-KF3).
3. When the machine reaches the second limit switch (-LS2), the automatic sequence is interrupted and the motor stops.

## 4. Direction Control and Interlocking

Two reversing contactors (-KF5 and -KF4) control the motor's direction.

The power circuit reverses motor rotation by swapping two phases of the three-phase supply. Electrical interlocking prevents the forward and reverse contactors from operating simultaneously.

## 5. Protection and Safety Functions

- **Circuit Breaker (-QA1):** Provides short-circuit protection and manual isolation, subject to its ratings and application.
- **Thermal Overload Relay (-FC1):** Protects the motor against overload conditions by interrupting the control circuit.
- **Emergency Stop (-SF1):** Interrupts the control circuit to stop the machine.
- **Electrical Interlocking:** Prevents simultaneous forward and reverse contactor operation.

## 6. Simulation Video

[Watch the full circuit simulation](Simulation.mp4)

---

*This circuit is part of my Industrial Automation learning portfolio, documenting practical control circuit designs and simulations using Automation Studio 7.0.*