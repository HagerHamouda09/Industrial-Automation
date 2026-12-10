# Energy-Saving Metro Escalator Control with Passenger Detection

**Category:** Classic Control – Instrumentation – Proximity Sensor Control  
**Software:** Automation Studio 7.0  
**Control Supply:** 230 V AC  
**Power Supply:** 400 V AC, Three-Phase  
**Circuit Type:** Automatic Escalator Control with Direction Selection

## 1. Overview

This circuit demonstrates an energy-saving control system for a metro escalator using passenger detection sensors and an inactivity timer.

The escalator operates in a selected direction and uses two photoelectric proximity sensors to detect passenger presence. When no passenger is detected for a preset period, the timer stops the motor to reduce unnecessary energy consumption. When a passenger is detected again, the system automatically resumes operation.

## 2. Circuit Diagram

![alt text](Circuit.png)

## 3. Operating Principle

The system combines manual direction selection with automatic passenger detection.

- **Start Pushbutton (-SF2):** Initiates escalator operation.
- **Direction Selector (-SF3):** Selects the required direction of movement.
- **Photoelectric Sensors (-BG1 and -BG2):** Detect passenger presence and activate the control circuit.
- **Inactivity Timer (-KF3):** Monitors the inactive period and stops the escalator after the preset delay.

When a passenger is detected, the control circuit is activated and the escalator operates in the selected direction. If no passenger is detected within the preset time, the timer interrupts the control circuit and stops the motor. A new sensor signal enables the escalator to start again automatically.

## 4. Direction Control and Interlocking

Two contactors (-KF1 and -KF2) control the motor's direction of rotation.

The direction selector (-SF3) determines which contactor is energized. The reversing power circuit swaps two phases of the three-phase supply to change the motor's rotation direction.

Electrical interlocking prevents both direction contactors from being energized simultaneously.

## 5. Protection and Safety Functions

- **Circuit Breaker (-QA1):** Provides short-circuit protection and manual isolation, subject to its ratings and application.
- **Thermal Overload Relay (-FC1):** Protects the motor against overload conditions by interrupting the control circuit.
- **Stop Pushbutton (-SF1):** Stops the escalator by interrupting the control supply to the control logic.
- **Electrical Interlocking:** Prevents simultaneous forward and reverse contactor operation.

## 6. Simulation Video

[Watch the full circuit simulation](Simulation.mp4)

---

*This circuit is part of my Industrial Automation learning portfolio, documenting practical control circuit designs and simulations using Automation Studio 7.0.*