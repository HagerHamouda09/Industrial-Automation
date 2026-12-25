# PLC Programming Fundamentals – Siemens S7-300

**Category:** Industrial Automation – PLC Programming  
**PLC:** Siemens S7-300  
**Software:** Siemens TIA Portal  
**Programming Language:** Ladder Diagram (LAD)  
**Focus:** Basic Control Logic, Motor Control, Timers, Counters, and Edge Detection

## Overview

This section documents practical PLC programming exercises developed using the **Siemens S7-300 PLC** and programmed in Ladder Diagram (LAD) through Siemens TIA Portal.

The exercises cover fundamental PLC instructions and control techniques, progressing from basic Start/Stop logic and output latching to motor protection, automatic sequencing, edge detection, timer operations, and counting functions.

All exercises are developed and tested through PLC simulation.

## Topics Covered

### 1. Basic PLC Control Logic

- **Start/Stop Control with Latching:** Implementing a conventional seal-in circuit using a parallel holding contact.
- **Set/Reset Instructions:** Using `-(S)-` and `-(R)-` coils to latch and reset output states.
- **SR and RS Flip-Flops:** Implementing Reset-Dominant and Set-Dominant latching functions and understanding their priority behavior.

### 2. Motor Control and Protection

- **Motor Start/Stop with Centralized Protection:** Using internal PLC Markers (`%M`) to combine overload, circuit-breaker, and thermal protection conditions into a single permissive signal.
- **Automatic Forward/Reverse Control:** Using TON timers to sequence motor direction changes.
- **Electrical and Software Interlocking Concepts:** Understanding the conditions required to prevent conflicting motor-direction commands.

### 3. Edge Detection

- **Positive Edge (`P`):** Detecting a rising signal transition (`0` → `1`).
- **Negative Edge (`N`):** Detecting a falling signal transition (`1` → `0`).
- **Edge Memory:** Using dedicated Marker bits to store previous signal states.
- **Event Latching:** Combining edge-detection instructions with Set coils to capture short-duration events.

### 4. IEC Timer Instructions

The following IEC timer instructions have been covered:

| Timer | Description | Main Function |
|---|---|---|
| TON | On-Delay Timer | Delays output activation |
| TOF | Off-Delay Timer | Delays output deactivation |
| TP | Pulse Timer | Generates a fixed-duration output pulse |

Practical exercises include:
- 5-second On-Delay and Off-Delay timer operations.
- 10-second pulse generation using TP.
- Timer-based automatic Forward/Reverse motor sequencing.

**Note:** The Retentive On-Delay Timer (RTO) is not included in the covered exercises.

### 5. IEC Counter Instructions

| Counter | Description | Main Function |
|---|---|---|
| CTU | Count Up | Increments the current count on rising edges |
| CTD | Count Down | Decrements the current count on rising edges |
| CTUD | Count Up/Down | Supports both incrementing and decrementing |

Practical exercises include:
- Counting input pulses up to a preset value.
- Loading a preset value and counting down to zero.
- Bidirectional counting with separate upper and lower output conditions.
- Using Reset and Load inputs to control the current count.

## PLC Programming Concepts

Throughout these exercises, the following concepts are practiced:

- Digital inputs and outputs (`%I` and `%Q`).
- Internal PLC memory and Markers (`%M`).
- Normally Open (NO) and Normally Closed (NC) Ladder Logic instructions.
- Output latching and self-holding circuits.
- Timer instance Data Blocks and elapsed-time monitoring (`ET`).
- Counter instance Data Blocks and current-value monitoring (`CV`).
- Rising-edge and falling-edge detection.
- Preset values (`PT` and `PV`).
- Sequential control logic and protection permissives.

## Simulation

All exercises are tested using PLC simulation to monitor input conditions, output states, timer behavior, counter values, and the execution of Ladder Logic networks.

## Learning Resource:

PLC Course for Beginners – From Zero
Instructor: Ahmed Sobhy (Elhabid)

https://youtube.com/playlist?list=PLhcrt8YtF-FhyfZDv_9RVssEl6PL9_svf&si=fsm5xtZPxSwzIXy9

This portfolio is based in part on the PLC learning materials presented in this course by Ahmed Sobhy (Elhabid).

---

This collection provides practical experience with fundamental Siemens S7-300 PLC programming concepts, building a foundation for more advanced industrial automation applications involving sequential control, motor management, and PLC-based process automation.