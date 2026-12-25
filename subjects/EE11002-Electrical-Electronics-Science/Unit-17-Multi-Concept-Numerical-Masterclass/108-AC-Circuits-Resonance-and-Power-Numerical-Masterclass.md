# Lesson 108 — AC Circuits: Resonance and Power Numerical Masterclass

## Problem 1 — Series RLC impedance

A series circuit has \(R=12\,\Omega\), \(L=0.1\text{ H}\), \(C=100\,\mu\text{F}\), and frequency \(50\text{ Hz}\).

\[
X_L=2\pi fL=31.416\,\Omega
\]
\[
X_C=\frac{1}{2\pi fC}=31.831\,\Omega
\]

Net reactance:

\[
X=X_L-X_C=-0.415\,\Omega
\]

\[
Z=12-j0.415\,\Omega,\quad |Z|\approx12.007\,\Omega
\]

The circuit is slightly capacitive, so current leads voltage. The power factor is approximately \(12/12.007=0.9994\) leading.

## Problem 2 — Resonant frequency

For an ideal series RLC circuit:

\[
f_r=\frac{1}{2\pi\sqrt{LC}}
\]

With \(L=0.1\text{ H}\), \(C=100\,\mu\text{F}=10^{-4}\text{ F}\):

\[
f_r=\frac{1}{2\pi\sqrt{10^{-5}}}\approx50.33\text{ Hz}
\]

At resonance, \(X_L=X_C\), net reactance is zero, impedance is \(R\), and power factor is unity for the ideal series circuit.

## Problem 3 — Real, reactive and apparent power

A 230 V RMS load draws 5 A at 0.8 lagging power factor.

\[
S=VI=230(5)=1150\text{ VA}
\]
\[
P=VI\cos\phi=1150(0.8)=920\text{ W}
\]
\[
\sin\phi=\sqrt{1-0.8^2}=0.6
\]
\[
Q=VI\sin\phi=1150(0.6)=690\text{ var}
\]

Check: \(920^2+690^2=1150^2\).

## Common exam traps

1. Convert microfarads to farads before calculating \(X_C\).
2. A negative \(X_L-X_C\) means capacitive, not inductive.
3. Resonance does not mean current is always zero; in a series circuit, impedance is minimum.
4. Use RMS quantities in standard AC power formulas.

## Practice

A 100 V RMS supply feeds a series circuit with \(R=6\,\Omega\) and net reactance \(8\,\Omega\) inductive. Find impedance, current, power factor and real power.

**Answer:** \(|Z|=10\,\Omega\), \(I=10\text{ A}\), pf \(=0.6\) lagging, \(P=600\text{ W}\).