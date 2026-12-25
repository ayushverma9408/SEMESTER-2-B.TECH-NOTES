# Experiment 1 — Verification of Thevenin’s and Norton’s Theorems

## Aim
To verify Thevenin’s and Norton’s theorems for a linear DC resistive network by comparing the load current obtained from the original network with that obtained from its equivalent circuit.

## Learning outcomes
- Distinguish a load from the source network.
- Determine open-circuit voltage and equivalent resistance.
- Construct Thevenin and Norton equivalents and verify load current.

## Apparatus
Regulated DC supply, resistors, rheostat or resistance box, breadboard/trainer board, digital multimeter, connecting leads and a switch.

## Theory

**Thevenin’s theorem:** Any linear two-terminal network of independent sources and resistances can be replaced, as viewed from its load terminals, by an ideal voltage source \(V_{th}\) in series with an equivalent resistance \(R_{th}\).

1. Remove the load \(R_L\) and measure the open-circuit terminal voltage. This is \(V_{th}\).
2. Deactivate independent sources to find \(R_{th}\): replace ideal voltage sources by shorts and ideal current sources by opens. Keep dependent sources active; if present, use a test source.
3. Reconnect \(R_L\). The predicted load current is
   \[
   I_L=\frac{V_{th}}{R_{th}+R_L}.
   \]

**Norton’s theorem:** The same network is equivalent to a current source \(I_N\) in parallel with \(R_N\), where
\[
R_N=R_{th},\qquad I_N=\frac{V_{th}}{R_{th}}.
\]
The load current predicted by current division is
\[
I_L=I_N\frac{R_N}{R_N+R_L}.
\]

## Circuit concept
Original network: DC source and resistor network feeding the output terminals \(a-b\), with \(R_L\) connected across \(a-b\).

Thevenin equivalent: \(V_{th}\) in series with \(R_{th}\) and \(R_L\).

Norton equivalent: \(I_N\) in parallel with \(R_N\), with \(R_L\) connected across the same two terminals.

## Procedure
1. Assemble the original network exactly as shown in the instructor’s circuit diagram, with supply OFF.
2. Check resistor values and polarity; obtain instructor approval before energizing.
3. Connect the selected load and measure the voltage across and current through it.
4. Switch OFF the supply and remove the load. Measure the open-circuit voltage \(V_{th}\).
5. Determine \(R_{th}\) using the approved source-deactivation method. Never use an ohmmeter on an energized circuit.
6. Calculate the predicted load current from the Thevenin equivalent.
7. Calculate \(I_N\) and \(R_N\), then predict load current using the Norton equivalent.
8. Reconnect the original network and compare measured and predicted currents.

## Observation tables

| Quantity | Symbol | Measured/calculated value |
|---|---:|---:|
| Load resistance | \(R_L\) | |
| Load voltage in original circuit | \(V_L\) | |
| Load current in original circuit | \(I_L\) | |
| Open-circuit voltage | \(V_{th}\) | |
| Equivalent resistance | \(R_{th}\) | |
| Norton current | \(I_N\) | |
| Predicted Thevenin load current | \(I_{L,th}\) | |
| Predicted Norton load current | \(I_{L,N}\) | |

## Calculations
\[
I_{L,th}=\frac{V_{th}}{R_{th}+R_L},\quad
I_N=\frac{V_{th}}{R_{th}},\quad
I_{L,N}=I_N\frac{R_{th}}{R_{th}+R_L}.
\]
Percentage difference between measured and predicted current:
\[
\%\text{ difference}=
\frac{|I_{measured}-I_{predicted}|}{|I_{predicted}|}\times100\%.
\]
Use consistent units and state which predicted value is used. If the predicted current is zero (or extremely close to zero), percentage difference is undefined or misleading; report the absolute current difference instead.

## Expected verification
The measured load current should be close to both equivalent-circuit predictions within component tolerance and instrument uncertainty. Thevenin and Norton predictions should agree algebraically.

## Precautions and common errors
- Switch OFF the supply before changing connections.
- Never measure resistance in a live circuit.
- Deactivate only independent sources when finding \(R_{th}\); do not remove resistors in the network.
- Observe meter polarity and correct current-meter series connection.
- Do not assume a short circuit is safe; use the lab’s current-limited supply and instructor-approved procedure.

## Viva questions
1. What does Thevenin’s theorem replace a network with?
2. Why is the load removed to measure \(V_{th}\)?
3. How is an ideal voltage source deactivated?
4. State the relation between Thevenin and Norton resistance.
5. What is the physical meaning of Norton current?
6. Does the equivalent circuit preserve internal branch currents? Why not?
7. What causes a difference between theoretical and measured values?

## Result
Thevenin’s and Norton’s equivalent circuits were [verified/not verified] by comparing the measured load current with the calculated values. Enter actual readings and explain any significant deviation.

## Circuit diagrams — conceptual equivalents

These sketches show the terminal relationships, not the exact resistor network from your lab sheet. Label the same output terminals \(a\) and \(b\) in all three cases.

**Original network with load**
```text
       ┌────── Linear DC network ──────┐
 (+) ──┤                               ├── a ──[ R_L ]── b
Source └───────────────────────────────┘
```

**Thevenin equivalent**
```text
       R_th
  ┌───/\/\/───[ + V_th - ]───┐
  │                          │
  └──────────[ R_L ]─────────┘
```

**Norton equivalent**
```text
       ┌──────[ R_N ]──────┐
       │                   │
       │       ↑ I_N       │
       ├──────( source )───┤
       │                   │
       └──────[ R_L ]──────┘
```

For both equivalent circuits, the load is connected across the same pair of terminals. The Thevenin and Norton source symbols above are conceptual; follow the polarity and current-arrow convention used in your calculations.

**Measurement reminder:** measure \(V_{th}\) with the load disconnected. Determine \(R_{th}\) only with the independent sources safely deactivated and the circuit isolated. Never use an ohmmeter on an energized network.
