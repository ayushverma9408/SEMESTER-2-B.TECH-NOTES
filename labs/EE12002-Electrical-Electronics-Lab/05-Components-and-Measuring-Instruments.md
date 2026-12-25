# Experiment 5 — Familiarization with Components and Measuring Instruments

## Aim
To identify common electrical/electronic components and become familiar with safe, correct use of basic laboratory measuring instruments.

## Apparatus
Resistors, capacitors, inductors, diodes, LEDs, transistors, switches, breadboard, regulated DC supply, digital multimeter, oscilloscope and function generator (as available).

## Theory and identification

| Component/instrument | Main function | Important identification or setting |
|---|---|---|
| Resistor | Limits current / sets voltage | Colour code or printed value; Ω |
| Capacitor | Stores electric charge | Capacitance, voltage rating, polarity if electrolytic |
| Inductor | Stores energy in magnetic field | Inductance, current rating |
| Diode | Conducts preferentially in one direction | Anode and cathode |
| LED | Emits light when forward biased | Polarity and current limit |
| BJT | Current-controlled transistor device | Emitter, base, collector; check part datasheet |
| DC supply | Provides controlled DC voltage | Voltage, current limit, output enable |
| Digital multimeter | Measures V, I, resistance and other quantities | Correct socket, mode and range |
| Oscilloscope | Displays voltage versus time | Probe attenuation, coupling, time/div, V/div |
| Function generator | Produces test waveforms | Waveform, frequency, amplitude, offset |

## Multimeter basics
- Voltage: connect the meter in parallel with the element.
- Current: place the meter in series in the branch; use the correct current socket.
- Resistance/continuity: circuit must be de-energized and capacitors safely discharged by the approved method.
- Never measure resistance on an energized circuit. Never place a meter in current mode directly across a source.

## Oscilloscope basics
The vertical scale is volts per division and the horizontal scale is time per division. For a stable periodic waveform, measure peak-to-peak voltage and period:
\[
V_{pp}=N_v(\text{V/div}),\qquad
T=N_t(\text{s/div}),\qquad f=\frac1T.
\]
For a sine wave with zero DC offset:
\[
V_p=\frac{V_{pp}}2,\qquad V_{rms}=\frac{V_p}{\sqrt2}.
\]
These sine-wave conversions do not apply to arbitrary waveforms.

## Procedure
1. Identify each supplied component; record its marking, nominal value, tolerance and polarity where applicable.
2. Compare resistor colour-code readings with the multimeter measurement.
3. Identify capacitor polarity and voltage rating from its body marking; do not energize an unknown component.
4. Under instructor direction, set a current-limited DC supply and measure its output voltage.
5. Observe a low-voltage signal on the oscilloscope; record V/div, time/div, probe factor and coupling.
6. Use the function generator to select the instructor-specified waveform and frequency, then verify it on the oscilloscope.
7. Return all controls to the prescribed safe state and switch off equipment.

## Observation table

| Item | Marking / nominal value | Measured value | Unit | Notes (polarity, tolerance, range) |
|---|---|---|---|---|
| Resistor 1 | | | Ω | |
| Resistor 2 | | | Ω | |
| Capacitor | | | F | |
| Inductor | | | H | |
| Diode / LED | | | — | Polarity, marking, current limit |
| BJT | | | — | Part number and terminal identification |
| DC supply output | | | V | |
| Oscilloscope \(V_{pp}\) | | | V | |
| Oscilloscope period \(T\) | | | s | |
| Calculated frequency | | | Hz | |

## Precautions and common errors
- Read the meter socket and mode before connecting.
- Start with a suitable high range if the quantity is unknown, then reduce range as appropriate.
- Observe component polarity and maximum ratings.
- Do not connect oscilloscope ground clips arbitrarily; many bench scopes have earth-referenced grounds. Ask the instructor before connecting to a circuit.
- Avoid shorting supply outputs; use current limiting.

## Viva questions
1. What is the difference between active and passive components?
2. How is a voltmeter connected?
3. How is an ammeter connected?
4. Why must resistance be measured with power OFF?
5. What does resistor tolerance mean?
6. Define oscilloscope V/div and time/div.
7. How is frequency obtained from period?
8. Why is a current limit useful on a DC supply?

## Result
The listed components and instruments were identified and basic measurements were performed. Record the actual component values and instrument settings.

## Instrument connection diagrams

**Voltmeter — connected in parallel**
```text
      ┌──────( V )──────┐
  ────●──────[ R ]──────●────
      └─────────────────┘
```

**Ammeter — connected in series**
```text
  + supply ───( A )────[ R ]──── − supply
```

Never connect an ammeter directly across a source. Select the correct meter socket and mode before connecting.

## Oscilloscope waveform illustration

A sine wave displayed on the oscilloscope:

```text
 +Vp       /‾‾\\          /‾‾\\
  0 ──────/────\\────────/────\\──── time
 -Vp     /      \\______/      \\____
          ←── T ──→
```

Measure \(V_{pp}\) vertically and period \(T\) horizontally using the graticule:
\[
V_{pp}=N_v(\mathrm{V/div}),\qquad
T=N_t(\mathrm{s/div}),\qquad f=1/T.
\]
Apply the probe attenuation factor where relevant. This waveform is illustrative only.
