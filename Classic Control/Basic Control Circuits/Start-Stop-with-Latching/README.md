# Start/Stop Latching (Self-Holding) Control Circuit

**Category:** Classic Control – Basic Control Circuits  
**Software:** Automation Studio 7.0  
**Supply Voltage:** 230 V AC  
**Circuit Type:** Relay / Contactor Control

## 1. Overview

This circuit demonstrates a classic **Start/Stop Latching (Self-Holding) Control Circuit**.

It uses momentary pushbuttons to energize a relay or contactor and maintain its energized state after releasing the Start button. The circuit remains ON until the Stop button is pressed or the power supply is interrupted.

## 2. Components Used

| Component | Description | Terminals |
|---|---|---|
| -GAA1 | 230 V AC power supply | PH, N |
| -SF1 | Stop pushbutton (Normally Closed) | 11–12 |
| -SF2 | Start pushbutton (Normally Open) | 13–14 |
| -KF1 | Relay / Contactor coil | A1–A2 |
| -KF1 | Normally Open auxiliary contact | 13–14 |

## 3. Circuit Diagram

The circuit is implemented and simulated using **Automation Studio 7.0**.

![alt text](image.png)

## 4. Operating Principle

### 4.1 Initial State (OFF)

- The power supply provides Phase (PH) and Neutral (N).
- The Stop pushbutton (-SF1) is normally closed.
- The Start pushbutton (-SF2) is normally open.
- The auxiliary contact (-KF1 13–14) is also open.
- The relay coil (-KF1) remains de-energized.

### 4.2 Starting

- Pressing the Start pushbutton (-SF2) closes its contacts (13–14).
- Current flows through the control circuit and energizes the relay coil (-KF1).

### 4.3 Latching (Self-Holding)

- When the relay coil (-KF1) energizes, its normally open auxiliary contact (13–14) closes.
- This auxiliary contact provides an alternative current path in parallel with the Start pushbutton.
- Releasing the Start pushbutton does not interrupt the current flowing to the relay coil.
- The relay remains energized through its auxiliary contact.

### 4.4 Stopping

- Pressing the Stop pushbutton (-SF1) opens its normally closed contacts (11–12).
- This interrupts the current flowing to the relay coil (-KF1).
- The relay de-energizes, causing its auxiliary contact (13–14) to open.
- The circuit returns to its initial OFF state.

## 5. No-Volt Release (Power Failure Behavior)

If the 230 V AC power supply fails, the relay coil loses its energization and the auxiliary contact returns to its normally open state.

When power is restored, the relay does not automatically restart. The Start pushbutton must be pressed again to energize the coil.

This behavior is known as **No-Volt Release** and prevents unexpected automatic restarting after a power interruption.

## 6. Key Learning Outcomes

- Understanding Normally Open (NO) and Normally Closed (NC) contacts.
- Understanding relay and contactor coil operation.
- Implementing a self-holding circuit using an auxiliary contact.
- Understanding parallel contact connections in control circuits.
- Understanding No-Volt Release behavior.
- Understanding the relationship between pushbuttons, auxiliary contacts, and relay coils.

## 7. Simulation

<video controls src="Automation Studio™ (DownLoadLy.iR) - [Start-Stop-with-Latching _ Electro1] 2026-12-09 02-17-34.mp4" title="Title"></video>

1. Initial state – Relay OFF.
2. Start button pressed – Relay energized.
3. Start button released – Relay remains energized.
4. Stop button pressed – Relay de-energized.

---

*This circuit is part of an ongoing Classic Control learning portfolio. The repository aims to provide practical circuit examples and explanations for students and anyone learning industrial automation.*