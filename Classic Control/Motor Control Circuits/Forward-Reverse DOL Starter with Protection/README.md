# Forward-Reverse DOL Starter with Protection

**Category:** Classic Control – Motor Control Circuits
**Software:** Automation Studio 7.0
**Control Supply:** 230 V AC
**Power Supply:** 400 V AC, Three-Phase
**Circuit Type:** Forward-Reverse DOL Motor Starter

## 1. Overview

This circuit demonstrates a three-phase motor control system that allows the motor to operate in two opposite directions using two contactors.

Direction reversal is achieved by swapping two of the three supply phases. Electrical interlocking prevents both contactors from being energized simultaneously, while circuit-breaker and thermal overload protection provide protection for the power circuit and motor.

## 2. Circuit Diagram

![alt text](Circuit.png)

## 3. Operating Principle

The motor direction is selected using two separate Start pushbuttons:

- **Direction 1:** Pressing (-SF1) energizes contactor (-KF3), connecting the motor to the three-phase supply in the original phase sequence.
- **Direction 2:** Pressing (-SF2) energizes contactor (-KF1), swapping two phases and reversing the motor's direction of rotation.

To change direction, the active contactor must first be de-energized using the common Stop pushbutton (-SF3).

## 4. Electrical Interlocking

The two contactors are electrically interlocked through their normally closed auxiliary contacts:

- The NC auxiliary contact of (-KF1) is connected in the control branch of (-KF3).
- The NC auxiliary contact of (-KF3) is connected in the control branch of (-KF1).

When one contactor energizes, its NC interlock contact opens the opposing contactor's control circuit, preventing it from energizing.

In practical installations, a mechanical interlock is also commonly used between the two contactors as an additional measure against simultaneous closure.

## 5. Protection and Safety Functions

### 5.1 Circuit Breaker Protection (-QA1)

The circuit breaker provides short-circuit protection and allows manual isolation of the power circuit. Its auxiliary contact is also incorporated into the control circuit, preventing operation when the breaker is open.

### 5.2 Thermal Overload Protection (-FC1)

The thermal overload relay monitors the motor current. If an overload condition occurs, its NC control contact opens, de-energizing the active contactor and disconnecting the motor from the supply.

### 5.3 No-Volt Release

If control power is interrupted, the active contactor drops out. When power is restored, the motor remains stopped until a new direction command is given.

## 6. Simulation Video

[Watch the full circuit simulation](Simulation.mp4)

---

*This circuit is part of my Industrial Automation learning portfolio, documenting practical implementations and simulations of classic motor control and protection circuits.*
