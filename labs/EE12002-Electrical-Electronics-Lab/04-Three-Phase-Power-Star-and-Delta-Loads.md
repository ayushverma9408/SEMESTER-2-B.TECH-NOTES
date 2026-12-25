# Experiment 4 — Three-Phase Power with Star- and Delta-Connected Loads

## Aim
To measure and compare three-phase power for star-connected and delta-connected variable loads.

## Apparatus
Three-phase laboratory trainer/source, variable resistive load bank, approved power-measuring instrument(s), voltmeter, ammeter(s), leads and protective equipment specified by the instructor.

## Safety first
Three-phase supplies can be lethal. This is a supervised laboratory experiment only. Do not construct or alter a three-phase connection unless the source is isolated and the instructor has checked the wiring. Use the trainer’s protective devices and never assume a conductor is safe because a switch appears OFF.

## Theory
A balanced three-phase system has three equal-frequency phase voltages separated by \(120^\circ\).

For a balanced star (Y) connection:
\[
V_L=\sqrt3 V_{ph},\qquad I_L=I_{ph}.
\]
For a balanced delta (Δ) connection:
\[
V_L=V_{ph},\qquad I_L=\sqrt3 I_{ph}.
\]
For either balanced connection, total real power is
\[
P=\sqrt3 V_L I_L\cos\phi
=3V_{ph}I_{ph}\cos\phi.
\]
For a balanced purely resistive load, \(\cos\phi\approx1\). For unbalanced loads, do not blindly apply the balanced-load formula; use the measurement method and equations specified by the instructor.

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

| Connection | Load setting | \(V_L\) (V) | \(I_L\) (A) | Power factor (if known) | Measured power (W) |
|---|---|---:|---:|---:|---:|
| Star | | | | | |
| Star | | | | | |
| Delta | | | | | |
| Delta | | | | | |

## Calculations
For a balanced load:
\[
P_{Y/\Delta}=\sqrt3V_LI_L\cos\phi.
\]
Where phase quantities are measured:
\[
P=3V_{ph}I_{ph}\cos\phi.
\]
Show the units and identify whether each voltage/current is a line or phase quantity.

## Expected verification
The readings should be consistent with the connection relationships and three-phase power equation for the load balance and power factor actually used.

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
