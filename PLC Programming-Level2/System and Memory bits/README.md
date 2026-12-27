# PLC System and Clock Memory Bits

**Category:** PLC Programming – System and Clock Memory  
**PLC:** Siemens S7-1200  
**Software:** TIA Portal / S7-PLCSIM V21  
**Programming Language:** Ladder Diagram (LAD)  
**Control Type:** Digital Output Control Using System and Clock Memory Bits

## Overview

This exercise demonstrates how to use Siemens S7-1200 system and clock memory bits to control digital outputs.

The system memory bits provide predefined logical states, while clock memory bits generate periodic signals that can be used for blinking indicators, heartbeat signals, and timing-related applications.

## Circuit Diagram

![alt text](Configurations.png)

![alt text](SystemBits.png)

![alt text](MmeoryBits.png)


## Operating Principle

**Network 1 – Always ON and Always OFF Outputs**

- **Always ON:** `AlwaysTRUE` (`%M1.2`) drives `%Q0.0` (`Tag_7`) continuously ON while the CPU executes the logic.
- **Always OFF:** `AlwaysFALSE` (`%M1.3`) drives `%Q0.1` (`Tag_10`) continuously OFF.


**Network 2 – 1 Hz Clock Signal**

- `AlwaysTRUE` (`%M1.2`) provides a continuously TRUE condition.
- `Clock_1Hz` (`%M0.5`) generates a periodic signal.
- Both contacts are connected in series to control `%Q0.2` (`Tag_11`).
- The output switches ON and OFF at 1 Hz, with approximately 0.5 seconds in each state.

## System and Clock Memory Configuration

| Tag | Address | Function |
|---|---|---|
| `AlwaysTRUE` | `%M1.2` | Provides a constant TRUE signal |
| `AlwaysFALSE` | `%M1.3` | Provides a constant FALSE signal |
| `Clock_1Hz` | `%M0.5` | Generates a 1 Hz periodic clock signal |

These predefined bits must be enabled and configured in the CPU properties under **System and Clock Memory**.

## Simulation

[Watch the full circuit simulation](Simulation.mp4)

## Conclusion

This exercise demonstrates how system and clock memory bits can simplify PLC programming by providing constant logical states and periodic signals without requiring additional input devices or timer instructions. These signals are useful for testing, status indication, and heartbeat applications.