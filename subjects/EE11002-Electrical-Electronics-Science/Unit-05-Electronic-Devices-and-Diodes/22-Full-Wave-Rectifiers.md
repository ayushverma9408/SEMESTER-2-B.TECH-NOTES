# Lesson 22 — Full-Wave Rectifiers

## 1. Principle

A full-wave rectifier converts both half-cycles of an AC input into output current flowing in the same direction through the load. Its output is pulsating DC.

Two common arrangements are:
1. Centre-tapped full-wave rectifier using two diodes.
2. Bridge rectifier using four diodes.

## 2. Centre-tapped circuit

The transformer secondary has a centre tap, creating two equal secondary halves.

- During one half-cycle, one diode conducts.
- During the other half-cycle, the other diode conducts.
- Load current has the same direction during both half-cycles.

For ideal diodes, each conducting diode carries the load current on alternate half-cycles.

## 3. Bridge rectifier

A bridge uses four diodes. Two diodes conduct during each half-cycle, steering current through the load in the same direction.

Advantages:
- No centre-tapped secondary is required.
- Both half-cycles are used.

In a practical bridge, two diode forward drops appear in the conducting path.

## 4. Average output voltage

For an ideal full-wave rectified sine wave with output peak $V_m$:

$$\boxed{V_{DC}=\frac{2V_m}{\pi}}$$

For a resistive load:

$$I_{DC}=\frac{2I_m}{\pi}$$

## 5. RMS output

$$\boxed{V_{rms}=\frac{V_m}{\sqrt2}}$$

$$I_{rms}=\frac{I_m}{\sqrt2}$$

## 6. Ripple frequency

Both input half-cycles produce output pulses, so:

$$\boxed{f_r=2f}$$

For a 50 Hz supply, ripple frequency is 100 Hz.

## 7. Peak inverse voltage

For ideal circuits:
- Centre-tapped full-wave rectifier: PIV per diode $=2V_m$, where $V_m$ is the peak voltage across one half of the secondary.
- Bridge rectifier: PIV per diode $=V_m$, where $V_m$ is the peak voltage across the complete secondary.

**Exam caution:** State which peak-voltage definition you are using. The two PIV expressions use different secondary-voltage references.

## 8. Worked example

An ideal full-wave rectifier produces a peak load voltage of 24 V across 120 Ω.

$$V_{DC}=\frac{2(24)}{\pi}=15.28\text{ V}$$

$$V_{rms}=\frac{24}{\sqrt2}=16.97\text{ V}$$

$$I_m=\frac{24}{120}=0.2\text{ A}$$

$$I_{DC}=\frac{2(0.2)}{\pi}=0.1273\text{ A}$$

Ripple frequency for 50 Hz input is 100 Hz.

## 9. Half-wave versus full-wave

| Property | Half-wave | Full-wave |
|---|---:|---:|
| Input half-cycles used | One | Both |
| Ideal average output | $V_m/\pi$ | $2V_m/\pi$ |
| Ideal RMS output | $V_m/2$ | $V_m/\sqrt2$ |
| Ripple frequency | $f$ | $2f$ |
| Output smoothness | More ripple | Less ripple |

## 10. Practice questions

1. Find ideal average output for $V_m=50$ V. **Answer:** $100/\pi=31.83$ V.
2. Find RMS output for $V_m=50$ V. **Answer:** 35.36 V.
3. What is ripple frequency for 60 Hz input? **Answer:** 120 Hz.
4. State the number of diodes in a bridge. **Answer:** Four.
5. How many diodes conduct at a time in a bridge? **Answer:** Two.
6. Why is full-wave rectification better for obtaining DC? **Answer:** Both half-cycles contribute, giving a higher average output and higher ripple frequency.

**Quick revision:** $V_{DC}=2V_m/\pi$; $V_{rms}=V_m/\sqrt2$; ripple frequency $=2f$. Ideal formulae neglect diode drops and transformer losses.