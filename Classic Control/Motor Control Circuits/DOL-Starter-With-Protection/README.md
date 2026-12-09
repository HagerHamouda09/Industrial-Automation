# Direct-On-Line (DOL) Starter with Circuit Breaker and Thermal Overload Protection

**Category:** Classic Control – Motor Control Circuits  
**Software:** Automation Studio 7.0  
**Control Supply:** 230 V AC  
**Power Supply:** 400 V AC, Three-Phase  
**Circuit Type:** DOL Motor Starter with Protection

## 1. Overview

This circuit demonstrates a Direct-On-Line (DOL) motor starter incorporating circuit-breaker and thermal overload protection.

The DOL starting method connects the motor directly to the three-phase supply through a contactor, applying the full line voltage to its terminals. Unlike the basic DOL circuit, this implementation includes protection mechanisms to disconnect the motor under fault or overload conditions.

## 2. Circuit Diagram

![alt text](Circuit.png)

## 3. Operating Principle

The motor is started using a DOL method, where the contactor connects it directly to the 400 V three-phase supply. Once energized, the contactor's auxiliary contact maintains the control circuit after the Start pushbutton is released.

The motor continues running until the Stop pushbutton is pressed or a protection device operates. In either case, the contactor de-energizes, disconnecting the motor from the supply.

## 4. Protection and Safety Functions

### 4.1 Circuit Breaker Protection (-QA1)

The three-pole circuit breaker provides short-circuit protection for the power circuit and allows manual isolation of the supply.

Its auxiliary NO contact (13–14) is incorporated into the control circuit, ensuring that the motor can only operate when the breaker is closed.

### 4.2 Thermal Overload Protection (-FC1)

The thermal overload relay monitors the current flowing through the three motor phases.

If the motor draws excessive current for a sufficient period, the overload relay trips and opens its normally closed control contact. This interrupts the contactor coil circuit, causing the contactor to disconnect the motor from the supply.

### 4.3 No-Volt Release

If the control supply is interrupted, the contactor de-energizes and its main contacts open.

When the supply is restored, the motor does not restart automatically. A new Start command is required.

## 5. Simulation Video

[Watch the full circuit simulation](Simulation.mp4)

---

*This circuit is part of my Industrial Automation learning portfolio, documenting practical implementations and simulations of classic motor control and protection circuits.*