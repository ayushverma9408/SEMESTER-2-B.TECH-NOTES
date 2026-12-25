# Lesson 103 — Diode, Rectifier and Zener Design Case Studies

## 1. Rectifier calculations: state the model

Unless specified otherwise, the following first calculation uses ideal diodes and no smoothing capacitor. For a sinusoidal input with peak value \(V_m\):

- Half-wave average output: \(V_{DC}=V_m/\pi\).
- Full-wave average output: \(V_{DC}=2V_m/\pi\).
- Full-wave ripple frequency: \(2f\), where \(f\) is the AC input frequency.

These are average values, not RMS values.

## 2. Worked case: bridge rectifier

An ideal bridge rectifier is supplied by 12 V RMS, 50 Hz AC. Find the peak input, average output and ripple frequency.

\[
V_m=\sqrt2V_{rms}=\sqrt2(12)=16.97\text{ V}
\]

For an ideal full-wave bridge:

\[
V_{DC}=\frac{2V_m}{\pi}
=\frac{2(16.97)}{\pi}
\approx10.80\text{ V}
\]

\[
f_{ripple}=2(50)=100\text{ Hz}
\]

In a practical bridge, two diodes conduct in each half-cycle, so the output peak is reduced by approximately two forward drops under the simple constant-drop model.

## 3. Compare rectifier configurations

| Feature | Half-wave | Full-wave centre-tap | Bridge |
|---|---|---|---|
| Diodes | 1 | 2 | 4 |
| Input half-cycles used | One | Both | Both |
| Ripple frequency | \(f\) | \(2f\) | \(2f\) |
| PIV per diode (ideal model) | \(V_m\) | \(2V_m\) | \(V_m\) |

PIV means peak inverse voltage. Use the topology-specific value; do not transfer the centre-tap result to a bridge.

## 4. Zener regulator reasoning

A basic Zener shunt regulator has a series resistor and a reverse-biased Zener diode connected across the load. In its regulation region, the output is approximately \(V_Z\).

The series-resistor current is:

\[
I_S=\frac{V_{in}-V_Z}{R_S}
\]

It divides between load and Zener:

\[
I_S=I_L+I_Z
\]

A valid design check must confirm that the Zener remains within its specified current and power limits for the full input and load range. Merely obtaining \(V_o=V_Z\) is not enough.

## 5. Fault diagnosis (conceptual/simulation)

- **No output:** check input path, diode orientation and open connections in the circuit model.
- **Output lower than expected:** account for diode forward drops and load current.
- **Excessive ripple:** examine whether filtering is present and whether the load/filter assumptions match the formula.
- **Zener output not regulated:** the Zener may be outside its regulation-current range or the series resistor/load assumptions may be wrong.

## 6. Practice

A 20 V peak sinusoid is applied to an ideal full-wave rectifier. Find average output and ripple frequency for a 60 Hz input.

\[
V_{DC}=\frac{2(20)}{\pi}=12.73\text{ V}
\]

\[
f_{ripple}=120\text{ Hz}
\]

**Answer:** approximately 12.73 V average and 120 Hz ripple.

**Safety note:** These are paper/simulation exercises. Do not connect experimental rectifier circuits to mains supplies; use properly isolated, current-limited educational equipment under qualified supervision.

**Exam takeaway:** Write whether the diode model is ideal or practical, and distinguish peak, RMS and average quantities.