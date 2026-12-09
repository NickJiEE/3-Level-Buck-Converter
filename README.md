# 80 MHz Flying-Capacitor 3-Level Buck Converter — TSMC 65nm

> Transistor-level design and verification of a single-phase flying-capacitor three-level buck converter with analog PWM feedback regulation in TSMC 65nm. The converter achieves 84% nominal simulated efficiency at 80 MHz, with active flying-capacitor balancing, floating gate drivers, and non-overlapping switch control.

**UC San Diego · ECE 263 · Fall 2026**  
**Team:** Bucking Bad — Nick Ji, Zhiheng Zhang, Mustahsin Zarif

---

## Table of Contents

- [Overview](#overview)
- [Specifications](#specifications)
- [System Architecture](#system-architecture)
- [Power Stage and Component Optimization](#power-stage-and-component-optimization)
- [Block-Level Design](#block-level-design)
  - [Gate Drivers](#gate-drivers)
  - [Level Shifter](#level-shifter)
  - [Deadtime Generator](#deadtime-generator)
  - [PWM and Feedback Control](#pwm-and-feedback-control)
  - [Flying-Capacitor Balancing](#flying-capacitor-balancing)
  - [Auxiliary Supplies and Biasing](#auxiliary-supplies-and-biasing)
- [Verification and Simulation](#verification-and-simulation)
- [Results](#results)
- [Individual Contributions](#individual-contributions)
- [Design Challenges and Lessons Learned](#design-challenges-and-lessons-learned)
- [Project Documentation](#project-documentation)
- [Tools Used](#tools-used)
- [References](#references)

---

## Overview

This project explores high-frequency integrated power delivery for applications requiring compact voltage regulation, high efficiency, and fast transient response. Compared with a conventional two-level buck converter, the flying-capacitor topology introduces an intermediate switching-node voltage near V<sub>IN</sub>/2, reducing inductor voltage swing and enabling smaller passive components for a given ripple requirement.

The converter combines a four-switch power stage with dual-ramp analog voltage-mode PWM, active flying-capacitor balancing, source-referenced gate drivers, and auxiliary supply generation. All active functional blocks were integrated at the transistor level and evaluated through schematic-level simulation in Cadence Virtuoso.

The project was completed as a three-person team. My primary responsibilities were project coordination, gate-driver and level-shifter design, deadtime-control modification, and top-level and PVT verification.

## Specifications

| Parameter | Design target | Reported result |
| --- | --- | --- |
| Technology | TSMC 65nm | TSMC 65nm |
| Switching frequency | — | 80 MHz |
| Input voltage | 1.6–2.0 V | Tested at 1.6 V and 2.0 V, plus line steps |
| Output voltage | 0.6–1.2 V | Tested at 0.6 V, 0.8 V and 1.2 V |
| Nominal load current | 1 A | 1 A |
| Output ripple | < 50 mV | 6.09 mV (nominal) |
| Load-transient deviation | < 50 mV | 10.93 mV (1.0 → 1.5 A) |
| Line-transient deviation | < 50 mV | 16.224 mV (2.0 → 1.8 V) |
| Load regulation | 1 mV/A | 27.56 µV/A (final summary) |
| Line regulation | 1 mV/V | 459.9 µV/V (final summary) |
| Efficiency | > 80% | 84% nominal; slightly below target at SS and FF |
| Temperature | −40 to 80 °C | Functional at reported test corners |
| Figure of merit | < 0.5 W·mm² | 0.260 W·mm² (nominal) |

Nominal operating point: V<sub>IN</sub> = 2 V, V<sub>OUT</sub> = 0.8 V, I<sub>OUT</sub> = 1 A, TT, 27 °C. Results are simulations, not silicon measurements. The full load-current range remains unverified.

---

## System Architecture

![System-level architecture](images/system_architecture.png)

The voltage feedback loop compares the output against a reference through an error amplifier and compensation network. Dual PWM signals, phase-shifted by 180°, control the switching sequence through a deadtime generator and gate-driver network. A separate balancing loop senses the flying-capacitor voltage and adjusts PWM duty to maintain V<sub>CF</sub> near V<sub>IN</sub>/2. A midpoint regulator and LDO provide auxiliary voltage domains.

## Power Stage and Component Optimization

The power stage uses two low-threshold PMOS switches (Q1/Q2) and two low-threshold NMOS switches (Q3/Q4), with a deep-N-well device for the floating Q3. The flying capacitor is connected between the intermediate nodes of the four-switch stack.

| Parameter | Final reported value |
| --- | ---: |
| PMOS switch width | 53.2 mm |
| NMOS switch width | 36.2 mm |
| Total switch area | 0.0429 mm² |
| Inductance | 3.33 nH |
| Inductor DCR | 75.9 mΩ |
| Inductor area | 1.097 mm² |
| Flying capacitance | 100 nF |
| Effective flying-capacitor area | 0.5 mm² |
| Output capacitance | 30 nF |
| Effective output-capacitor area | 0.15 mm² |
| Reported total estimated area | 1.709 mm² |

![Power-stage schematic](images/power_stage.png)

*The schematic capture shows an earlier 200 nF flying-capacitor setting; the final design summary and balancing simulation report 100 nF.*

Device characterization and numerical optimization were used to select switch sizes and passive components based on efficiency and area. The final analytical estimate was 85% efficiency with a FOM of 0.241 W·mm². The figure below illustrates an earlier switch-sizing sweep, not the final optimum.

![Switch sizing optimization sweep](images/switch_optimization.png)

---

## Block-Level Design

### Gate Drivers

The gate-driver network translates low-voltage enable signals into the appropriate gate-voltage domains and drives the large capacitive loads of the power MOSFETs. The middle drivers operate with floating supply rails derived from the flying-capacitor terminals, allowing the gate voltage to track the moving source voltage of Q2 and Q3.

![Integrated gate-driver schematic](images/gate_driver.png)

The driver chains were sized using tapered inverter stages, with additional final-stage sizing for the middle switches. A 1:1 level shifter in the lower-driver path helps match propagation delay with the upper driver.

| Driver | Stages | Taper ratio | Final-stage scale | Final PMOS width | Final-stage fanout |
| --- | ---: | ---: | ---: | ---: | ---: |
| Q1 (upper) | 6 | 5× | 1× | 1,250 µm | 28.37 |
| Q2 (middle) | 7 | 4× | 1.5× | 1,474.56 µm | 24.05 |
| Q3 (middle) | 6 | 5× | 1.5× | 1,125 µm | 21.45 |
| Q4 (lower) | 6 | 5× | 1× | 1,250 µm | 19.31 |

Integrated driver timing reported for the S1 → S4 → S3 → S4 switching sequence:

| Driver | tPLH | tPHL | Rise time | Fall time |
| --- | ---: | ---: | ---: | ---: |
| Q1 | 285.6 ps | 362.7 ps | 119.1 ps | 102.8 ps |
| Q2 | 340.3 ps | 348.8 ps | 103.9 ps | 90.25 ps |
| Q3 | 360.3 ps | 324.9 ps | 105.8 ps | 76.88 ps |
| Q4 | 349.4 ps | 307.8 ps | 94.18 ps | 66.77 ps |

Reported combined average driver power: **13.44 mW**, corresponding to approximately **168 pJ per 80 MHz cycle**.

![Integrated gate-driver transient simulation](images/gate_driver_transient.png)

The final integrated simulation reported a maximum switch current of 2.27 A at Q2. Gate-driver functionality was checked under the reported top-level PVT conditions.

### Level Shifter

A non-inverting level shifter translates a nominal 0–1 V logic signal into a 1–2 V signal. The circuit uses a cross-coupled PMOS network, intermediate bias rails, and a CMOS output inverter. The topology was informed by Guo et al. [2].

![Level shifter schematic](images/level_shifter.png)

Standalone characterization: 80 MHz, nominal 10 fF output load.

| Parameter | Nominal (2 V, 27 °C) | Slow (1.6 V, −40 °C) | Fast (2 V, 80 °C) |
| --- | ---: | ---: | ---: |
| tPLH | 145.8 ps | 303.9 ps | 132.3 ps |
| tPHL | 146.2 ps | 301.1 ps | 140.3 ps |
| Average power | 3.923 µW | 2.714 µW | 4.107 µW |
| Device stress check | Pass | Pass | Pass |

![Level shifter transient simulation](images/level_shifter_transient.png)

### Deadtime Generator

The complementary enable generator uses cross-coupled NOR logic and inverter delay chains to produce non-overlapping control signals for Q1/Q4 and Q2/Q3. The original circuit was modified and tuned to account for unequal propagation delays in the integrated driver paths.

![Deadtime generator schematic](images/deadtime_generator.png)

Deadtime was measured at the actual power-switch gate-to-source voltage crossings (−0.5 V for PMOS and +0.5 V for NMOS), rather than at the absolute gate voltage or logic-enable signals.

| Transition | Measured deadtime |
| --- | ---: |
| Q1 OFF → Q4 ON | 62.68 ps |
| Q4 OFF → Q1 ON | 87.31 ps |
| Q2 OFF → Q3 ON | 76.11 ps |
| Q3 OFF → Q2 ON | 82.17 ps |
| Minimum | **62.68 ps** |

![Source-referenced gate-voltage and deadtime measurements](images/deadtime_transient.png)

Positive midpoint deadtime was obtained for all four transitions. Switch-current waveforms were also examined because midpoint crossings alone do not establish the absence of simultaneous conduction.

### PWM and Feedback Control

The analog voltage-mode controller uses a master relaxation oscillator, one-shot generators, dual ramps, and a two-stage comparator to produce the PWM signals. Output regulation uses a two-stage OTA error amplifier and a Type III compensator.

| Averaged-model loop metric | Reported value |
| --- | ---: |
| Gain | 57.3 dB |
| Unity-gain frequency | 1.762 MHz |
| Phase margin | 109.3° |
| Gain margin | 13.73 dB |

![Type III compensator](images/compensator.png)

![Averaged-model AC response](images/compensation_ac.png)

### Flying-Capacitor Balancing

An active balancing controller senses the flying-capacitor voltage and applies duty-cycle correction. A fully differential OTA with common-mode feedback is used in the balancing circuit.

![Flying-capacitor balancing controller](images/flying_cap_balancing.png)

At the reported nominal operating point with C<sub>FLY</sub> = 100 nF, the average flying-capacitor voltage was 988.78 mV, with 56.88 mV peak-to-peak ripple.

![Flying-capacitor tracking during input variation](images/flying_cap_tracking.png)

### Auxiliary Supplies and Biasing

The auxiliary circuits include a midpoint regulator to generate V<sub>IN</sub>/2, an LDO for the low-voltage control supply, and a bias generator with startup circuitry. The LDO uses a two-stage OTA and PMOS pass device; 2.5 V devices are used where required for voltage tolerance.

[Midpoint regulator](images/midpoint_regulator.png) · [LDO](images/ldo.png) · [Bias generator](images/bias_generator.png)

---

## Verification and Simulation

### Top-Level Integration

![Complete transistor-level converter schematic](images/top_level.png)

The final closed-loop schematic integrates the practical power switches, gate drivers, level shifters, PWM circuitry, balancing controller, auxiliary regulators, and bias circuitry.

### Simulation Coverage

| Analysis | Purpose |
| --- | --- |
| Block-level transient | Level translation, driver delay and power |
| Top-level transient | Closed-loop regulation, ripple, efficiency and FOM |
| Gate timing and current | Deadtime, floating-domain tracking and shoot-through |
| Averaged-model AC | Feedback-loop stability |
| Load transient | Response to 1.0 ↔ 1.5 A load changes |
| Line transient | Response to 2.0 ↔ 1.8 V input changes |
| PVT corner checks | Functional operation and efficiency at reported TT, SS and FF conditions |
| Voltage-range checks | Operation at selected input and output voltage endpoints |

![Nominal closed-loop simulation](images/closed_loop_tt.png)

### PVT Verification

| Condition | Efficiency | FOM (W·mm²) | Output voltage range |
| --- | ---: | ---: | --- |
| TT, 2.0 V, 27 °C | 84.00% | 0.260 | 796–802 mV |
| SS, 1.6 V, −40 °C | 79.65% | 0.349 | 792–805 mV |
| FF, 2.0 V, 80 °C | 79.66% | 0.349 | 796–802 mV |

The converter remained functional at the reported corners, but SS and FF efficiency fell slightly below the 80% target. The final report attributes this to timing mismatch. These combined PVT cases are not an exhaustive Cartesian sweep of all process, voltage and temperature combinations.

### Load and Line Transients

| Transition | Reported output deviation |
| --- | ---: |
| Load: 1.0 → 1.5 A | 10.93 mV |
| Line: 2.0 → 1.8 V | 16.224 mV |
| Line: 1.8 → 2.0 V | 8.81 mV |

![Load step from 1 A to 1.5 A](images/load_step_up.png)

![Line step from 2 V to 1.8 V](images/line_step_down.png)

The higher load current increases resistive conduction losses, consistent with the reported efficiency reduction during the load-step test. The line-step test shows a reversible efficiency change; reduced switching-voltage stress is one possible contributor. The exact line-step efficiency change is omitted pending reconciliation of the report annotation with the simulation values.

## Results

| Metric | Analytical optimization | Top-level simulation |
| --- | ---: | ---: |
| Nominal efficiency | 85% | **84%** |
| FOM | 0.241 W·mm² | **0.260 W·mm²** |

Additional voltage-range checks reported the following efficiencies:

| Input voltage | Output voltage | Efficiency |
| --- | --- | ---: |
| 2.0 V | 0.6 V | 81.08% |
| 2.0 V | 1.2 V | 85.85% |
| 1.6 V | 0.6 V | 82.80% |
| 1.6 V | 1.2 V | 84.56% |

The reported estimated component area is 1.709 mm². This is an analytical area estimate, not a measured layout footprint. The project demonstrates schematic-level functionality and nominal efficiency; layout, extraction, fabrication and silicon characterization are outside the documented scope. Full load-range verification and improvement of corner efficiency remain open.

---

## Individual Contributions

**Nick Ji — Project Coordination, Gate-Drive Circuitry and System Verification**

| Responsibility | Contribution |
| --- | --- |
| Project management | Researched relevant publications, coordinated task allocation, tracked progress and organized team milestones |
| Gate-driver design | Designed upper, middle and lower driver paths; optimized tapered inverter chains and timing alignment |
| Level-shifter design | Designed and characterized voltage-domain translation circuitry, including propagation delay, power and device stress |
| Deadtime control | Modified and tuned the complementary enable generator for non-overlapping power-switch operation |
| Top-level verification | Evaluated integrated converter functionality, switching waveforms, efficiency, ripple and transient behavior |
| PVT verification | Checked integrated operation and performance under reported process, voltage and temperature conditions |
| Schematic hierarchy | Designed reusable symbols across functional blocks for hierarchical integration |
| Technical documentation | Coordinated progress reports and final presentation development |

The complete converter is a collaborative team design; the remaining power-stage, feedback and auxiliary circuits are presented for system context, not claimed as individual work.

## Design Challenges and Lessons Learned

A major integration challenge was unintended Q2/Q3 conduction during transitions of the floating supply domain. Gate-to-source clamping and additional timing delays were explored, but introduced efficiency trade-offs. The team ultimately simplified the middle-driver architecture by removing two supply-selection multiplexers while retaining the input-selection function. This reduced the unwanted current spikes without relying on the experimental ideal clamp.

Key lessons include the importance of source-referenced gate voltages, timing co-design across control and power circuitry, early system integration, and evaluating local circuit changes against overall converter efficiency. The project also demonstrated the need to account for practical control-circuit losses and parasitics when translating analytical optimization into transistor-level designs.

## Project Documentation

- [Design evidence and figure index](docs/figure-index.md)
- Final course presentation: not included in this public-facing package; a reviewed copy may be added separately.

This repository is a design portfolio and simulation record, not a standalone reproducible Cadence project. Foundry PDK files, device models, native design databases and optimization scripts are not included. Review course, team and foundry publication permissions before distributing schematics or simulation captures.

## Tools Used

| Tool | Usage |
| --- | --- |
| Cadence Virtuoso | Transistor-level schematic design, symbol creation and hierarchical integration |
| Cadence ADE L / Spectre | Circuit simulation, waveform characterization, transient analysis and PVT verification |
| Python | Numerical component optimization (as identified in the final report) |

## References

1. W. Kim, D. Brooks, and G.-Y. Wei, IEEE Journal of Solid-State Circuits, vol. 47, no. 1, pp. 206–219, 2012. [DOI: 10.1109/JSSC.2011.2169309](https://doi.org/10.1109/JSSC.2011.2169309).
2. Guo et al., Electronics, vol. 12, no. 23, article 4841, 2023. [DOI: 10.3390/electronics12234841](https://doi.org/10.3390/electronics12234841).

---

*Single-Phase Flying-Capacitor 3-Level Buck Converter · TSMC 65nm · ECE 263, UC San Diego*
