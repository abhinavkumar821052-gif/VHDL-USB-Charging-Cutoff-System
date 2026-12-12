# VHDL-Based Automatic USB Charging Cut-Off System

## Project Overview
This project presents a VHDL-based automatic USB charging cut-off system. It detects when the charging current remains at or below **100 mA** for a defined confirmation period and then disables charging by setting the charger-enable signal low.

The design was developed and simulated using **Xilinx Vivado**.

## Working Principle
1. The system monitors the input charging-current value.
2. When the current is above 100 mA, charging remains enabled and the low-current confirmation counter is reset to zero.
3. When the current is at or below 100 mA, the confirmation counter increments.
4. If the current rises above 100 mA before the counter reaches 10, the counter resets.
5. If the low-current condition continues for 10 consecutive counts, the system sets `charger_enable = 0` and `battery_full = 1`.
6. The cut-off condition remains active until the system is reset.

## Main Design Conditions
| Condition | System response |
|---|---|
| Current > 100 mA | Charging remains ON; counter resets |
| Current ≤ 100 mA for fewer than 10 consecutive counts | Confirmation counter increments |
| Current returns above 100 mA before count 10 | Counter resets |
| Current ≤ 100 mA for 10 consecutive counts | Charging is disabled; battery-full signal is asserted |

## Simulation and Test Scenarios
- **Normal charging:** A current value such as 1000 mA keeps charging enabled.
- **Temporary low current:** A value of 80 mA followed by recovery to 500 mA resets the counter before the cut-off condition is reached.
- **Sustained low current:** A value of 80 mA maintained for 10 consecutive counts triggers the charging cut-off.

## Tools and Technologies
- VHDL
- Xilinx Vivado
- Digital design and simulation

## Important Note
This project is a digital simulation model. It does not directly sense the physical charging current. A practical hardware implementation would require a current-sensing circuit, an ADC or suitable interface, a switching element, and a calibrated timing arrangement.

## Project File
The project report is provided as **VLSI_PROJECT.pdf** in this repository.

## Author
Abhinav Kumar
