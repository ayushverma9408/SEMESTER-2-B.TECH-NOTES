# Experiment 9 — Design and Study of Operational-Amplifier Circuits

## Aim
To design and study basic operational-amplifier circuits and verify their input-output relationships.

## Apparatus
Op-amp IC (for example, the device specified by the instructor), regulated dual or single supply as required by the IC, resistors, breadboard, function generator, oscilloscope and digital multimeter.

## Safety and device limits
Use only the supply range and pinout in the exact IC datasheet. Check whether the selected device supports the intended supply rails and input common-mode range. Switch OFF before wiring; obtain instructor approval before applying power.

## Theory
An operational amplifier has high open-loop gain and differential inputs:
\[
V_o=A_{OL}(V_+-V_-).
\]
With negative feedback and operation in its linear region, an ideal op-amp model uses:
- input currents approximately zero;
- \(V_+\approx V_-\) (virtual short);
- output limited by the supply rails in practice.

### Inverting amplifier
The input is applied through \(R_{in}\) to the inverting terminal; the non-inverting terminal is at the reference potential. With feedback resistor \(R_f\):
\[
A_v=\frac{V_o}{V_i}=-\frac{R_f}{R_{in}}.
\]
The negative sign indicates phase inversion.

### Non-inverting amplifier
The input is applied to the non-inverting terminal:
\[
A_v=1+\frac{R_f}{R_1}.
\]
The output is in phase with the input within the circuit’s bandwidth.

### Voltage follower
With output directly fed back to the inverting input:
\[
A_v\approx1,\qquad V_o\approx V_i.
\]
It provides buffering (high input impedance and low output impedance in the idealized model).

Other circuits—such as summing, difference, integrator or comparator—should be attempted only if included in the instructor’s experiment sheet. A comparator is normally used without linear negative feedback and should not be analyzed using the linear virtual-short assumption.

## Circuit concept
Build the inverting, non-inverting or follower topology using the exact pin diagram and component values provided by the instructor. Add supply decoupling if required by the device datasheet and lab instructions.

## Procedure
1. Identify the op-amp part number and consult its datasheet for pinout, supply range and output limits.
2. Calculate the expected gain from the selected resistor values.
3. With power OFF, wire the circuit and have it checked.
4. Apply a small, low-frequency input signal within the permitted range.
5. Measure input and output using the oscilloscope; record amplitude, phase relationship and any clipping.
6. Repeat for the other assigned topology after switching OFF and rewiring.
7. Compare measured gain with theoretical gain and discuss non-ideal effects.

## Observation table

| Configuration | \(R_{in}\) (Ω) | \(R_f\) (Ω) | \(R_1\) (Ω) | Input amplitude (V) | Output amplitude (V) | Measured gain |
|---|---:|---:|---:|---:|---:|---:|
| Inverting | | | | | | |
| Non-inverting | — | | | | | |
| Follower | — | — | — | | | |

## Calculations
For the inverting amplifier:
\[
A_{v,theory}=-\frac{R_f}{R_{in}}.
\]
For the non-inverting amplifier:
\[
A_{v,theory}=1+\frac{R_f}{R_1}.
\]
Measured gain magnitude:
\[
|A_{v,measured}|=\frac{|V_o|}{|V_i|}.
\]
For the inverting circuit, record phase inversion separately. If the output clips, reduce input amplitude or gain as directed; a clipped waveform cannot be used to estimate the linear closed-loop gain.

## Expected verification
Measured gain should be reasonably close to the theoretical value at a suitable frequency and amplitude. Deviations can result from resistor tolerance, finite open-loop gain, bandwidth, slew rate, input offset and output-swing limits.

## Precautions and common errors
- Confirm the IC notch/pin-1 orientation and supply pins.
- Never exceed the op-amp’s supply or input common-mode ratings.
- Check whether the device requires dual supplies or can operate from a single supply.
- Keep input amplitude low enough to avoid output saturation.
- Distinguish the inverting and non-inverting terminals.
- Do not assume ideal behaviour at every frequency.

## Viva questions
1. What is an operational amplifier?
2. What is open-loop gain?
3. What is negative feedback?
4. Explain the virtual-short concept.
5. Why does an inverting amplifier have a negative gain?
6. Derive the gain of a non-inverting amplifier.
7. What is a voltage follower used for?
8. What is slew rate?
9. What causes output saturation?
10. Why should the datasheet be checked before wiring?

## Result
The assigned op-amp circuit(s) were constructed and tested. Compare measured gain and waveform with the theoretical result and note any non-ideal behaviour.

## Circuit diagrams — basic op-amp configurations

The pin numbers and supply connections are intentionally omitted because they depend on the exact IC. Consult its datasheet and the instructor's circuit sheet before wiring.

**Inverting amplifier**
```text
                 R_f
            ┌──/\/\/───┐
            │          │
V_in ─R_in──●──(−)     │
                |\\     │
GND ─────────(+) | \\____●── V_out
                | /
                |/
```

**Non-inverting amplifier**
```text
V_in ─────────────── (+)\
                         \_____ V_out
                  (−) ___/
                   ●
                   ├────[ R1 ]──── GND
                   └────[ Rf ]──── V_out
```

The inverting-input node is the junction of \(R_1\) and \(R_f\); \(R_f\) returns from the output to that node.

**Voltage follower**
```text
V_in ─────────(+) |\\
                  | \\____●── V_out
             (−)  | /    │
              └───|/─────┘
```

## Waveform illustrations

For an inverting amplifier, the output is amplified and inverted (ideal linear operation):

```text
V_in:       /‾\\      /‾\\
 0 ────────/───\\────/───\\──── time
           \\___/    \\___/

V_out:   \\____/    \\____/
 0 ───────\\──/──────\\──/───── time
            ‾‾        ‾‾
```

For a non-inverting amplifier, the output is amplified without phase inversion. A follower reproduces the input approximately at unity gain. If the output approaches the supply rails, clipping occurs and the linear gain equations no longer describe the waveform.
