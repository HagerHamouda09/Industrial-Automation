

# Dual Interlocked Start/Stop Latching Control Circuit with Indicator Lamps

**Category:** Classic Control – Protection and Interlocking  
**Software:** Automation Studio 7.0  
**Supply Voltage:** 230 V AC  
**Circuit Type:** Dual Relay / Contactor Control with Electrical Interlocking and Status Indication

## 1. Overview

This circuit demonstrates a **Dual Interlocked Start/Stop Latching Control Circuit with Indicator Lamps**.

It controls two separate relay or contactor coils (-KF1 and -KF2), ensuring that only one coil can be energized at a time through electrical interlocking.

Each coil has its own Start and Stop pushbuttons and a normally open auxiliary holding contact. Additional normally closed auxiliary contacts provide interlocking between the two control branches.

Two indicator lamps show which coil is currently energized.

This arrangement is commonly used in applications such as forward/reverse motor control or other systems requiring two mutually exclusive operating states.

## 2. Components Used

**Control Elements**
- Two relay/contactor coils: -KF1 and -KF2.
- Start pushbuttons: -SF3 and -SF2 (Normally Open).
- Stop pushbuttons: -SF4 and -SF1 (Normally Closed).

**Auxiliary Contacts**
- NO holding contacts (13–14) for both coils.
- NC electrical interlocking contacts (21–22) for both coils.
- NO indicator contacts (33–34) for both coils.

**Indicator Lamps**
- -EA1: Indicator lamp for -KF1.
- -EA3: Indicator lamp for -KF2.

**Power Supply**
- 230 V AC control supply.

## 3. Circuit Diagram

The circuit is implemented and simulated using **Automation Studio 7.0**.

![alt text](Circuit.png)

## 4. Operating Principle

### 4.1 Initial State (Both Coils OFF)

- Both relay/contactor coils (-KF1 and -KF2) are de-energized.
- Both Start pushbuttons (-SF3 and -SF2) are normally open.
- Both Stop pushbuttons (-SF4 and -SF1) are normally closed.
- Both holding contacts (13–14) are open.
- Both normally closed interlock contacts (21–22) are closed.
- Both indicator lamps (-EA1 and -EA3) are OFF.

### 4.2 Starting -KF1

- Pressing the Start pushbutton (-SF3) energizes coil -KF1, provided its Stop and interlock paths are closed.
- The normally open auxiliary contact (-KF1 13–14) closes, creating a self-holding path.
- Releasing -SF3 does not interrupt the current flowing to the coil.
- The normally closed interlock contact (-KF1 21–22) in the -KF2 branch opens, preventing -KF2 from being energized.
- The normally open indicator contact (-KF1 33–34) closes, turning ON indicator lamp -EA1.

### 4.3 Stopping -KF1

- Pressing the Stop pushbutton (-SF4) opens its normally closed contacts (11–12).
- This interrupts the current flowing to coil -KF1.
- The coil de-energizes, causing its auxiliary contacts to return to their normal states.
- The holding contact (13–14) opens, and the interlock contact (21–22) closes again.
- The indicator contact (33–34) opens, turning OFF lamp -EA1.

### 4.4 Starting -KF2

- Once -KF1 is de-energized, its normally closed interlock contact (21–22) returns to its closed state.
- Pressing the Start pushbutton (-SF2) energizes coil -KF2.
- The normally open auxiliary contact (-KF2 13–14) closes and maintains the energized state after releasing -SF2.
- The normally closed interlock contact (-KF2 21–22) in the -KF1 branch opens, preventing -KF1 from being energized.
- The normally open indicator contact (-KF2 33–34) closes, turning ON indicator lamp -EA3.

### 4.5 Stopping -KF2

- Pressing the Stop pushbutton (-SF1) opens its normally closed contacts (11–12).
- This interrupts the current flowing to coil -KF2.
- The coil de-energizes, opening its holding and indicator contacts and closing its interlock contact again.
- Indicator lamp -EA3 turns OFF.
- Both control branches return to their initial state.

## 5. Electrical Interlocking

Electrical interlocking prevents the two coils from being energized together during normal sequential operation.

It works through the normally closed auxiliary contacts (21–22):

- When -KF1 is energized, its interlock contact opens the -KF2 control branch.
- When -KF2 is energized, its interlock contact opens the -KF1 control branch.
- Therefore, the active coil prevents the other coil from starting.

**Practical Note:** Electrical interlocking alone may not prevent both contactors from attempting to energize if both Start buttons are pressed at almost exactly the same time from the initial OFF state. This is a potential race condition. In real-world forward/reverse motor starter applications, electrical interlocking is commonly combined with mechanical interlocking to provide an additional safeguard against simultaneous contactor closure.

## 6. Indicator Lamp Operation

The circuit uses two normally open auxiliary contacts (33–34) to control the indicator lamps:

- **-EA1:** Turns ON when -KF1 is energized.
- **-EA3:** Turns ON when -KF2 is energized.

| Operating State | -KF1 | -KF2 | -EA1 | -EA3 |
|---|---|---|---|---|
| Initial OFF | OFF | OFF | OFF | OFF |
| -KF1 active | ON | OFF | ON | OFF |
| -KF2 active | OFF | ON | OFF | ON |

## 7. Simulation

1. Initial state – Both coils OFF and both lamps OFF.
2. -KF1 activated – Coil -KF1 energized and lamp -EA1 ON.
3. -KF1 latched – Release the Start button and verify that -KF1 remains energized.
4. -KF2 blocked – Attempt to start -KF2 while -KF1 is active.
5. -KF1 stopped – Press -SF4 and verify that -KF1 and -EA1 turn OFF.
6. -KF2 activated – Coil -KF2 energized and lamp -EA3 ON.
7. -KF2 blocked – Attempt to start -KF1 while -KF2 is active.
8. -KF2 stopped – Press -SF1 and verify that -KF2 and -EA3 turn OFF.

## 9. Simulation Video

[Watch the full circuit simulation](Simulation.mp4)

---

*This circuit is part of an ongoing Classic Control learning portfolio. The repository aims to provide practical circuit examples and explanations for students and anyone learning industrial automation.*

