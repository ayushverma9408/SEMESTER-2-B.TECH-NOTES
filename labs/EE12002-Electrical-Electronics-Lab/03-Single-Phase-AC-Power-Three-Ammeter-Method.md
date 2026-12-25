# Experiment 3 — Single-Phase AC Power by the Three-Ammeter Method

## Aim
To determine the power consumed by a single-phase load using the three-ammeter method and compare the result with the expected power relation.

## Apparatus
Single-phase AC trainer, non-inductive standard resistor, load under test, three suitable AC ammeters, connecting leads and instructor-approved protective arrangement.

## Safety first
This experiment involves AC mains or a laboratory AC source. Make connections only with the supply isolated and under direct instructor supervision. Use the rated trainer, enclosed terminals and correctly rated meters. Never handle exposed live conductors or change wiring while energized.

## Theory
The three-ammeter method uses a known non-inductive resistance \(R\) in parallel with the unknown load. The total current \(I\), current through the standard resistor \(I_R\), and current through the load \(I_L\) are measured.

The resistor current is in phase with the supply voltage:
\[
V=I_RR.
\]
The phasor relation is
\[
\vec I=\vec I_R+\vec I_L.
\]
If \(\phi\) is the phase angle between supply voltage and load current, the cosine rule gives
\[
I^2=I_R^2+I_L^2+2I_RI_L\cos\phi.
\]
Thus
\[
\cos\phi=\frac{I^2-I_R^2-I_L^2}{2I_RI_L}.
\]
The real power absorbed by the unknown load is
\[
P_L=VI_L\cos\phi.
\]
Since \(V=I_RR\), substitute the cosine-rule result:
\[
P_L=(I_RR)I_L
\left(\frac{I^2-I_R^2-I_L^2}{2I_RI_L}\right)
=\frac{R}{2}\left(I^2-I_R^2-I_L^2\right).
\]
Thus the standard-resistor current \(I_R\) cancels during simplification. All three current symbols in this expression are RMS magnitudes; their units must be the same (all A or all mA converted to A before calculating watts).
This expression assumes the standard resistor is effectively non-inductive and all three readings are RMS currents at the same frequency.

**Numerical consistency check (illustrative only):** let \(R=100\,\Omega\), \(I_R=0.10\,A\), \(I_L=0.15\,A\), and \(\cos\phi=0.5\). Then
\[
I^2=0.10^2+0.15^2+2(0.10)(0.15)(0.5)=0.0475,
\quad I\approx0.218\,A.
\]
The supply voltage is \(V=I_RR=10\,V\), so
\[
P_L=VI_L\cos\phi=10(0.15)(0.5)=0.75\,W.
\]
Using the three-ammeter formula gives
\[
P_L=\frac{100}{2}(0.0475-0.0100-0.0225)=0.75\,W.
\]
Both routes give the same result. These numbers are only an arithmetic check, not prescribed lab readings.

## Circuit concept
Connect the known non-inductive resistor and unknown load in parallel across the approved single-phase AC supply. Place one ammeter in series with the supply to measure total current, and one in each parallel branch to measure \(I_R\) and \(I_L\). Follow the actual trainer diagram for terminal placement.

## Procedure
1. Identify the supply rating, meter AC range and standard resistor rating from the lab sheet.
2. With the source isolated, have the instructor verify the parallel branches and the three ammeter positions.
3. Select appropriate meter ranges before energizing.
4. Energize only after approval; record total and branch RMS currents.
5. Isolate the supply before changing load or range connections.
6. Repeat readings if instructed, keeping the supply conditions consistent.
7. Calculate power and power factor; compare with any wattmeter/reference reading provided by the lab.

## Observation table

| Trial | \(R\) (Ω) | Total current \(I\) (A) | Resistor current \(I_R\) (A) | Load current \(I_L\) (A) | Calculated \(P\) (W) |
|---|---:|---:|---:|---:|---:|
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |

## Calculations
\[
P=\frac{R}{2}(I^2-I_R^2-I_L^2),\qquad
V=I_RR.
\]
Then calculate power factor using
\[
\cos\phi=\frac{I^2-I_R^2-I_L^2}{2I_RI_L}
=\frac{P_L}{VI_L}.
\]
For an ordinary passive load, the power factor magnitude should lie between 0 and 1. A value outside this range indicates inconsistent readings, units, wiring or violation of the method assumptions. The method determines \(\cos\phi\), not whether the load is leading or lagging; that requires phase information or knowledge of the load.

## Expected verification
The calculated load power should be physically reasonable and agree with a reference measurement within experimental uncertainty.

## Precautions and common errors
- Never connect an ammeter directly across a voltage source.
- Ensure each ammeter is in series with its intended branch.
- Use RMS AC readings and a non-inductive standard resistor of adequate power rating.
- Isolate supply before any wiring change.
- Do not exceed meter, resistor or trainer ratings.

## Viva questions
1. Why are three ammeters used?
2. Why must the standard resistor be non-inductive?
3. What is the phasor relation among the three currents?
4. Why is the resistor current in phase with voltage?
5. Derive the power expression from the cosine rule.
6. What is the difference between real power and apparent power?
7. Why must the readings be RMS values?

## Result
The single-phase load power was calculated as ______ W by the three-ammeter method using the recorded RMS readings.

## Circuit diagram — three-ammeter connection

The standard non-inductive resistor \(R\) and unknown load \(Z_L\) are connected in parallel. Each ammeter is in series with the branch whose current it measures.

```text
                ┌────( A_R )────[ R ]────┐
 AC supply  ─( A )                      ├── return
                └────( A_L )────[ Z_L ]─┘

A   : total RMS current I
A_R : standard-resistor current I_R
A_L : load current I_L
Voltage V is across both parallel branches.
```

Use the actual trainer's wiring diagram and meter terminals; this is a connection concept, not a mains wiring instruction.

## Phasor illustration

Take the supply voltage and resistor current \(\vec I_R\) as the horizontal reference. For a lagging (inductive) load, \(\vec I_L\) is below that axis. The total current \(\vec I\) is the diagonal resultant from the same origin and lies between \(\vec I_R\) and \(\vec I_L\).

```text
O────────────────────────────► I_R
 \\\  φ
  \\\──────────────► I (resultant)
   \\\
    \\\───────────► I_L (lagging)
```

The sloping rays are schematic: all three phasors start at O; the resultant lies between the reference current and the lagging load current. For a leading (capacitive) load, \(\vec I_L\) and the resultant are above the reference axis.

Vector relation and magnitude:
\[
\vec I=\vec I_R+\vec I_L,
\qquad
I^2=I_R^2+I_L^2+2I_RI_L\cos\phi.
\]
The three-ammeter readings provide magnitudes; the cosine rule determines \(\cos\phi\), but does not by itself identify whether the load is leading or lagging.
