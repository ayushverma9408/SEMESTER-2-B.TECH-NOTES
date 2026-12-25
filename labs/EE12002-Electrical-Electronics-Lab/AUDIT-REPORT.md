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
| 3 — Three-ammeter method | The cosine-rule relation and \(P=\\frac{R}{2}(I^2-I_R^2-I_L^2)\) are correct when the standard resistor is non-inductive and the readings are RMS values at the same frequency. |
| 4 — Three-phase loads | Balanced star/delta line-phase relations and \(P=\\sqrt3 V_L I_L\\cos\\phi\) are correct. The guide warns not to apply the balanced-load formula blindly to unbalanced loads. |
| 5 — Instruments | Oscilloscope divisions, period/frequency, and sine-wave RMS conversions are correct under the stated zero-offset sine-wave condition. |
| 6 — Clippers/clampers | The conceptual distinction is correct: clipping limits a waveform; clamping shifts its DC level. \(RC\\gg T\) is the usual practical condition for a relatively stable clamp. |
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
