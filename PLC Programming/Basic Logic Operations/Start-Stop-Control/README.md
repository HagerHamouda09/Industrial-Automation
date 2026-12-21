# PLC Start-Stop Control with Latching

**Category:** PLC Programming – Basic Control  
**Software:** Siemens TIA Portal
**Programming Language:** Ladder Diagram (LAD)  
**Control Type:** Start-Stop with Self-Holding (Latching)

## Overview

This exercise implements a basic Start-Stop control circuit using a PLC. It demonstrates how to control an output using two push buttons and a latching mechanism in Ladder Logic.

The Start button activates the output, while the holding contact maintains its state after the button is released. The Stop button interrupts the control logic and deactivates the output.

## Circuit Diagram

![alt text](Circuit.png)

## Operating Principle

- **Start:** Pressing the normally open physical push button activates the PLC input, allowing the output to energize.
- **Latching:** A normally open ladder contact associated with the output provides a self-holding path, keeping the output active after releasing Start.
- **Stop:** The physical Stop push button uses a normally closed contact. Pressing it interrupts the input signal, opening its normally open ladder instruction and deactivating the output.

## Input and Output Configuration

| Signal | Hardware Contact | Ladder Instruction |
|--------|------------------|--------------------|
| Start  |        NO        |        NO          |
| Stop   |        NC        |        NO          |

**Important:** The NO/NC designation of a Ladder Logic instruction describes how it evaluates the PLC memory bit, not the physical contact type of the push button.

## Simulation

Simulation Note: The Stop input is initialized to logic 1 to represent the normally closed physical push button when it is not pressed. Pressing Stop changes the input to logic 0, interrupting the control logic.

[Watch the full circuit simulation](Simulation.mp4)

---

This exercise demonstrates the fundamentals of PLC digital inputs, outputs, and self-holding logic, forming a foundation for more advanced motor control applications.