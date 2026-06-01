
## FPGA-Based Automatic Washing Machine Controller  


# KHULNA UNIVERSITY OF ENGINEERING & TECHNOLOGY


# TABLE OF CONTENTS

1. Introduction  
2. System Block Diagram  
3. State Diagram  
4. Working Procedure  
5. Unique Contributions  
6. Timing Model  
7. Mode Configuration  
8. Input and Output Signals  
9. Safety Mechanisms  
10. Hardware Implementation  
11. Testing and Verification  
12. Limitations and Future Work  
13. Conclusion  

---

# 1. INTRODUCTION

## 1.1 Background

Modern washing machines use digital controllers to manage:

- Water filling  
- Washing  
- Rinsing  
- Spinning  
- Draining  

These steps must be executed sequentially with precise timing.

FPGA-based systems provide:

- Parallel execution  
- Deterministic timing  
- Hardware-level control  
- Real-time response  

---

## 1.2 Motivation

Microcontrollers:

- Sequential execution  
- Latency in control  

FPGA systems:

- True parallel hardware  
- Faster response  
- Reconfigurable architecture  
- Better real-time performance  

---

## 1.3 Objectives

- Design 7-state Moore FSM  
- Build 8×8 memory register file  
- Implement ALU  
- Integrate full FPGA system  
- Ensure hardware safety  
- Display outputs via LEDs, 7-seg, LCD  

---

# 2. SYSTEM BLOCK DIAGRAM

The system uses a modular FPGA architecture.

## Figure 2.1: System Block Diagram

![System Block Diagram](assets/block_diagram.png)

---

## Control Unit (FSM)

Implements 7-state Moore FSM controlling all operations.

---

## Memory Module

Stores:

- FSM state  
- Timer values  
- Rinse counter  
- Mode selection  

---

## ALU Module

Operations:

- ADD  
- SUB  
- CMP  
- INC  
- DEC  

---

## Supporting Modules

- Clock Divider  
- Mode Selector  
- Timer Module  
- Motor Controller  
- LED Indicator  
- 7-Segment Display  
- I2C LCD Driver  

---

## Figure 2.2: System Architecture

![System Architecture](assets/system%20archi.png)

---

# 3. STATE DIAGRAM

## 3.1 Moore FSM

Outputs depend only on state.

---

## 3.2 States

| State | Name |
|------|------|
| 0 | IDLE |
| 1 | FILL_WATER |
| 2 | WASH |
| 3 | RINSE |
| 4 | SPIN |
| 5 | DRAIN |
| 6 | COMPLETE |

---

## Figure 3.1: FSM Diagram

![FSM Diagram](assets/state.png)

---

## 3.3 Transition Table

| State | Condition | Next |
|------|------|------|
| IDLE | start | FILL |
| FILL | water full | WASH |
| WASH | done | RINSE |
| RINSE | counter < limit | RINSE |
| RINSE | counter ≥ limit | SPIN |
| SPIN | done | DRAIN |
| DRAIN | done | COMPLETE |
| ANY | cancel | IDLE |

---

## Figure 3.2: State Flow

![State Flow](assets/state%20digram%20.png)

---

## Figure 3.3: Flow Chart

![Flow Chart](assets/flow%20chart.png)

---

# 4. WORKING PROCEDURE

## 4.1 Top Module

Handles:

- FSM control  
- Timer loading  
- ALU operation  
- Memory updates  

---

## 4.2 Timer Logic

T(n+1) = T(n) - 1  

---

## 4.3 FSM Logic

State(t+1) = f(State, Inputs, Timer)

---

## 4.4 ALU

Operations:

- ADD  
- SUB  
- CMP  
- INC  
- DEC  

---

## 4.5 Memory Map

| Addr | Function |
|------|----------|
| 0 | State |
| 1 | Wash |
| 2 | Rinse |
| 3 | Spin |
| 4 | Drain |
| 5 | Counter |
| 6 | Mode |
| 7 | Reserved |

---

## 4.6 Mode Selector

| Mode | Wash | Rinse | Spin |
|------|------|------|------|
| Quick | 5 | 3 | 4 |
| Normal | 10 | 5 | 6 |
| Heavy | 15 | 8 | 10 |

---

## 4.7 Clock Divider

100 MHz → 1 Hz

---

## Figure 4.1: Components

![Components](assets/compoment%20.png)

---

## Figure 4.2: Operation Flow

![Operation Flow](assets/operation%20flow.png)

---

# 5. UNIQUE CONTRIBUTIONS

## Multi-Cycle Rinse Engine

Supports configurable rinse cycles using ALU counter.

---

## Dedicated ALU

Separate arithmetic hardware module.

---

## Centralized Memory

8×8 register file for all system data.

---

## Button Edge Detection

Prevents repeated triggering.

---

## I2C LCD Integration

Real-time display of system state.

---

## Scalable Architecture

Easy extension of FSM states.

---

## Figure 5.1

![Architecture Flow](assets/Archi%20and%20Flow%20.png)

---

# 6. TIMING MODEL

T(n+1) = T(n) - 1  

State(t+1) = f(State(t), Inputs, Timer)

---

# 7. MODE CONFIGURATION

| Mode | Switch | Wash | Rinse | Spin |
|------|------|------|------|------|
| Quick | 00 | 5 | 3 | 4 |
| Normal | 01 | 10 | 5 | 6 |
| Heavy | 10 | 15 | 8 | 10 |

Drain = 4 sec fixed

---

# 8. INPUT AND OUTPUT SIGNALS

## Figure 8.1

![I/O Signals](assets/input%20output.png)

---

## Inputs

- clk  
- reset  
- start  
- confirm  
- cancel  
- door_closed  
- water_level_full  
- mode_select  

---

## Outputs

- motor_on  
- motor_dir  
- water_valve  
- drain_pump  
- LEDs  
- 7-seg  
- LCD  
- buzzer  

---

# 9. SAFETY MECHANISMS

- Door lock interlock  
- Overflow protection  
- Emergency cancel  
- Reset system  
- Timer guard  
- Mode lock  

---

# 10. HARDWARE IMPLEMENTATION

## FPGA

Basys 3 (Artix-7)

## Tool

Vivado

---

## Resource Usage

| Resource | Value |
|----------|------|
| LUTs | ~950 |
| Registers | ~580 |
| I/O | 21 |
| Power | ~200 mW |

---

# 11. TESTING

Tests:

- Reset  
- Full cycle  
- State transitions  
- Multi rinse  
- Cancel  
- Door safety  

✔ All passed

---

# 12. LIMITATIONS

- HDL complexity  
- FPGA constraints  
- Fixed 1s timing  

---

# 13. FUTURE WORK

- PWM motor control  
- Temperature sensor  
- IoT monitoring  
- Fault logging  

---

# 14. CONCLUSION

This project implements a full FPGA-based washing machine controller using:

- Moore FSM  
- ALU  
- Memory system  
- Modular hardware design  

It demonstrates real-time deterministic embedded control using FPGA technology.
