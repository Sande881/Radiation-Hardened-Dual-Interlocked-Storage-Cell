# Project Title & Details
## 1. Project Overview
### 1.1 Project Name
> Radiation-Hardened-Dual-Interlocked-Storage-Cell-Flip-Flop

### 1.2 Description
> This project will be a exploration into Layout and Radiation-Hardening-By-Design. A Dual-Interlocked-Storage-Cell (DICE) Flip Flop will be drafted, tested and layed out using open source tools. 

### 1.3 Goals & Objectives
- Draft a schematic and symbol for a DICE, which will be compared against a standard D-Flip Flop and will be checked for it's I<sub>peak</sub>, giving us the critical charge (Q<sub>crit</sub>) at which the Flip Flops state changes. On this baseline, we will test the DICE to see it's recovers to its original state.

- Interleave sensitive nodes in layout, keeping Total Ionizing Dose (TID) and Single-Event Latchups (SELs) in mind. We will make use of Enclosed-Layout Transistors for TID mitigation.

- Obtain the Post-Layout parasitics and re-testing for the critical charge.

- Wrap the characterized cell behavior with a digital fault-injected testbench in SystemVerilog.

---

## 2. Requirements

### 2.2 Software & Tools
- Xschem: Schematics & Symbols
- Ngspice: SPICE scripting & simulations
- KLayout/Magic: Layout, DRC, LVS and PEX
- Verilator: Verification

### 2.3 Constraints & Challenges
- 

---

## 3. Development Log

### 3.1 Research Links & Resources
| Date       | Link | Notes |
|------------|------|-------|
| 29/12/26 | https://hal-lirmm.ccsd.cnrs.fr/lirmm-03035619v1/document | Reference 1 for DICE design|
| 29/12/26 | https://ieeexplore.ieee.org/document/556880| Reference 2 for DICE design|
| 29/12/26 | https://www.tutorialspoint.com/vlsi_design/vlsi_design_sequential_mos_logic_circuits.htm | Reference 1 for Standard D-Latch Design|
| 29/12/26 | https://ngspice.sourceforge.io/docs/ngspice-manual.pdf | Ngspice Scripting Reference|


### 3.2 Key Decisions & Changes
- 

### 3.3 Issues & Solutions
- **Issue:** 
  - **Solution:** 

---

## 4. Development Process
### 4.1 Initial Steps
- First, we began with the draft of the schematic of the DICE Cell in Xschem. A Dual-Interlocked Storage Cell consists of

<img width="1111" height="772" alt="image" src="https://github.com/user-attachments/assets/45f46765-be33-47a8-8560-091bd8ba363d" />

<img width="1122" height="311" alt="image" src="https://github.com/user-attachments/assets/fd5a1e1f-8a5d-43d7-9276-f6d48987486f" />

### 4.2 Iterative Development
- After the drafting of the schematic and the symbol, we had to test for the working of the DICE first. Using a SPICE script in the zap code block:

<img width="876" height="647" alt="image" src="https://github.com/user-attachments/assets/17c2e419-9150-4a97-9320-e921857f6e96" />




### 4.3 Final Steps
- *Summarize the last steps taken before project completion.*

---

