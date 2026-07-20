# Bare-Metal Embedded FSM & Robotic Kinematics Lab

[![Platform: ARM Cortex-M4](https://img.shields.io/badge/Platform-ARM%20Cortex--M4-blue.svg)](http://www.arm.com/)
[![Language: Pure C](https://img.shields.io/badge/Language-Pure%20C-green.svg)](https://en.wikipedia.org/wiki/C_(programming_language))
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A low-level engineering repository executing optimized **Data-Driven Finite State Machines (FSM)** on bare-metal architectures (specifically targeted at the TI Tiva C Series / TM4C123 Cortex-M4 framework). 

The primary architectural goal of this firmware architecture is to **minimize algorithmic execution time ($O(1)$ transitions) by shifting complexity from traditional switch-case branching into optimized matrix look-up data structures.**

---

## 📂 Repository File Structure

```text
├── src/
│   ├── main.c              # Core FSM Engine Loop & State Data Arrays
│   ├── pll.c               # 80 MHz SysClock Initialization Registers
│   ├── systick.c           # Precise hardware timer configuration (UT.6.01x)
│   └── motors.c            # Stepper / DC Motor hardware pin assignments
├── include/
│   ├── pll.h
│   ├── systick.h
│   └── fsm_types.h         # Optimized struct & typedef declarations
└── README.md
```
## 🚀 Architectural Foundations

### 1. Data-Driven Topology vs. Conditional Code
Traditional software implementations utilize long, conditional `if/else` or `switch-case` branches that scale poorly as states expand. This repository implements static table-lookup arrays. State transitions occur deterministically in a single clock cycle based entirely on hardware input mask array indexing:

```c
// The entire runtime execution engine simplifies to 3 lines
Set_Outputs(FSM[currentState].Out);
SysTick_Wait(FSM[currentState].Time);
currentState = FSM[currentState].Next[Read_Inputs()];
```
### 2. Low-Level Type Optimization
* **`uint8_t` vs `unsigned char`:** To enforce strict structural alignment and data portability across target cross-compilers, all 8-bit variables utilize the explicit-width integer definitions from `<stdint.h>`.
* **Self-Referencing Aliases:** Structures are declared utilizing a tagged definition blueprint (`struct State`) to allow self-referencing array indexing pointers internally before compiling the final `State_t` type nickname shortcut.

### 3. Register-Level Clock Infrastructure
* **PLL Acceleration:** The Phase-Locked Loop registers (RCC and RCC2) are configured to turbocharge the raw 16 MHz external crystal vibration up to a steady 80 MHz master System Clock.
* **SysTick Watchdog:** The 24-bit core countdown timer (`STCTRL`, `STRELOAD`, `STCURRENT`) is initialized directly to the internal clock line. At 80 MHz, each cycle represents exactly 12.5 ns, allowing microsecond-accurate state delays by writing values straight to the countdown window.

---

## 🛠️ The FSM Progression Roadmap

### Phase 1: Odd Number Sequence Counter
Tracks if an arbitrary pulse line contains an even or odd total of positive occurrences. Maps a 2-state topology (`EVEN`, `ODD`) directly to standard numerical states.

```c
typedef struct {
    uint8_t Out;
    uint32_t Time;
    uint8_t Next[2]; // Index-based state transitions
} State_t;

State_t FSM[2] = {
  {0, 1, {0, 1}},  // State 0 (EVEN): Stays on 0 if Even, jumps to 1 if Odd
  {1, 1, {1, 0}}   // State 1 (ODD):  Stays on 1 if Odd, loops back to 0 if Even
};
```
### Phase 2: Dual-Axis Traffic Light Controller
Coordinates crossing vehicle directions safely using multi-bit tracking (`Go North`, `Wait North`, `Go East`, `Wait East`) mapping directly to cross-register Red-Yellow-Green configurations.

### Phase 3: Kinematic Line Follower
Controls a two-motor differential drive platform using dual photosensors to navigate a dark track boundary via three discrete tracking states (`Center`, `Adjust Right`, `Adjust Left`).

---

## 🤖 The Inside-Wall Autonomous Stepper Robot

### The Structural Bottleneck
Upgrading the vehicle to navigate inner walls introduced a hardware constraints bottleneck: the output layer required a dynamic **Two-Phase Full-Step Stepper Motor Waveform Sequence** (`5 → 6 → 10 → 9`).

```text
    Decimal 5  (0101) -> Coils A & B active
    Decimal 6  (0110) -> Coils A' & B active
    Decimal 10 (1010) -> Coils A' & B' active
    Decimal 9  (1001) -> Coils A & B' active
```
Writing code loops inside the runtime loop would violate the constant-time design constraint. The solution was **State-Space Expansion**: expanding the table into a **10-State Masterpiece**, where each individual micro-step sequence is assigned its own row in the data structure matrix.

```text
 [Forward Step 1: Out=5]  ──> [Forward Step 2: Out=6]
           ▲                               │
           │                               ▼
 [Forward Step 4: Out=9]  <── [Forward Step 3: Out=10]
           │
           └─── Double Collision (Input 11) ───> Reverses out via BACKWARD buffer sequence
```
### Implemented Recovery & Edge-Case Behavior
* **Physical Torque Threshold:** The FSM mandates that the basic 4-step sequence (`5 → 6 → 10 → 9`) must reach hardware execution completion before the sensor input lines are legally sampled again. This prevents inductive phase drops and motor stalling.
* **Double Collision Handling:** Upon receiving a dual bumper impact (`11`), the matrix routes the state pointer directly into a hardcoded reversing array sequence before looping immediately back to forward execution parameters.

---

## 📈 Optimization Roadmap & Hysteresis Integration

The current baseline physical model utilizes mechanical noise and microsecond timing asymmetries to escape alignment traps. However, a more robust architectural upgrade is slated for production updates to prevent **Limit Cycle Oscillations** (infinite ping-pong bouncing inside narrow 90° corners):

* **Blind Escape State Buffers:** Expanding the matrix template layout to decouple from the environmental sensor lines immediately following an impact. 
* **Mandatory Turning Sequence:** Forcing the system to execute a strict, multi-step backward clearance *combined* with an asymmetric spin turn before returning the pointer to the standard `FORWARD` sequence. This removes environmental state traps and guarantees zero-radius escape vectors.

---

