# Project Title & Details
## 1. Project Overview
### 1.1 Project Name
> Radiation-Hardened-Dual-Interlocked-Storage-Cell-Flip-Flop

### 1.2 Description
> As CMOS Technologies scale down, they become more susceptible to radiation-induced errors known as soft errors. These soft errors include Single-Event Latchups, Single Node Upsets (SNUs) and Double Node Upsets (DNUs). This is because the amount of critical charge stored at a node in a circuit decreases due to the smaller node capacitance as well as lower supply voltages in advanced nano-scale CMOS technologies.
> This project will be a exploration into Layout and Radiation-Hardening-By-Design. A Dual-Interlocked-Storage-Cell (DICE) Flip Flop will be drafted, tested and layed out using open source tools.

### 1.3 Goals & Objectives
- Draft a schematic and symbol for a DICE, which will be compared against a standard D-Flip Flop and will be checked for it's I<sub>peak</sub>, giving us the critical charge (Q<sub>crit</sub>) at which the Flip Flops state changes. On this baseline, we will test the DICE to see it's recovers to its original state.

- Interleave sensitive nodes in layout, keeping Total Ionizing Dose (TID) and Single-Event Latchups (SELs) in mind. We will make use of Enclosed-Layout Transistors for TID mitigation.

- Obtain the Post-Layout parasitics and re-testing for the critical charge.

- Wrap the characterized cell behavior with a digital fault-injected testbench in SystemVerilog.

## 2. Requirements

### 2.2 Software & Tools
- Xschem: Schematics & Symbols
- Ngspice: SPICE scripting & simulations
- KLayout/Magic: Layout, DRC, LVS and PEX
- Verilator: Verification

## 3. Development Log

### 3.1 Research Links & Resources

|Number| Date       | Link | Notes |
|-------|------------|------|-------|
|1| 29/12/26 | https://hal-lirmm.ccsd.cnrs.fr/lirmm-03035619v1/document | Reference 1 for DICE design|
|2| 29/12/26 | https://ieeexplore.ieee.org/document/556880| Reference 2 for DICE design|
|3| 29/12/26 | https://www.tutorialspoint.com/vlsi_design/vlsi_design_sequential_mos_logic_circuits.htm | Reference 1 for Standard D-Latch Design|
|4| 29/12/26 |https://ieeexplore.ieee.org/document/4336490 | Reference for modelling of particle strike on a node  |
|5| 29/12/26 | https://ngspice.sourceforge.io/docs/ngspice-manual.pdf | Ngspice Scripting Reference|


### 3.2 Key Decisions & Changes
- Tried using the Sky130 standard cell latch (dlxbn_1) for comparsion, but switched to a custom 10T transmission-gate D-latch with matched transistor sizing (PMOS W=0.84u, NMOS W=0.42u) so that both latches have directly accessible internal nodes and matched drive strengths for a fair Q<sub>crit</sub> comparison.
- Added a 0 V sense voltage source (Vmeas) in series with the SEU current source to integrate deposited charge (Q = ∫ I(t) dt) cleanly in Ngspice.
- Split the power supplies (VDD and VDD_std) during PPA testing to measure dynamic and static power independently for each latch.

### 3.3 Issues & Solutions
- **Issue:** Net shorting errors (X1 - Q, X2 - Qnot) and floating bulk terminals in dlatch.sch caused incorrect node connections and skewed junction clamping.
  - **Solution:** Removed duplicate net labels on output ports and tied all PMOS bulks to VDD and NMOS bulks to GND.
- **Issue:** DICE output started at 0.9 V at t = 0, causing a negative t<sub>pLH</sub> measurement.
  - **Solution:** Added an initial condition (.ic) to initialize the DICE storage nodes to logic 0 before the first clock edge.

## 4. Development Process
### 4.1 Initial Steps
- A Dual-Interlocked Storage Cell is a radiation-hardened Latch designed to be self-recoverable from any Single-Node Upset, and partially recoverable from some Double-Node Upsets. For this design, taking from references 3.1.1 & 3.1.2, we draft up a schematic of a 12-Transistor DICE Cell in Xschem. All the PMOS have a W/L ratio of 0.84, with the NMOS having a W/L ratio of 0.42.

Schematic & Symbol:

<img width="896" height="707" alt="image" src="https://github.com/user-attachments/assets/75b722ed-1184-43b1-a5a2-24bfa87a3958" />

<img width="690" height="287" alt="image" src="https://github.com/user-attachments/assets/a5f800b5-7c48-4266-a0d6-fe42e0e38250" />

- After the drafting of the schematic and the symbol, we had to test for the working of the DICE first. By using a code block, and simulating a particle strike based upon Messenger's model in reference 3.1.4. The model can be written simply as:

I(t) = I<sub>o</sub> (e<sup>-at</sup> - e<sup>-bt</sup>)

We model the strike to occur at 8 ns, which start decaying after 500 ps.

Clock and D-input:

<img width="887" height="667" alt="image" src="https://github.com/user-attachments/assets/22f0572b-fabb-4bbd-b3ea-d6ebc8d6e0ff" />

DICE Output:

<img width="886" height="676" alt="image" src="https://github.com/user-attachments/assets/908a4a0a-2c63-4979-a4be-14c228557fa1" />

### 4.2 Iterative Development 

- Following the verification of the working of the DICE, we will now compare it with a standard D-Latch. The D-Latch is a type of latch  that copies its data input (D) to its output (Q) whenever the clock signal is high, and holds that value when the clock signal goes low. It will be designed with a 10-Transistor design taken from reference 3.1.3, with two transmission gates and four inverters.

**Schematic & Symbol:**

<img width="992" height="692" alt="image" src="https://github.com/user-attachments/assets/76f07680-e10b-4678-b9ad-c6e6acc474ad" />

<img width="806" height="281" alt="image" src="https://github.com/user-attachments/assets/67d9b7aa-cc89-47d9-b7d9-b033146699b2" />

**D-Latch Output:**

<img width="867" height="631" alt="image" src="https://github.com/user-attachments/assets/407f1bc3-30ae-478d-a3a7-22b550cd2448" />


- With both the DICE cell and the standard 10T D-Latch verified individually, we placed them in a shared testbench with matched output capacitances and ran an automated Ngspice sweep over I<sub>peak</sub> using Messenger's current model (τ<sub>1</sub> = 20 ps, τ<sub>2</sub> = 200 ps). We want to capute the Critical Charge, Propagation Delay, Static and Dynamic Power.

- To capture the worst-case critical charge (Q<sub>crit</sub>), we tested both strike polarities separately:
  1. 1 -> 0 Strike (NMOS drain): Pulling current from Q / Qnorm to ground.
  2. 0 -> 1 Strike (PMOS drain): Injecting current from VDD into Qnot / Qnorm_n.


**1 -> 0 Strike Comparison Waveform (v(q) vs v(qnorm)):**

<img width="851" height="617" alt="image" src="https://github.com/user-attachments/assets/2ff74ce9-2ef6-4597-89d8-769529ffdd3c" />

**0 -> 1 Strike Comparison Waveform (v(qnorm_n) vs v(qnot)):**

<img width="857" height="642" alt="image" src="https://github.com/user-attachments/assets/14e26c45-8226-4d00-a163-51a12efac6c3" />

**Q<sub>crit</sub> Sweep Table (Ngspice CSV Output):**

<img width="512" height="356" alt="image" src="https://github.com/user-attachments/assets/06fb2f3c-c939-4805-813f-610b6920c63f" />

<img width="557" height="372" alt="image" src="https://github.com/user-attachments/assets/63627ff6-9017-484a-81ab-afecbb9cb82b" />

- The standard D-Latch flipped permanently at around 66.0 fC (280 µA) for the 1 -> 0 strike and around 75 fC (320 µA) for the 0 -> 1 strike. Under the exact same strikes—and up to 236.4 fC (1 mA, over 3.6 times the standard latch's worst-case Q<sub>crit</sub>)—the DICE cell dipped temporarily and recovered cleanly to its original state in both polarities.

Power and Performance Characterization:

- Over a full 0 -> 1 -> 0 write cycle with 10 fF loads, we can extracted propagation delays (t<sub>pLH</sub>, t<sub>pHL</sub>), average dynamic power (0 to 20ns), and static power (5 ns to 7.5 ns).

**PPA Simulation Waveform & Output:**

<img width="882" height="665" alt="image" src="https://github.com/user-attachments/assets/044b7519-4b4e-4af7-80fd-410de3092eea" />

<img width="562" height="252" alt="image" src="https://github.com/user-attachments/assets/36a4ab7d-ba0e-47f4-86b6-a4aeb3e41c18" />

Double-Node Upset Testing:

**DNU Strike Waveform:**

<img width="892" height="675" alt="image" src="https://github.com/user-attachments/assets/b220ccd5-5ee4-4485-9be5-2b6937d532fd" />

**DNU Sweep Table:**

<img width="527" height="157" alt="image" src="https://github.com/user-attachments/assets/967d7ccc-e487-4481-b667-fbfd521df3f9" />

- While DICE is immune to single-node strikes, a single heavy ion can still flip the cell if charge sharing hits two same-state nodes simultaneously. By injecting simultaneous 1 -> 0 strikes onto Q and X3, the DICE cell flipped permanently at 58.9 fC/node(117.8 fC total at 250 µA/node). This confirms why physical separation of same-state nodes (Q from X3, Qnot from X4) and guard rings are strictly required in the upcoming layout phase.

**Final Characterization Table:**

### 4.4 Schematic Characterization Summary

| Metric | Standard D-Latch | 12T DICE Latch | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Worst-Case Single-Node Q<sub>crit</sub>** | **66.0 fC** (1 -> 0) / **~75.4 fC** (0 -> 1) | **> 236.4 fC** (Immune) | **> 3.6x** verified single-node SEU margin |
| **Double-Node Upset (DNU) Q<sub>crit</sub>** | N/A | **47.1 fC/node** (94.2 fC total) | N/A |
| **Propagation Delay (t<sub>pLH</sub>)** | **219.2 ps** | **70.9 ps** | **3.1x** faster (direct differential write) |
| **Propagation Delay (t<sub>pHL</sub>)** | **227.0 ps** | **46.9 ps** | **4.8x** faster (strong NMOS write) |
| **Dynamic Power (0 -> 1 -> 0)** | **7.22 µW** | **7.68 µW** | **+6.4%** dynamic power overhead |
| **Static Leakage Power (Hold)** | **1.89 nW** | **2.41 nW** | **+27.2%** static leakage overhead |
| **Transistor Count** | **10T** (8T + 2T for inverter) | **14T** (12T + 2T for inverter) | **+40%** device count (area overhead) |

-Note: In the schematic, we use inv_12.sym for the inverter, but practically we make a CMOS inverter.

### 4.3 Final Steps
- *Summarize the last steps taken before project completion.*


