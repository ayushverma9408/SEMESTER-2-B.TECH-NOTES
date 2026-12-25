# Lesson 111 — Rectifier Ripple and Zener Regulator Numerical Masterclass

## Problem 1 — Half-wave rectifier

An ideal half-wave rectifier receives a sinusoidal input of peak value 20 V and drives a resistive load of 100 Ω.

\[
V_{DC}=\frac{V_m}{\pi}=\frac{20}{\pi}=6.366\text{ V}
\]
\[
I_{DC}=\frac{V_{DC}}{R_L}=\frac{6.366}{100}=63.66\text{ mA}
\]

These are average output values for the ideal unfiltered half-wave waveform.

## Problem 2 — Full-wave bridge rectifier

An ideal bridge receives 15 V RMS at 50 Hz.

\[
V_m=\sqrt2(15)=21.213\text{ V}
\]
\[
V_{DC}=\frac{2V_m}{\pi}\approx13.50\text{ V}
\]
\[
f_{ripple}=2(50)=100\text{ Hz}
\]

For a practical bridge, two diode drops appear in the conducting path; the ideal result is therefore an upper approximation to the peak output.

## Problem 3 — Zener regulator current balance

A 15 V source feeds a 500 Ω series resistor and a 5 V Zener regulator. The load is 1 kΩ. Assume the Zener is in regulation.

\[
I_S=\frac{15-5}{500}=20\text{ mA}
\]
\[
I_L=\frac5{1000}=5\text{ mA}
\]
\[
I_Z=I_S-I_L=15\text{ mA}
\]

Zener power:

\[
P_Z=V_ZI_Z=5(0.015)=0.075\text{ W}
\]

The assumed regulation state is consistent only if this current and power are within the device's specified operating limits.

## Frequent mistakes

- Full-wave average is \(2V_m/\pi\), not \(V_m/\pi\).
- Bridge PIV per diode differs from centre-tapped full-wave PIV.
- Zener current is the series current minus load current.
- A regulator calculation must check minimum and maximum Zener current and power.

## Practice

A 12 V source feeds a 350 Ω resistor, a 5 V Zener and a 700 Ω load. Assuming regulation, calculate \(I_S\), \(I_L\), \(I_Z\) and \(P_Z\).

**Answer:** \(I_S=20\text{ mA}\), \(I_L=7.143\text{ mA}\), \(I_Z=12.857\text{ mA}\), \(P_Z\approx64.3\text{ mW}\).