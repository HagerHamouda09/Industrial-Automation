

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

The contactor (-KF1) connects the motor directly to the three-phase supply when the Start pushbutton (-SF1) is pressed. Its auxiliary NO contact (13–14) provides a self-holding path, keeping the contactor energized after the Start pushbutton is released.

Pressing the Stop pushbutton (-SF2) interrupts the control circuit, de-energizing the contactor and disconnecting the motor from the supply.


## 5. Motor Operation and Simulation Readings

The simulation provides two motor performance readings:

- **Output Torque (Tout):** Represents the mechanical torque produced by the motor.
- **Angular Speed (ωm):** Represents the motor's rotational speed.

During the initial OFF state, both readings are zero. When the motor starts, it accelerates and develops torque until it reaches its operating condition.

## 6. Simulation Video

[Watch the full circuit simulation](Simulation.mp4)

---

*This circuit is part of an ongoing Classic Control learning portfolio. The repository aims to provide practical circuit examples and explanations for students and anyone learning industrial automation.*

