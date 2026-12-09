

# Three-Phase Motor Start/Stop Control Circuit

**Category:** Classic Control – Motor Control Circuits  
**Software:** Automation Studio 7.0  
**Control Supply:** 230 V AC  
**Power Supply:** 400 V AC, Three-Phase  
**Circuit Type:** Direct-On-Line (DOL) Motor Starter

## 1. Overview

This circuit demonstrates a **Three-Phase Motor Start/Stop Control Circuit** using a contactor and a self-holding control arrangement.

It combines a 230 V AC control circuit with a 400 V three-phase power circuit to operate a three-phase induction motor (-MA1).

The contactor (-KF1) controls the connection between the three-phase supply and the motor. Once energized, it maintains its state through an auxiliary holding contact until the Stop pushbutton is pressed.

## 2. Components Used

**Control Elements**
- -GAA2: 230 V AC control power supply.
- -SF1: Start pushbutton (Normally Open).
- -SF2: Stop pushbutton (Normally Closed).
- -KF1: Contactor operating coil (A1–A2).

**Auxiliary Contact**
- -KF1: Normally Open self-holding contact (13–14).

**Power Elements**
- -GAA1: 400 V AC three-phase power supply (L1, L2, L3).
- -KF1: Three normally open main power contacts (1/L1–2/T1, 3/L2–4/T2, 5/L3–6/T3).
- -MA1: Three-phase AC induction motor.

## 3. Circuit Diagram

The circuit is implemented and simulated using **Automation Studio 7.0**.

![alt text](Circuit.png)

## 4. Operating Principle

### 4.1 Initial State (Motor OFF)

- The contactor coil (-KF1) is de-energized.
- The Start pushbutton (-SF1) is normally open.
- The Stop pushbutton (-SF2) is normally closed.
- The auxiliary holding contact (-KF1 13–14) is open.
- The three main power contacts of -KF1 are open.
- The motor (-MA1) is disconnected from the three-phase supply and remains stationary.

### 4.2 Motor Starting

- Pressing the Start pushbutton (-SF1) closes its normally open contacts (13–14).
- Current flows through the control circuit, energizing the contactor coil (-KF1).
- The three main power contacts close, connecting the three-phase supply (L1, L2, L3) to the motor terminals (U, V, W).
- The motor receives the 400 V three-phase supply and begins accelerating.

### 4.3 Self-Holding Operation

- When -KF1 energizes, its normally open auxiliary contact (13–14) closes.
- This contact provides an alternative current path in parallel with the Start pushbutton.
- Releasing -SF1 does not interrupt the current flowing to the contactor coil.
- The contactor remains energized, keeping the main power contacts closed and the motor running.

### 4.4 Motor Stopping

- Pressing the Stop pushbutton (-SF2) opens its normally closed contacts (11–12).
- This interrupts the current flowing to the contactor coil (-KF1).
- The contactor de-energizes, opening its auxiliary holding contact and three main power contacts.
- The motor is disconnected from the three-phase supply and begins to stop.

## 5. Motor Operation and Simulation Readings

The simulation provides two motor performance readings:

- **Output Torque (Tout):** Represents the mechanical torque produced by the motor.
- **Angular Speed (ωm):** Represents the motor's rotational speed.

During the initial OFF state, both readings are zero. When the motor starts, it accelerates and develops torque until it reaches its operating condition.

## 6. Simulation

1. Initial state – Contactor OFF and motor stationary.
2. Start button pressed – Contactor energized and main power contacts closed.
3. Motor starting – Motor accelerates and develops torque.
4. Motor running – Motor reaches its operating speed.
5. Stop button pressed – Contactor de-energized and motor disconnected from the supply.

## 7. Simulation Video

[Watch the full circuit simulation](Simulation.mp4)

---

*This circuit is part of an ongoing Classic Control learning portfolio. The repository aims to provide practical circuit examples and explanations for students and anyone learning industrial automation.*

