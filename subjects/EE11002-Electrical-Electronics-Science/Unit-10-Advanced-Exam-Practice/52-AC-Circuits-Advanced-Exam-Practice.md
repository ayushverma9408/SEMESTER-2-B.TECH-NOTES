# Lesson 52 — AC Circuits: Advanced Exam Practice

**Level:** Challenging · **Focus:** complex impedance, resonance, power triangle and phasors

## 1. Reliable method

Use RMS phasors. For a series circuit:

\[
Z=R+j(X_L-X_C),\quad X_L=2\pi fL,\quad X_C=\frac{1}{2\pi fC}
\]

\[
|Z|=\sqrt{R^2+(X_L-X_C)^2},\quad I=\frac{V}{|Z|}
\]

Positive net reactance means inductive; negative means capacitive.

## 2. Worked problem A — Series RLC (5 marks)

A \(100\text{ V RMS}, 50\text{ Hz}\) supply feeds \(R=30\,\Omega\), \(L=0.1592\text{ H}\), and \(C=106.1\,\mu\text{F}\) in series. Find current and power factor.

\[
X_L=2\pi(50)(0.1592)\approx50.0\,\Omega
\]

\[
X_C=\frac{1}{2\pi(50)(106.1\times10^{-6})}\approx30.0\,\Omega
\]

Thus \(Z=30+j20\,\Omega\), and

\[
|Z|=\sqrt{30^2+20^2}=36.06\,\Omega
\]

\[
I=\frac{100}{36.06}=2.773\text{ A}
\]

\[
\cos\phi=\frac{R}{|Z|}=\frac{30}{36.06}=0.832
\]

Net reactance is inductive, so current lags voltage.

## 3. Worked problem B — Power triangle (5 marks)

A load takes \(5\) A from a \(230\) V RMS supply at power factor \(0.8\) lagging.

\[
S=VI=230(5)=1150\text{ VA}
\]

\[
P=VI\cos\phi=1150(0.8)=920\text{ W}
\]

Since \(\sin\phi=0.6\),

\[
Q=VI\sin\phi=1150(0.6)=690\text{ var}
\]

The lagging load has positive inductive reactive power under the passive sign convention.

## 4. Worked problem C — Series resonance (5 marks)

For \(L=0.2\text{ H}\) and \(C=50\,\mu\text{F}\):

\[
f_r=\frac{1}{2\pi\sqrt{LC}}
=\frac{1}{2\pi\sqrt{0.2(50\times10^{-6})}}
\approx50.33\text{ Hz}
\]

At ideal series resonance, \(X_L=X_C\), impedance is minimum and equals \(R\), current is maximum, and power factor is unity.

## 5. Exam practice

**Q1 (2 marks).** What is the impedance angle for \(Z=8-j6\,\Omega\)?  
**Answer:** \(\phi=\tan^{-1}(-6/8)=-36.87^\circ\), capacitive.

**Q2 (5 marks).** A \(120\) V load draws \(3\) A at \(0.6\) leading. Find \(P,Q,S\).  
**Answer:** \(S=360\) VA; \(P=216\) W; \(|Q|=288\) var, capacitive (negative with passive sign convention).

**Q3 (5 marks).** Explain why a capacitor current leads its voltage by \(90^\circ\) in sinusoidal steady state.  
**Answer:** \(i=C\,dv/dt\); differentiating a sinusoidal voltage advances its phase by \(90^\circ\).

## 6. Common traps

- Mixing peak voltage with RMS current.
- Forgetting the sign of \(X_L-X_C\).
- Calling a leading power factor inductive.
- Using \(P=VI\) instead of \(P=VI\cos\phi\) for a single-phase AC load.

## Quick revision

\[
S=VI,\quad P=VI\cos\phi,\quad Q=VI\sin\phi,\quad S^2=P^2+Q^2
\]
