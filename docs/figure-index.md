# Design Evidence and Figure Index

Figures are extracted from the team's ECE 263 final presentation. Slide numbers refer to the original 47-slide deck. Some simulation captures have had print footers removed. The images are documentation, not editable Cadence design files.

| Slide | Evidence | Files |
| --- | --- | --- |
| 5 | System architecture | [Block diagram](../images/system_architecture.png) |
| 6 | Earlier switch optimization | [Sweep](../images/switch_optimization.png) |
| 10 | Power stage (earlier capacitor setting) | [Schematic](../images/power_stage.png) |
| 11–12 | Gate drivers | [Schematic](../images/gate_driver.png), [transient](../images/gate_driver_transient.png), [edge timing](../images/gate_transition_times.png) |
| 13–14 | Level shifter | [Schematic](../images/level_shifter.png), [transient](../images/level_shifter_transient.png) |
| 15–16 | Deadtime generator | [Schematic](../images/deadtime_generator.png), [transient](../images/deadtime_transient.png) |
| 17–18 | PWM timing | [Oscillator](../images/oscillator.png), [one-shot](../images/one_shot.png), [ramp](../images/ramp_generator.png), [transient](../images/clock_ramp_transient.png) |
| 19, 21–23 | Feedback loop | [Comparator](../images/comparator.png), [error amplifier](../images/error_amplifier.png), [compensator](../images/compensator.png), [AC](../images/compensation_ac.png), [transient](../images/compensation_transient.png) |
| 24–26 | Flying-capacitor balancing | [Controller](../images/flying_cap_balancing.png), [OTA](../images/balancing_ota.png), [ripple](../images/flying_cap_ripple.png) |
| 27–31 | Auxiliary supplies | [LDO](../images/ldo.png), [LDO bias](../images/ldo_bias.png), [bias generator](../images/bias_generator.png), [midpoint regulator](../images/midpoint_regulator.png) |
| 33–34 | Top level | [Schematic](../images/top_level.png), [TT transient](../images/closed_loop_tt.png) |
| 35–36 | Load transients | [Step up](../images/load_step_up.png), [step down](../images/load_step_down.png) |
| 37–38 | Line transients | [Step down](../images/line_step_down.png), [step up](../images/line_step_up.png) |
| 41 | Flying-capacitor tracking | [Transient](../images/flying_cap_tracking.png) |

## Source reconciliation notes (before publication)

- Slides 8 and 42 and the balancing result on slide 26 specify 100 nF; the schematic on slide 10 shows 200 nF. The README uses the final summary value and labels the older image accordingly.
- Slide 3 specifies a 0.2–2.0 A load range, whereas slide 42 lists 0.2–1.2 A and acknowledges incomplete load-range verification. Neither range is claimed as verified.
- Slide 36 labels a reverse load-step deviation as 7.054 V. This is omitted from the numerical results until its unit is confirmed.
- Slide 37 annotates a ~3.34% efficiency increase, which conflicts with the previously discussed ~0.53% line-step increase. The README does not claim either value.
- Slide 42 lists 8.81 mV line deviation; slide 37 reports 16.224 mV for the opposite direction. Both are distinguished by direction in the README.
- Slide 35 labels load regulation in µV/V; slide 42 uses µV/A. The final summary's unit is used, pending confirmation.
- Slide 42 reports 1.709 mm² total area; the listed component areas sum to 1.7899 mm². The README labels the total as reported, not independently verified. Reconcile the area model and FOM before publication.
- The final summary identifies Python optimization, whereas the reflection slides refer to MATLAB. Python is listed based on the final summary; confirm whether MATLAB should also be credited.
- No raw simulation data, native design files, or optimization source code was provided for independent verification. Confirm sharing permission for all team-created schematics and screenshots.
