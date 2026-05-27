# Phase 1: Intro to Electronics & Circuit Fundamentals

This documentation covers the core physical principles of electronics, focusing on voltage manipulation, current flow, and the mathematical laws required to safely bridge different hardware components.

## Core Principles
* **Ohm's Law:** `V = I * R` (Voltage equals Current multiplied by Resistance).
* **Power Equation:** `P = I * V` (Power equals Current multiplied by Voltage).

## Voltage Division
Voltage division is a critical concept used to safely step down voltages. In a series circuit, the source voltage is distributed across the connected loads.
* The voltage dropped across a specific component is the product of the source voltage and that component's resistance, divided by the total sum of the series resistances.
* **Formula:** `V_out = V_source * (R2 / (R1 + R2))`

## Current Division
While the exact same current flows through all components in a series circuit, current splits when it encounters parallel branches.
* For two parallel components, the current flowing through one specific branch is the product of the total source current and the *other* branch's resistance, divided by the sum of both resistances.
* **Formula:** `I1 = I_total * (R2 / (R1 + R2))`

---

## Practical Application: The Logic Level Shift
**Scenario:** An Arduino outputs a 5V signal, but the receiving microcontroller has a strict 3.3V maximum input tolerance. We must step the 5V signal down using a voltage divider to prevent frying the pin.

**Given:**
* Source Voltage (`V_arduino`) = 5V
* Target Voltage (`V_controller`) = 3.3V
* Resistor 1 (`R1`) = 10 kΩ

**Objective:** Calculate the required value for Resistor 2 (`R2`), which will be physically wired in parallel with the microcontroller's input pin (connecting the signal line to Ground).

**Calculation:**
Starting from the base voltage division formula:
`V_controller = V_arduino * (R2 / (R1 + R2))`

Algebraically isolating `R2`:
`R2 = (V_controller * R1) / (V_arduino - V_controller)`

Plugging in the physical values:
`R2 = (3.3 * 10000) / (5 - 3.3)`
`R2 = 33000 / 1.7`
`R2 = 19411.7 Ω`

**Conclusion:** To safely step the 5V signal down to 3.3V, the resistor (`R2`) placed in parallel with the microcontroller should be approximately **19.4 kΩ**.