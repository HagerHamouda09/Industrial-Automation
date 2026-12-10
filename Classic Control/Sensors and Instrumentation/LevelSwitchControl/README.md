# Three-Pump Tank Level Control with Float Switches

**Category:** Classic Control – Instrumentation – Level Control  
**Software:** Automation Studio 7.0  
**Control Supply:** 230 V AC  
**Circuit Type:** Manual and Automatic Multi-Pump Level Control

## 1. Overview

This circuit demonstrates a four-level tank control system using four float switches to monitor water level and control three pumps in stages.

The system supports both manual and automatic operation. In automatic mode, the pumps are activated progressively as the water level rises, while an alarm is triggered when the water reaches the highest level.

## 2. Circuit Diagram

**Manual Part** 

![alt text](Manual.png)

**Automatic Part**

![alt text](Automatic.png)

**Full Circuit**

![alt text](Circuit.png)


## 3. Operating Modes

The system provides two operating modes selected through the mode selector switch (-SF2).

**Manual Mode**

Each pump can be operated independently using its dedicated Start and Stop pushbuttons. Individual latching circuits maintain pump operation until the corresponding Stop button or the common Stop button (-SF1) is pressed.

**Automatic Mode**

The float switches control the pumps according to the detected water level:

| Water Level | Pump 1 | Pump 2 | Pump 3 | Alarm |
|-------------|--------|--------|--------|-------|
|     F1      |   ON   |  OFF   |  OFF   |  OFF  |
|     F2      |   ON   |  ON    |  OFF   |  OFF  |
|     F3      |   ON   |  ON    |  ON    |  OFF  |
|     F4      |   ON   |  ON    |  ON    |  ON   |

As the water level rises, additional pumps are activated to increase pumping capacity. At the highest level (F4), the alarm (-PJ1) is also activated.

## 4. Relay-Based Control and Isolation

Intermediate control relays separate the float-switch and manual control logic from the pump contactor control circuits.

In automatic mode, relays (-KF4, -KF5, and -KF7) respond to the float-switch signals and control the corresponding pump stages through relays (-KF8, -KF9, and -KF10).

In manual mode, the individual pump latching relays (-KF1, -KF2, and -KF3) can activate the same pump control stages independently.

This arrangement allows both operating modes to control the pumps through a shared contactor-driving layer.

## 5. Protection and Alarm Functions

- **Common Stop (-SF1):** Interrupts the control supply and stops the operating pump stages.
- **High-Level Alarm (-PJ1):** Activates when the water reaches the highest float switch (F4), indicating a high-level condition.

## 6. Simulation Video

[Watch the full circuit simulation](Simulation.mp4)

---

*This circuit is part of my Industrial Automation learning portfolio, documenting practical control circuit designs and simulations using Automation Studio 7.0.*