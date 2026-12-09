# Star-Delta Starter with ON-Delay Timer and Protection

**Category:** Classic Control – Motor Control Circuits  
**Software:** Automation Studio 7.0  
**Control Supply:** 230 V AC  
**Power Supply:** 400 V AC, Three-Phase  
**Circuit Type:** Automatic Star-Delta Motor Starter

## 1. Overview

This circuit demonstrates an automatic Star-Delta starting method for a three-phase induction motor.

The motor initially starts in a Star configuration to reduce the voltage applied to each winding and consequently reduce the starting current. After a preset time, an ON-delay timer controls the transition to Delta, allowing the motor to operate at its rated line voltage.

## 2. Circuit Diagram

![alt text](Circuit.png)


## 3. Operating Principle

The starting sequence is controlled by three contactors:

- **Main Contactor (-KF5):** Connects the motor to the three-phase supply and remains energized throughout operation.
- **Star Contactor (-KF4):** Initially connects the three winding ends together, forming the Star point.
- **Delta Contactor (-KF1):** Reconfigures the motor windings into a Delta connection for normal operation.

When Start (-SF2) is pressed, the main and Star contactors energize, and the motor starts in Star. After the preset delay, the timer disconnects the Star contactor and energizes the Delta contactor, allowing the motor to continue running in Delta.

## 4. Timer-Based Star-to-Delta Transition

The ON-delay timer (-T21) starts timing when the Star contactor (-KF4) energizes.

After the preset time expires:
- The timer's NC timed contact opens, disconnecting the Star contactor (-KF4).
- The timer's NO timed contact closes, energizing the Delta contactor (-KF1).
- The Delta contactor's auxiliary NO contact maintains the timer's power after the transition.

This arrangement allows the timer to remain energized during Delta operation without restarting its timing sequence.

Electrical interlocking prevents the Star and Delta contactors from being energized simultaneously, avoiding an incorrect connection of the motor windings.

## 5. Protection and Safety Functions

The circuit incorporates the protection arrangement used in the previous DOL starter:

- **Circuit Breaker (-QA1):** Provides short-circuit protection and manual isolation.
- **Thermal Overload Relay (-FC1):** Disconnects the motor through the control circuit when an overload condition occurs.
- **No-Volt Release:** Prevents automatic restarting after control power is interrupted.

## 6. Simulation Video

[Watch the full circuit simulation](Simulation.mp4)

---

*This circuit is part of my Industrial Automation learning portfolio, documenting practical implementations and simulations of classic motor control and protection circuits.*