# Reusable Start-Stop Motor Control Using a Function (FC)

**Category:** PLC Programming – Reusable Logic and Function Calls  
**PLC:** Siemens S7-1200  
**Software:** TIA Portal / S7-PLCSIM V21  
**Programming Language:** Ladder Diagram (LAD)  
**Control Type:** Start-Stop with Self-Holding (Latching)  
**Program Organization:** Function (FC)

## Overview

This exercise demonstrates how to create reusable motor start-stop logic inside a Function (`FC1`) and call it multiple times from the main program.

The same function is used to control two independent motors by passing different input and output tags to each call. This reduces duplicated ladder logic and makes the program easier to maintain.

## Circuit Diagram

![alt text](Function.png)

![alt text](Motor1.png)

![alt text](Motor2.png)

## Operating Principle

- **Start:** When `Start-PB` is activated and the stop condition is healthy, the motor output is energized.
- **Self-Holding:** A parallel contact connected to `Motor` maintains the output after the Start pushbutton is released.
- **Stop:** Activating the Stop pushbutton breaks the holding circuit and de-energizes the motor output.
- **Reusable Logic:** The same FC is called twice with different tags, allowing each call to control a separate motor independently.

## Function Interface Configuration

| Parameter | Data Type | Interface | Description |
|---|---|---|---|
| `Start-PB` | Bool | Input | Start pushbutton signal |
| `Stop-PB` | Bool | Input | Stop pushbutton signal |
| `Motor` | Bool | InOut | Motor output and feedback for the holding contact |

The `Motor` parameter is configured as `InOut` so the function can read its current value through the holding contact and update it through the output coil.

## Function Calls and I/O Configuration

| Function Call | Start Input | Stop Input | Motor Output |
|---|---|---|---|
| First call | `%I0.0` (`Tag_2`) | `%I0.1` (`Tag_3`) | `%Q0.0` (`Tag_7`) |
| Second call | `%I0.2` (`Tag_8`) | `%I0.3` (`Tag_9`) | `%Q0.1` (`Tag_10`) |

Each function call receives a separate set of tags, so the two motor circuits operate independently.

## Function (FC) vs. Function Block (FB)

| Aspect | Function (FC) | Function Block (FB) |
|---|---|---|
| Memory | Does not have its own instance DB or persistent static memory | Uses an instance DB to retain static variables |
| Internal state | Persistent state must be managed externally or passed through the interface | Can manage persistent state internally |
| Timers and counters | External state may need to be passed or managed separately | Can conveniently manage timers, counters, and other stateful logic |
| Typical applications | Calculations, scaling, conversions, and reusable logic | Motor, pump, valve, and VFD control with internal operating states |

## Simulation

[Watch the full circuit simulation](Simulation.mp4)

## Conclusion

This exercise demonstrates how Functions (FCs) can be used to create reusable PLC logic and control multiple independent devices through different function calls. It also illustrates how an `InOut` parameter can provide feedback to a function, enabling a seal-in circuit without duplicating the ladder logic.