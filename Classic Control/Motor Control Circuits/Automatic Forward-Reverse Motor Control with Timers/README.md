# Automatic Forward-Reverse Motor Control with Timers

**Category:** Classic Control – Timer-Based Motor Control  
**Software:** Automation Studio 7.0  
**Control Supply:** 230 V AC  
**Power Supply:** 400 V AC, Three-Phase  
**Circuit Type:** Automatic Reversing Motor Control

## 1. Overview

This circuit demonstrates an automatic reversing control system for a three-phase induction motor.

Unlike a conventional Forward-Reverse starter, which requires separate operator commands to change direction, this circuit automatically alternates the motor's rotation direction using timed control stages. The sequence continues cycling while the main control circuit remains latched.

## 2. Circuit Diagram

![alt text](Circuit.png)

## 3. Operating Principle

Pressing the Start pushbutton (-SF1) activates the main control relay (-KF3), initiating the automatic sequence.

The motor initially runs in the first direction through contactor (-KF6), while timer (-KF4) begins its timing cycle.

After the preset delay, (-KF4) switches the control circuit, de-energizing (-KF6) and activating the reverse contactor (-KF1). The motor then operates in the opposite direction.

A second timing stage controls the reverse operation. Once its delay expires, the control sequence switches back to the first direction. This cycle repeats automatically until the Stop pushbutton is pressed or a protection device interrupts the control circuit.

## 4. Timer-Based Automatic Reversal

The automatic sequence uses timed relay contacts to control the direction changes:

- **First timing stage (-KF4):** Determines how long the motor operates in the first direction before switching to reverse.
- **Second timing stage (-KF1):** Determines the reverse operating period before the sequence returns to the first direction.
- **Cycle control (-KF2):** Coordinates the transition between the two direction-control stages, allowing the sequence to repeat.

This arrangement enables automatic alternating operation without requiring repeated manual Start commands.

## 5. Electrical Interlocking

Interlocking contacts are incorporated into the control circuit to prevent the forward and reverse contactors from being energized simultaneously.

This is essential because simultaneous closure of the two reversing contactors can create a phase-to-phase short circuit through the phase-crossing connections.

A mechanical interlock is also commonly used in practical reversing starter installations.

## 6. Protection and Safety Functions

The circuit retains the protection arrangement used in the previous motor-control circuits:

- **Circuit Breaker (-QA1):** Provides short-circuit protection and manual isolation.
- **Thermal Overload Relay (-FC1):** Interrupts the control circuit when an overload condition occurs.
- **Stop and No-Volt Release:** Stop commands and control power interruptions de-energize the active contactors and halt the automatic sequence.

## 7. Simulation Video

[Watch the full circuit simulation](Simulation.mp4)

---

*This circuit is part of my Industrial Automation learning portfolio, documenting practical implementations and simulations of classic motor control and protection circuits.*