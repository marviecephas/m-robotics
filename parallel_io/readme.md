# Parallel I/O Documentation

This repository contains the foundational documentation for understanding hardware ports, memory registers, bitwise operations, and a practical C++ implementation of a switch-controlled LED circuit[cite: 1].

---

## 1. Port Fundamentals

A port has a series of pins that carry information in or out of the system[cite: 1]. There are 4 types of ports[cite: 1]:

*   **Parallel:** Information is carried across pins simultaneously[cite: 1].
*   **Serial:** Information is carried one at a time[cite: 1].
*   **Analog:** Information carried on it is continuous[cite: 1].
*   **Time:** Information carried on it is in the time domain[cite: 1].

### Registers and Pin States
*   A port consists of a direction register and a data register[cite: 1].
*   The direction of a pin is determined by the direction register[cite: 1]. 
*   In the direction register, the pins with bit 0 are inputs while the bits 1 are outputs[cite: 1].
*   In a port, each pin represents exactly one bit[cite: 1].
*   When reading a pin's data or voltage level, it is mapped to 0 if high or 1 if low[cite: 1]. Same is done when outputting to a pin[cite: 1].

---

## 2. Bitwise Operations

Data registers are just numbers with each bit representing a pin[cite: 1]. To get or set a pin's value, bitwise operations are done[cite: 1]. The following bitwise operators are most likely used[cite: 1]:

*   **`&` (AND Operator):** Returns 1 when both bits compared are 1[cite: 1].
*   **`|` (OR Operator):** Returns 1 when either bits compared is 1[cite: 1].
*   **`~` (NOT Operator):** Returns the opposite bit[cite: 1].
*   **XOR Operator:** Returns 1 if both bits are different[cite: 1].
*   **`<<` (Left Shift Operator):** Moves left the number of times specified and adds zeros[cite: 1].
*   **`>>` (Right Shift Operator):** Moves right a number of specified times and adds zeros[cite: 1].

---

## 3. Hardware & Memory Architecture

*   In writing or reading data registers, the values are constantly changing, therefore `volatile` is used to declare a register[cite: 1]. This way the compiler won't try to optimize it[cite: 1].
*   The pointer of this register isn't in RAM but on the chip, therefore this is specified with a keyword[cite: 1].
*   On the hardware, data are stored in a latch (flip-flop circuits) that stores exactly one bit, thus each pin has a corresponding latch[cite: 1].

**Hardware Data Flow:**
Memory data register in CPU $\rightarrow$ Chip register $\rightarrow$ Latch $\rightarrow$ Pin[cite: 1]

---

## 4. Implementation: Switch & LED Circuit

**Problem:** Read a switch state and turn on/off a LED[cite: 1].

### Hardware Setup
The visualized hardware connection was: 5V $\rightarrow$ 10k$\Omega$ resistor $\rightarrow$ (switch $\rightarrow$ ground) || (pin 2)[cite: 1]. Then pin 8 $\rightarrow$ LED $\rightarrow$ ground[cite: 1].

*   **Floating Pins:** To avoid floating pins, which occur when a pin is not connected to anything and reads noise, a 10k$\Omega$ pullup resistor is connected to the switch in parallel with pin 2 to ground[cite: 1].
*   **Switch Open:** When the switch is open, current flows to pin 2 to ground[cite: 1]. By voltage division, pin 2 is at 5V due to its extremely high impedance[cite: 1].
*   **Switch Closed:** When the switch is closed, pin 2 is at 0V as the equivalent resistance in their parallel circuit is 0 and also voltage division[cite: 1].

**Circuit Mathematics:**
$V_{pin} = 5\text{V} \cdot \left(\frac{R_{eq}}{R_{eq} + 10\text{k}\Omega}\right)$[cite: 1]
$R_{eq} = \frac{R_{pin2} \cdot R_{switch\_circuit}}{R_{pin2} + R_{switch\_circuit}}$[cite: 1]
Since $R_{switch\_circuit} = 0$, then $R_{eq} = 0$, resulting in $V_{pin2} = 0\text{V}$[cite: 1].

### Software Implementation (C++)
The code was implemented in C++ and the process simulated[cite: 1]. 

*   After creating the data and direction registers with `volatile`, the input of pin 2 was set from a command line argument[cite: 1].
*   The command line argument was the state of the switch, 0 for closed and 1 for open[cite: 1].
*   Finally the output pin 8 was set after reading pin 2[cite: 1].
*   In this case, the pins were set to the same values rather than checking if high or low as they both gave the same result[cite: 1].
*   Pins are bits and they read from right to left starting with index 0[cite: 1].

**Core Logic:**
```cpp
// Initialization
pin2 = 0b01000000; //[cite: 1]
pin8 = 0b00000001; //[cite: 1]

// Bit shifting logic based on switch state
pin2 = (switch << 6); //[cite: 1]
pin8 = pin2 >> 6;     //[cite: 1]
PORTA |= pin8;        //[cite: 1]