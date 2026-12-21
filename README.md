# BC547 NAND Gate 

A **NAND logic gate** built on a breadboard using two **BC547** NPN transistors, two tactile push buttons, and an LED. 

## Circuit Summary
Two BC547 transistors connected in series pull the output node toward ground (`0`) **only** when both push buttons (`A` and `B`) are pressed at the same time. In all other states, the pull-up path keeps the LED **ON** (`1`).

- **Transistors:** 2× BC547 
- **Inputs:** 2× Push buttons
- **Output:** 1× LED
- **Resistors used:** `1 kΩ` pull-up, `220 Ω` or `470 Ω` LED current-limiting resistor, `10 kΩ` base resistors
- **Supply:** 5V–9V DC

## Timelapse: 

Go to https://lapse.hackclub.com/timelapse/AT30tKaQtRzg

## Truth Table & Build Test Log
| Button A | Button B | Expected LED | First Test Result | Final Result |
| :--- | :--- | :--- | :--- | :--- |
| 0 (Open) | 0 (Open) | 1 (ON) | ON | **1 (ON)** |
| 0 (Open) | 1 (Pressed) | 1 (ON) | ON | **1 (ON)** |
| 1 (Pressed) | 0 (Pressed) | 1 (ON) | ON | **1 (ON)** |
| 1 (Pressed) | 1 (Pressed) | 0 (OFF) | Stayed ON at first | **0 (OFF)** |

## Debugging Notes (What Went Wrong & Fix)
- **Issue:** The LED stayed ON even when pressing both buttons.
- **Root causes to check:** Transistor pinout, pushbutton orientation, wiring mistakes, wrong resistor values. 
- **Fix:** Changing the direction of the pushbutton to fix the wiring issue. 

---

<img width="5888" height="2704" alt="NAND Gate - Breadboard View 1" src="https://github.com/user-attachments/assets/fd2891eb-a645-48a3-8496-a12067364967" />



