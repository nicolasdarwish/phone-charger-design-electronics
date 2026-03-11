## Electronics 1 Final Project – Design and Construction of a Phone Charger Using Diodes

### Overview

This repository contains my final project for the **Electronics 1** course (ELEN231), completed in Fall 2024–25.

- **Project title**: Design and Construction of a Phone Charger Using Diodes  
- **Course**: ELEN231 – Electronics 1  
- **Author**: Nicolas Darwish , Computer Engineering  


The project focuses on the design and implementation of a robust DC power supply that can serve as the core of a phone charger. The circuit converts a high‑voltage 230 V\(_\text{RMS}\) AC input into a regulated DC output using a step‑down transformer, a diode bridge rectifier, a smoothing capacitor network, and an LM338K adjustable voltage regulator.

The original design targeted a **15 V, 3 A** DC output. During hardware implementation, limitations due to power dissipation in the load resistor required a redesign to a safer and more practical **5 V, 0.5 A** configuration, which was successfully demonstrated.

Full details are documented in `nicolasdarwish_electronics_project.pdf`.

### Features and Objectives

- **Main objective**:  
  Design and build a regulated DC power supply capable of converting 230 V\(_\text{AC}\), 50 Hz mains into a stable DC output suitable for charging a load (phone‑charger‑style application).

- **Initial target specifications**:
  - Output voltage: **15 V DC**
  - Output current: **3 A**
  - Input voltage: **230 V AC, 50 Hz**

- **Practical implementation specifications** (final demo):
  - Output voltage: **5 V DC**
  - Output current: **0.5 A**
  - Visible LED indicator showing the circuit is charging / delivering power

- **What this project demonstrates**:
  - Step‑down transformer design and selection
  - Diode bridge rectification using 1N4007G diodes
  - Ripple reduction using a large smoothing capacitor bank
  - Adjustable voltage regulation using LM338K
  - Power dissipation analysis and safe component selection
  - Iteration from an ideal high‑power design to a practical lab‑ready implementation

### Project Structure

The repository is organized so that schematics, simulations, documentation, and any code are easy to find and reuse.

- `docs/` – Reports, documentation, and datasheets  
  - `docs/report/` – Main report (`nicolasdarwish_electronics_project.pdf`)  
  - `docs/datasheets/` – Component datasheets (LM338K, transformer, 1N4007G, etc.)
- `schematics/` – Circuit schematics and PCB design files (transformer, rectifier, regulator, and load)
- `simulations/` – Simulation projects and plots (e.g. Multisim / LTspice circuits and oscilloscope captures)
- `hardware/` – Photos of the physical build, wiring diagrams, and Bill of Materials (BOM)
- `code/` – Any supporting scripts or firmware (if used)  
  - `code/src/` – Source files  
  - `code/tests/` – Optional test or helper scripts
- `results/` – Measurement data, oscilloscope screenshots, and final voltage/current readings
- `LICENSE` – Project license (MIT)

Adjust the folders above to match your exact files.

### Design Summary

#### Theoretical Design

The design consists of the following main stages:

1. **Step‑Down Transformer**  
   - Steps down the mains input from 230 V\(_\text{RMS}\) to approximately **24 V\(_\text{RMS}\)** on the secondary.  
   - Turns ratio is about **28.75:3**, giving a peak secondary voltage of around **34 V**:
     \[
     V_\text{peak} = V_\text{RMS} \times \sqrt{2}
     \]

2. **Bridge Rectifier (1N4007G Diodes)**  
   - Four 1N4007G diodes are used in a full‑bridge configuration to convert AC to pulsating DC.  
   - The peak DC voltage after rectification is:
     \[
     V_\text{peak,DC} = V_\text{RMS} \times \sqrt{2} - 2V_d
     \]
     where \(V_d \approx 0.7\ \text{V}\) is the forward voltage drop of each diode.

3. **Smoothing Capacitor Bank**  
   - Initial design used a single **1000 µF** capacitor, which produced significant ripple.  
   - To reduce ripple, **five 2200 µF capacitors** were connected in parallel, yielding a total of **11 000 µF**.  
   - Oscilloscope measurements confirmed that this configuration provided sufficiently smooth DC output.

4. **Voltage Regulation with LM338K**  
   - The LM338K adjustable regulator was chosen for its high‑current capability (up to 5 A) and robustness.  
   - It uses a resistor divider (R3, R4) to set the output voltage.  
   - In the original design, a variable resistor was used for R4 to tune the regulator until **18 V** was obtained at its output (before the resistive divider). The final chosen value for R4 was **1600 Ω**.  
   - An output capacitor (**C1 = 100 µF**) was added to improve transient response and stability.

5. **Resistive Divider and Load**  
   - To obtain **15 V** at the load and **3 A** through R6, the output of the regulator was fed into a divider made of R5 and R6.  
   - A **1 Ω** resistor (R5) was placed in series with a **5 Ω** load resistor (R6) to help distribute power and allow current sensing.  
   - A series LED with a resistor (≈ 643.5 Ω) was used as an indicator, limiting LED current to about **20 mA**.

#### Simulation

- **Tools used**: Circuit simulation software (as used in the lab; see report for exact tool).  
- **Simulated aspects**:
  - Rectifier input and output waveforms (AC vs pulsating DC)
  - Effect of the smoothing capacitor on ripple voltage
  - Regulator behavior and output voltage stability
  - Load voltage and current at the designed operating point

Screenshots and detailed plots from the simulations are included in the report and can be placed in `simulations/` and `results/`.

#### Hardware Implementation and Redesign

During physical implementation, a major issue appeared at the load resistor R6:

- At **15 V** and **3 A**, R6 = 5 Ω dissipates:
  \[
  P = V \times I = 15 \times 3 = 45\ \text{W}
  \]
- Typical lab resistors are rated for about **0.5 W–1 W**, far below the required 45 W.  
- As a result, R6 would overheat and fail unless a special high‑power resistor was used, which was not readily available.

To make the design practical with available components, the circuit was redesigned to operate at **lower power**:

- Regulator output reduced to **8 V** by adjusting R4 to approximately **645 Ω**.  
- Divider resistors recalculated to obtain **5 V** at the load with **0.5 A** current:
  - Chosen values: **R5 = 6 Ω**, **R6 = 10 Ω**.  
- For R6, three **30 Ω** resistors were placed in parallel, giving:
  \[
  R_\text{eq} \approx 10\ \Omega
  \]
  and distributing power dissipation across multiple resistors (each dissipating less than 1 W).  
- The LED series resistor was adjusted to about **140 Ω** for the new operating conditions.

With this redesign, the circuit could safely demonstrate correct operation:

- Measured DC voltage and current at the output were close to the expected **5 V** and **0.5 A**.  
- The LED indicator clearly showed when the circuit was delivering power.

### How to Use / Run

This section explains how someone can open, study, or reproduce the project.

#### 1. View the documentation

- Open `nicolasdarwish_electronics_project.pdf` (recommended location: `docs/report/`) to see the full report, equations, and oscilloscope screenshots.

#### 2. Open the schematics

- Install the circuit design / simulation tool used in the project (e.g. Multisim or LTspice).  
- Open the schematic files in `schematics/` or `simulations/`.

#### 3. Run simulations

- Open the simulation project from `simulations/`.  
- Run:
  - Time‑domain analysis to observe rectified and smoothed waveforms.  
  - Measurements at the regulator output and across the load.  
- Compare the simulation plots with the figures provided in the report.

#### 4. Replicate the hardware

- Follow the schematic to build the circuit on a breadboard or PCB.  
- Use the **lower‑power** configuration (5 V, 0.5 A) unless you have appropriately rated high‑power resistors and heatsinks.  
- Verify:
  - Secondary transformer voltage (≈ 24 V\(_\text{RMS}\))  
  - Rectifier output waveform  
  - Smoothed DC voltage after the capacitor bank  
  - Regulated output voltage and current at the load  
  - LED indicator behavior

### Results

- **Original design goal**: 15 V, 3 A regulated DC output from 230 V AC input.  
- **Simulation**: The 15 V / 3 A supply performed as expected under simulated conditions, with adequate smoothing and stable regulation using LM338K.  
- **Practical implementation**:  
  - Power dissipation in the 5 Ω load resistor (≈ 45 W) exceeded available component ratings.  
  - This highlighted the importance of checking power ratings and thermal limits in high‑current designs.  
- **Redesigned implementation**:  
  - Circuit modified to 5 V, 0.5 A using a lower regulator output and re‑designed resistive divider.  
  - Power was distributed across parallel resistors, keeping each within its safe limit.  
  - Measured voltages and currents matched the expected theoretical values closely, confirming correct operation.

### Tools and Components

- **Main components**:
  - Step‑down transformer (230 V AC to ~24 V AC)  
  - Bridge rectifier using **1N4007G** diodes  
  - Capacitor bank totaling **11 000 µF** for smoothing  
  - **LM338K** adjustable voltage regulator  
  - Power resistors (for R5, R6, including parallel combinations)  
  - LED with series resistor as output indicator

- **Measurement instruments**:
  - Oscilloscope (for observing waveforms and ripple)  
  - Multimeter (for DC voltage and current measurements)  
  - Power supply and mains isolation as required by lab safety rules

- **Software tools**:
  - Circuit simulation software (see report for exact tool and version)

### License

This project is licensed under the **MIT License**. See the `LICENSE` file for the full text.

