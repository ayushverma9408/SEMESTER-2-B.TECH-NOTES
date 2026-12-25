# Lesson 44 — AC Circuits: Solved Numericals

## Core formulas

\[
\omega=2\pi f,\quad X_L=\omega L,\quad X_C=\frac{1}{\omega C}
\]

For a series RLC circuit:

\[
Z=R+j(X_L-X_C),\quad |Z|=\sqrt{R^2+(X_L-X_C)^2}
\]

\[
I=\frac{V}{|Z|},\quad \cos\phi=\frac{R}{|Z|}
\]

## Example 1 — Series RL

A 100 V RMS, 50 Hz supply feeds \(R=30\ \Omega\) and \(L=0.1\ H\) in series.

\[
X_L=2\pi(50)(0.1)=31.42\ \Omega
\]

\[
|Z|=\sqrt{30^2+31.42^2}=43.45\ \Omega
\]

\[
I=100/43.45=2.30\ A
\]

Current lags the supply voltage because the circuit is inductive.

## Example 2 — Series RC

Let \(R=40\ \Omega\), \(X_C=30\ \Omega\), and \(V=100\ V\).

\[
|Z|=\sqrt{40^2+30^2}=50\ \Omega,\quad I=2\ A
\]

Power factor \(=40/50=0.8\), leading because the circuit is capacitive.

## Example 3 — AC power

For \(V=230\ V\), \(I=5\ A\), and power factor 0.8:

\[
P=VI\cos\phi=230(5)(0.8)=920\ W
\]

\[
S=VI=1150\ VA,\quad Q=VI\sin\phi=690\ VAR
\]

Here \(\sin\phi=0.6\), taking the positive magnitude of reactive power.

## Example 4 — Resonance

For \(L=0.2\ H\), \(C=50\ \mu F\):

\[
f_r=\frac{1}{2\pi\sqrt{LC}}\approx50.33\ Hz
\]

At ideal series resonance, \(X_L=X_C\), impedance is \(R\), and power factor is unity.

## Practice

1. Find \(X_L\) for 0.2 H at 50 Hz. **Answer:** 62.83 Ω.
2. Find \(X_C\) for 100 μF at 50 Hz. **Answer:** 31.83 Ω.
3. A 120 V load draws 2 A at 0.5 power factor. Find real power. **Answer:** 120 W.
4. In a pure capacitor, does current lead or lag voltage? **Answer:** Leads by 90°.
5. What is the series RLC power factor at resonance? **Answer:** Unity.

## Check before submitting

Use RMS values for ordinary AC power formulas unless stated otherwise. Keep reactance in ohms, frequency in hertz and inductance in henries. Clearly state leading or lagging power factor.