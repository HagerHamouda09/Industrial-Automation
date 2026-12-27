# Reusable Star-Delta Motor Starter Using a Function Block (FB)

**Category:** PLC Programming – Motor Control and Reusable Logic  
**PLC:** Siemens S7-1200  
**Software:** TIA Portal / S7-PLCSIM V21  
**Programming Language:** Ladder Diagram (LAD)  
**Control Type:** Star-Delta Motor Starting  
**Program Organization:** Function Block (FB)

## Overview

This exercise demonstrates how to implement a reusable Star-Delta motor starter inside a Function Block (`FB1`).

The Function Block controls the main, star, and delta contactors and uses an internal TON timer to determine the transition from Star to Delta. Its Instance Data Block stores the timer's state and elapsed time across PLC scans.

Using an FB makes it possible to reuse the same motor control logic for multiple motors by assigning a separate Instance DB to each instance.

## Circuit Diagram

![alt text](Interface.png)

![alt text](MainContactor.png)

![alt text](Star.png)

![alt text](Delta.png)

## Operating Principle

- **Starting:** Pressing the Start pushbutton energizes the main contactor (`Q-Main`), which is maintained through a self-holding contact.
- **Star Starting:** Once the main contactor is energized, the internal TON timer (`#Timer`) starts counting for 5 seconds. During this period, the star contactor (`Q-Star`) is energized.
- **Transition:** After 5 seconds, the timer output (`#Timer.Q`) becomes TRUE, switching OFF the star contactor.
- **Delta Running:** The delta contactor (`Q-Delta`) is energized after the timer completes and the star contactor is OFF.
- **Stopping:** Activating the Stop pushbutton breaks the main contactor's holding circuit and de-energizes the contactors.

## Function Block Interface Configuration

| Parameter | Data Type | Interface | Description |
|---|---|---|---|
| `Start-PB` | Bool | Input | Start pushbutton signal |
| `Stop-PB` | Bool | Input | Stop pushbutton signal |
| `Q-Main` | Bool | Output | Main contactor command |
| `Q-Star` | Bool | Output | Star contactor command |
| `Q-Delta` | Bool | Output | Delta contactor command |
| `Timer` | TON_TIME | Static | Internal 5-second transition timer |

**Instance Data Block:** `%DB1` (`FuncBlock_DB`)

The `#Timer` instance is stored in the FB's static memory and retains its timing information across PLC scans.

## Network-by-Network Operation

1. **Network 1 – Main Contactor Latching:** The Start pushbutton energizes `Q-Main`. Its parallel holding contact maintains the output until the Stop condition breaks the circuit.
2. **Network 2 – Star Contactor and Timer:** When `Q-Main` is ON, the TON timer starts with `PT = T#5s`. The star contactor remains energized while the timer is running and the delta contactor is OFF.
3. **Network 3 – Delta Contactor:** When the timer completes, `#Timer.Q` becomes TRUE. The star contactor is switched OFF, and the delta contactor is energized when the main contactor is ON and the star contactor is OFF.

## Simulation

[Watch the full circuit simulation](<u>Simulation.mp4</u>)

## Conclusion

This exercise demonstrates how a Function Block can combine reusable motor control logic with internal memory. By storing the transition timer inside the FB's Instance DB, each motor instance can maintain its own timing state without requiring a separate external timer for every call.