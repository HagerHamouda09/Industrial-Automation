# PLC Level 2 – Intermediate PLC Programming

**PLC:** Siemens S7-1200  
**Software:** TIA Portal / S7-PLCSIM V21  
**Programming Language:** Ladder Diagram (LAD)  
**Implementation:** PLC Simulation

## Overview

This section documents intermediate PLC programming exercises completed using Siemens TIA Portal and S7-PLCSIM.

It covers arithmetic and data conversion instructions, analog signal scaling, data organization, reusable PLC programming concepts, system and clock memory, and tools for monitoring and troubleshooting PLC programs.

The exercises are organized into the following topics:

## 1. Comparison and Data Handling Instructions

Instructions used to compare values, transfer data, and perform arithmetic operations.

| Exercise | Description |
|---|---|
| Comparator Instructions | Comparing integer and double-word values using Greater Than (`>`) and Equal To (`==`). |
| MOVE Instruction | Transferring a value from one memory location to another. |
| CALCULATE Instruction | Performing arithmetic operations using multiple input values and an expression. |

## 2. Data Conversion and Rounding Instructions

Instructions used to convert between data types and apply different rounding operations.

| Exercise | Description |
|---|---|
| CONV Instruction | Converting REAL values to INT. |
| Rounding Instructions | Using ROUND, CEIL, FLOOR, and TRUNC to obtain integer values from REAL inputs. |

## 3. Analog Signal Processing and Scaling

Working with analog values and converting between raw PLC values and engineering units.

| Exercise | Description |
|---|---|
| Analog Input Scaling | Converting raw analog input values into engineering units. |
| Analog Output Scaling | Scaling frequency setpoints into raw analog output values for VFD frequency control. |

## 4. Data Blocks and Data Organization

Organizing PLC variables and managing data across program blocks.

| Exercise | Description |
|---|---|
| Global Data Block (DB) | Creating shared variables accessible across different program blocks. |
| User-Defined Data Types (UDT) | Defining custom data structures to group related PLC variables. |
| Function Block (FB) | Implementing reusable Star-Delta motor control logic with internal timer memory. |
| Function (FC) | Implementing reusable Start-Stop motor control logic using function parameters. |

## 5. PLC Monitoring and Troubleshooting Tools

Using TIA Portal tools to monitor PLC execution, inspect variables, and troubleshoot program behavior.

| Tool | Description |
|---|---|
| Watch Table | Monitoring and modifying PLC tag values during simulation. |
| Force Table | Forcing selected PLC signals to predefined values for testing purposes. |
| Cross-Reference | Finding where PLC tags, addresses, and program elements are used throughout the project. |
| Global Library | Saving and reusing PLC blocks, data types, and other project objects across projects. |

## 6. System and Clock Memory

Using predefined CPU memory bits to simplify PLC logic and generate periodic signals.

| Topic | Description |
|---|---|
| System Memory Bits | Using predefined signals such as Always TRUE and Always FALSE. |
| Clock Memory Bits | Generating periodic signals, such as a 1 Hz clock, for blinking indicators and heartbeat applications. |

## Learning Resources

The PLC exercises are based on the following educational resource:

- **Course:** [PLC Advanced Course]

(https://youtube.com/playlist?list=PLhcrt8YtF-FjS9wnwuVHoL9b1A28D30_L&si=jByCs4ahhqD5DWjL)

- **Instructor:** [Ahmed Sobhy (Elhabid)]

Credit for the original educational content and explanations goes to the instructor.

---

This repository documents my practical learning journey in PLC programming, progressing from fundamental control logic to intermediate instructions, data organization, reusable program structures, and PLC troubleshooting tools. All exercises documented in this section were developed and tested through simulation.