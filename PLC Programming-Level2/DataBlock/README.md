# Global Data Block (DB) and Digital Signal Control

**Category:** PLC Programming – Data Blocks and Memory Management  
**PLC:** Siemens S7-1200  
**Software:** TIA Portal / S7-PLCSIM V21  
**Programming Language:** Ladder Diagram (LAD)  
**Control Type:** Digital Signal Assignment  
**Program Organization:** Global Data Block (DB)

## Overview

This exercise demonstrates how to use a Global Data Block (`GlobalDB`) to store and access shared PLC variables.

The ladder logic uses a digital input variable (`Digital1`) to control another variable (`Digital2`). Both variables are declared in the Global DB, making them accessible to different program blocks without passing them through function interfaces.

## Circuit Diagram

![alt text](GlobalDB.png)

![alt text](Circuit.png)

## Operating Principle

- When `"GlobalDB".Digital1` is TRUE (`1`), `"GlobalDB".Digital2` is energized and becomes TRUE (`1`).
- When `"GlobalDB".Digital1` becomes FALSE (`0`), `"GlobalDB".Digital2` also becomes FALSE (`0`).
- The logic continuously evaluates the input condition during PLC scan cycles.

## Global Data Block Configuration

**Data Block:** `GlobalDB`

| Variable | Data Type | Initial Value | Description |
|---|---|---|---|
| `Digital1` | Bool | FALSE | Source digital signal |
| `Digital2` | Bool | FALSE | Destination digital signal |


The variables are configured as accessible, writable, and visible in HMI engineering, allowing them to be used by external interfaces such as HMI applications.

## Global DB vs. Instance DB vs. Memory Bits

| Memory Type | Purpose | Typical Usage |
|---|---|---|
| Global DB | Shared data accessible across program blocks | Setpoints, commands, status signals, and alarms |
| Instance DB | Stores the internal state of a specific FB instance | Timer states, operating modes, and internal control variables |
| `%M` Memory | General-purpose PLC memory bits and values | Temporary flags and simple internal logic |

## Simulation

[Watch the full circuit simulation](<u>Simulation.mp4</u>)

## Conclusion

This exercise demonstrates how Global Data Blocks organize shared PLC variables and simplify communication between program blocks. They provide structured memory management and make it easier to expand a PLC project as its control logic grows.