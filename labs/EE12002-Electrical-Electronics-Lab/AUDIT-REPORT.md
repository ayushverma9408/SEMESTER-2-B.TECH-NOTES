# EE12002 Lab Guides — Audit Report

**Audit scope:** syllabus coverage, mathematical relationships, conceptual diagrams, Markdown rendering, observation tables, procedure quality and safety notes.

**Status:** Core coverage and principal equations checked. Several presentation fixes were committed. This report records the remaining limits so the guides are not mistaken for an instructor-issued lab manual.

## 1. Syllabus coverage

The folder contains all nine experiments in the same order as the NIT Silchar EE12002 syllabus:

1. Thevenin’s and Norton’s theorems in DC circuits.
2. Superposition theorem in DC circuits.
3. Single-phase AC power by the three-ammeter method.
4. Three-phase power with star- and delta-connected variable loads.
5. Familiarization with components and instruments.
6. Positive and negative clipper and clamper circuits.
7. PN-junction and Zener-diode V–I characteristics.
8. Boolean functions using logic gates.
9. Operational-amplifier circuits.

The course code, title and 0-0-2-1 L-T-P-C entry in the folder README match the official syllabus.

## 2. Mathematical and conceptual checks

| Experiment | Audit result |
|---|---|
| 1 — Thevenin/Norton | Load-current, source-conversion and resistance relationships are correct for the stated linear-network assumptions. The guide correctly says to keep dependent sources active when finding equivalent resistance. |
| 2 — Superposition | Algebraic addition and independent-source deactivation rules are correct. The guide correctly excludes direct superposition of power. |
| 3 — Three-ammeter method | The cosine-rule relation and \(P=\frac{R}{2}(I^2-I_R^2-I_L^2)\) are correct when the standard resistor is non-inductive and the readings are RMS values at the same frequency. |
| 4 — Three-phase loads | Balanced star/delta line-phase relations and \(P=\sqrt3 V_L I_L\cos\phi\) are correct. The guide warns not to apply the balanced-load formula blindly to unbalanced loads. |
| 5 — Instruments | Oscilloscope divisions, period/frequency, and sine-wave RMS conversions are correct under the stated zero-offset sine-wave condition. |
| 6 — Clippers/clampers | The conceptual distinction is correct: clipping limits a waveform; clamping shifts its DC level. \(RC\gg T\) is the usual practical condition for a relatively stable clamp. |
| 7 — PN/Zener | The simple series-resistor Zener-current and power relations are correct when the Zener is in regulation and there is no additional load. |
| 8 — Logic gates | The Boolean identities and XOR truth table are correct. |
| 9 — Op-amps | Ideal closed-loop inverting, non-inverting and follower gain relations are correct for negative feedback and linear operation. |

## 3. Corrections made during this audit

- Fixed incorrectly escaped Markdown code fences in all nine guides. The visual sketches now use actual fenced code blocks and can render as monospaced diagrams on GitHub.
- Replaced the ambiguous two-source superposition sketch with a clearer common-reference conceptual network.
- Replaced the unclear three-phase waveform sketch with a normalized phase-value table derived from three sinusoids separated by 120 degrees.
- Corrected the non-inverting op-amp feedback sketch so \(R_f\) returns from output to the inverting-input junction and \(R_1\) connects that junction to ground.
- Improved the positive-clamper waveform illustration.
- Expanded the components/instruments observation table to include inductor, diode/LED and BJT identification.

## 4. Remaining limitations / recommended next pass

These are not claims that the theory is wrong; they identify where a student still needs the actual trainer sheet or a more detailed diagram.

1. **Experiment 4:** The derivation is for balanced loads. The exact measurement method for unbalanced variable loads must come from the lab trainer/instructor. Do not infer it from the balanced formula.
2. **Experiment 5:** The guide is a familiarization checklist, not a complete instrument calibration manual. Actual instrument models, ranges, probe compensation and component identification must be recorded from the equipment in the lab.
3. **Experiment 6:** The waveforms are conceptual. The guide does not yet provide full diode-level schematics for every positive/negative clipper and clamper variant. The exact topology depends on the assigned circuit and bias arrangement.
4. **Experiment 7:** The diagrams are measurement concepts, not a complete pin-by-pin setup. Actual polarity, current limits, resistor values and permitted reverse-bias range must be taken from the instructor-approved circuit and component datasheet.
5. **Experiment 8:** The XOR example is illustrative. The exact Boolean expression, IC family, pinout and logic voltage are experiment-sheet dependent.
6. **Experiment 9:** The op-amp diagrams omit IC pin numbers and supply pins intentionally. The exact IC datasheet and trainer diagram are required before a circuit is assembled.

## 5. General lab-record and safety requirements

- Fill observation tables only with readings actually taken in the laboratory.
- Add units, instrument ranges, resistor/component values and uncertainty where required.
- Draw the exact instructor-provided circuit in the final lab record; do not treat conceptual sketches as wiring instructions.
- Keep all AC and three-phase work under direct laboratory supervision. Isolate equipment before any wiring change.
- Use current-limited supplies and rated instruments. Never measure resistance on an energized circuit or place an ammeter directly across a source.
- Check the exact semiconductor/IC datasheet and remain within device ratings.

## 6. Verification checks

All nine experiment files were fetched again after the corrections. Each contains the expected core lab-record sections (aim, theory, procedure, observations, precautions, viva and result); Markdown code fences are balanced and no escaped-backtick fence markers remain.

**Overall assessment:** suitable as a structured preparation and lab-record drafting resource, with the limitations above. It is not a substitute for the current instructor-issued experiment sheet, wiring diagram or safety procedure.


## 7. Additional independent review (25 December 2026)

A second pass checked assumptions and places where a correct equation could still be misapplied:

- **Experiment 1:** Thevenin/Norton load-current equations are dimensionally and algebraically consistent. Added a note that percentage error is undefined when the predicted current is zero; use absolute difference in that case.
- **Experiment 2:** The source-deactivation rules are correct for ideal independent sources. The generic sketch is illustrative only; dependent sources must remain active.
- **Experiment 3:** The three-ammeter power formula is correct for a non-inductive standard resistor in parallel with the unknown load, with all currents measured as RMS values at the same frequency. It is not a general formula for arbitrary branch arrangements.
- **Experiment 4:** The line/phase relationships and balanced-load power equation are correct. The guide deliberately does not prescribe a specific wattmeter wiring method or claim to solve unbalanced-load power; those must be taken from the trainer sheet.
- **Experiment 5:** The oscilloscope frequency and sine-wave RMS relations are correct with the stated waveform assumptions. Apply the probe attenuation factor; do not use the sine-wave RMS shortcut for arbitrary waveforms.
- **Experiment 6:** Added a naming warning: positive/negative clipper labels are not used consistently across all teaching materials. Always describe which half-cycle is clipped and follow the assigned circuit diagram.
- **Experiment 7:** The Zener current equation assumes the Zener is in regulation and no parallel load is present. The power check remains essential; no uncontrolled breakdown testing is recommended.
- **Experiment 8:** XOR expression and truth table were checked row by row. The example is not a substitute for the Boolean function assigned in the lab.
- **Experiment 9:** The gain equations are correct for ideal closed-loop linear operation. Device supply pins, common-mode range, output swing and bandwidth remain datasheet-dependent.

### Evidence and source limitations

The new [Visual References and Tutorials](Visual-References-and-Tutorials.md) page links external diagrams, equipment photographs, lab manuals and demonstrations. These are **reference examples from other institutions or publishers**, not photographs of NIT Silchar's EE12002 laboratory and not proof that the same trainer, wiring or component values are used locally. Remote images remain hosted by their original publishers; source attribution and links are provided. Do not copy a reference circuit into a live setup without instructor approval.

**Revised overall assessment:** the nine guides are suitable for concept revision and lab-record preparation. The highest-priority remaining dependency is the current instructor-issued circuit sheet, particularly for three-phase measurement, clipper/clamper topology, IC pinouts and actual trainer connections.


## 8. Mathematics consistency correction — 25 December 2026

A follow-up review found presentation/coverage inconsistencies that the earlier equation check did not catch. The following three guides were revised:

### Experiment 2 — Superposition
- Replaced the two-source-only calculation with the general \(n\)-source sum \(x_{predicted}=\sum_{k=1}^{n}x_k\).
- Made the three-source example consistent with the observation table.
- Split voltage and current observation tables so unlike physical quantities are never added together.
- Added signed difference and a warning against percentage error when the predicted response is zero or near zero.
- Reiterated that all source contributions must refer to the same branch, response quantity, reference direction and unit.

### Experiment 3 — Three-ammeter method
- Expanded the algebra from \(P_L=VI_L\cos\phi\) through \(V=I_RR\) and the cosine rule to the final power equation, making the cancellation explicit.
- Clarified that all three currents are RMS magnitudes and must use consistent units; convert mA to A before calculating watts.
- Made the power-factor equation consistent with the derived result.
- Corrected the phasor illustration to show the resultant total current and distinguish leading from lagging. The method determines \(\cos\phi\), not the sign of the phase angle.

### Experiment 4 — Three-phase power
- Separated balanced-load line/phase equations from unbalanced-load phase-by-phase power.
- Added the correct three-phase real-power sum for unbalanced star and delta phase branches.
- Added the two-wattmeter total-power relation \(P=W_1+W_2\), explicitly conditional on that method being the one used.
- Added a balanced resistive-load comparison for equal per-phase resistance:
  \[
  P_Y=\frac{V_L^2}{R_{ph}},\qquad
  P_\Delta=\frac{3V_L^2}{R_{ph}}.
  \]
- Clarified that line and phase quantities must not be interchanged.

### Remaining audit note
The core formulas in Experiments 1, 5, 7, 8 and 9 remain mathematically consistent under their stated assumptions. Experiment 6 is primarily a topology/terminology issue rather than an algebraic one. Every result still depends on using the actual instructor-approved circuit and measured readings.


### Numerical cross-checks added

- Experiment 2: \(+20\,mA-5\,mA+3\,mA=+18\,mA\); a measured \(+17.8\,mA\) differs by \(0.2\,mA\), or approximately \(1.11\%\).
- Experiment 3: with \(R=100\,\Omega\), \(I_R=0.10\,A\), \(I_L=0.15\,A\), and \(\cos\phi=0.5\), both \(VI_L\cos\phi\) and the three-ammeter expression give \(0.75\,W\).
- Experiment 4: for equal balanced \(12\,\Omega\) phase resistances at \(12\,V\) line voltage, the star and delta totals are respectively \(12\,W\) and \(36\,W\); the line-current formula reproduces the phase-quantity calculation.

All example values are clearly labelled as arithmetic checks, not prescribed apparatus settings or actual experimental observations.
