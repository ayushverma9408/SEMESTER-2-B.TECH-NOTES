# Experiment 4 — Three-Phase Power with Star- and Delta-Connected Loads

## Aim
To measure and compare three-phase power for star-connected and delta-connected variable loads.

## Apparatus
Three-phase laboratory trainer/source, variable resistive load bank, approved power-measuring instrument(s), voltmeter, ammeter(s), leads and protective equipment specified by the instructor.

## Safety first
Three-phase supplies can be lethal. This is a supervised laboratory experiment only. Do not construct or alter a three-phase connection unless the source is isolated and the instructor has checked the wiring. Use the trainer’s protective devices and never assume a conductor is safe because a switch appears OFF.

## Theory
A balanced three-phase system has three equal-frequency phase voltages separated by \(120^\circ\).

### Balanced loads — line and phase quantities

For a balanced star (Y) connection:
\[
V_L=\sqrt3 V_{ph},\qquad I_L=I_{ph}.
\]
For a balanced delta (Δ) connection:
\[
V_L=V_{ph},\qquad I_L=\sqrt3 I_{ph}.
\]
Here \(V_L,I_L\) are line-to-line voltage and line current; \(V_{ph},I_{ph}\) are the voltage across and current through one phase impedance. Do not mix a line quantity from one relation with a phase quantity from another.

For either balanced connection, total real power is
\[
P_{3\phi}=3V_{ph}I_{ph}\cos\phi
=\sqrt3 V_LI_L\cos\phi.
\]
For a balanced purely resistive load, \(\cos\phi=1\) ideally (approximately 1 in a real experiment).

### Unbalanced loads — do not use the balanced shortcut

If the three phase impedances or phase currents are unequal, the single balanced formula \(\sqrt3V_LI_L\cos\phi\) is generally not valid. Calculate the real power phase by phase:
\[
P_{3\phi}=P_a+P_b+P_c
=V_{a n_L}I_a\cos\phi_a
+V_{b n_L}I_b\cos\phi_b
+V_{c n_L}I_c\cos\phi_c
\]
for a star load, where \(n_L\) denotes the load star point. Use the actual voltage across each phase impedance; if the load neutral is floating, do not assume these are equal to the source phase-to-neutral voltages. For a delta load, use the corresponding branch voltage and branch current for each branch:
\[
P_{3\phi}=V_{ab}I_{ab}\cos\phi_{ab}
+V_{bc}I_{bc}\cos\phi_{bc}
+V_{ca}I_{ca}\cos\phi_{ca}.
\]
Use the measurement method specified by the instructor for the actual trainer. In a three-wire system, a two-wattmeter method may be used; its total real power is the algebraic sum \(P=W_1+W_2\), retaining the sign of each wattmeter reading (one reading can be negative). Do not assume that method is what this particular lab uses without checking the lab sheet.

## Circuit concept
The load bank is configured in star or delta using the designated trainer terminals. The measurement instrument is connected according to the lab’s approved three-phase power-measurement diagram. The source must be isolated while changing the load configuration.

## Procedure
1. Note the rated line voltage, load-bank limits and instrument ratings.
2. With the supply isolated, configure the load bank in star as directed.
3. Obtain instructor verification of the connection and meter placement.
4. Energize and record line voltage, line current and power reading(s) for the selected load setting.
5. Isolate the source before changing the load setting or wiring.
6. Configure the load bank in delta only as shown in the trainer manual and obtain a second wiring check.
7. Repeat the measurements under the specified conditions.
8. Compare measured power with the applicable theoretical expression.

## Observation table

| Connection | Load setting / balance | \(V_L\) (V) | \(I_L\) (A) | Power factor (if known) | Measured power (W) |
|---|---|---:|---:|---:|---:|
| Star | | | | | |
| Star | | | | | |
| Delta | | | | | |
| Delta | | | | | |

If phase quantities are available, add a separate table with \(V_{ph}\), \(I_{ph}\), and phase power for phases a, b and c. Do not enter line voltage in a phase-voltage column.

## Calculations

**Step 1 — Identify the load condition.** State whether the three phase loads are balanced. Do not apply the balanced formula to unequal phase loads.

**Step 2 — For a balanced load**, use either one consistent set of quantities:
\[
P_{3\phi}=\sqrt3V_LI_L\cos\phi
\]
or
\[
P_{3\phi}=3V_{ph}I_{ph}\cos\phi.
\]

**Step 3 — For an unbalanced load**, add the three phase/branch real powers using the corresponding phase or branch voltage and current, or use the approved wattmeter method:
\[
P_{3\phi}=P_a+P_b+P_c
\quad\text{or, for a two-wattmeter method,}\quad
P_{3\phi}=W_1+W_2.
\]

**Balanced resistive-load check:** if each phase has resistance \(R_{ph}\), then
- Star: \(V_{ph}=V_L/\sqrt3\), so \(P_Y=3V_{ph}^2/R_{ph}=V_L^2/R_{ph}\).
- Delta: \(V_{ph}=V_L\), so \(P_\Delta=3V_L^2/R_{ph}\).

This last comparison assumes the same resistance per phase and the same line voltage.

**Numerical consistency check (illustrative only):** take \(V_L=12\,V\) and equal phase resistances \(R_{ph}=12\,\Omega\).
- Star: \(V_{ph}=12/\sqrt3\,V\), so \(P_Y=3(12/\sqrt3)^2/12=12\,W\).
- Delta: \(V_{ph}=12\,V\), so \(P_\Delta=3(12)^2/12=36\,W\).

The line-quantity formula gives the same values: star \(I_L=V_L/(\sqrt3R_{ph})=0.577\,A\), hence \(P_Y=\sqrt3(12)(0.577)\approx12\,W\); delta \(I_L=\sqrt3V_L/R_{ph}=1.732\,A\), hence \(P_\Delta=\sqrt3(12)(1.732)\approx36\,W\). This verifies the line/phase conversion for equal balanced resistive phase loads. These numbers are not lab settings.

## Expected verification
For a balanced load, the measured power should agree with the balanced line/phase relations within experimental uncertainty. For an unbalanced load, compare against the phase-by-phase or approved wattmeter calculation—not the balanced shortcut.

## Precautions and common errors
- Verify phase sequence and connection diagram only using the lab’s approved method.
- Never change star/delta links while energized.
- Distinguish line quantities from phase quantities.
- Confirm that instruments are suitable for the system and measurement method.
- Do not assume the load is balanced unless the instructor specifies it.

## Viva questions
1. What is a three-phase system?
2. What is the phase displacement between phases?
3. State the star line-to-phase voltage relation.
4. State the delta line-to-phase current relation.
5. Write the balanced three-phase real-power equation.
6. What does power factor represent?
7. Why can the balanced formula be inaccurate for an unbalanced load?

## Result
Three-phase power was measured for star and delta load configurations. Enter the measured readings and state whether the expected relations were verified.

## Connection diagrams — star and delta

The following show only the load-element relationships. They omit the source, protection and measuring instruments; use the instructor-approved trainer diagram for actual connections.

**Star (Y) load**
```text
 L1 ───[ Z1 ]───┐
                │
 L2 ───[ Z2 ]───┼──● N (star point)
                │
 L3 ───[ Z3 ]───┘
```

**Delta (Δ) load**
```text
             L1
              ●
             / \\
        [Z31]   [Z12]
           /     \\
         ●──[Z23]──●
        L3          L2
```

For a balanced star load, \(V_L=\sqrt3V_{ph}\) and \(I_L=I_{ph}\). For a balanced delta load, \(V_L=V_{ph}\) and \(I_L=\sqrt3I_{ph}\).

## Three-phase voltage waveform illustration

Balanced phase voltages have equal frequency and are displaced by \(120^\circ\). The normalized sample values below illustrate three sine waves:
\[
v_A=\sin\theta,\quad v_B=\sin(\theta-120^\circ),\quad
v_C=\sin(\theta+120^\circ).
\]

| \(\theta\) | \(v_A/V_m\) | \(v_B/V_m\) | \(v_C/V_m\) |
|---:|---:|---:|---:|
| 0° | 0 | −0.866 | +0.866 |
| 60° | +0.866 | −0.866 | 0 |
| 120° | +0.866 | 0 | −0.866 |
| 180° | 0 | +0.866 | −0.866 |
| 240° | −0.866 | +0.866 | 0 |
| 300° | −0.866 | 0 | +0.866 |
| 360° | 0 | −0.866 | +0.866 |

The values are normalized and rounded; they illustrate phase displacement, not measured lab readings or phase sequence.

This is a phase-shift concept, not a scale-accurate plot. Do not infer phase sequence or measured values from this sketch.
