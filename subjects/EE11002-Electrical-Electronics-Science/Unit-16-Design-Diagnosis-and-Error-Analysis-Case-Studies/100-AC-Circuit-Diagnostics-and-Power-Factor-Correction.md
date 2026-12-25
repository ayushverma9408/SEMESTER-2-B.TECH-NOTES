# Lesson 100 — AC Circuit Diagnostics and Power-Factor Correction

## 1. Read impedance before calculating current

For a series AC circuit:

\[
Z=R+j(X_L-X_C)
\]

\[
|Z|=\sqrt{R^2+(X_L-X_C)^2},\qquad I=\frac{V}{|Z|}
\]

- \(X_L=2\pi fL\): inductive reactance.
- \(X_C=1/(2\pi fC)\): capacitive reactance.
- Positive net reactance means inductive (lagging current).
- Negative net reactance means capacitive (leading current).

Use RMS voltage and current unless the question explicitly states peak values.

## 2. Worked case: identify the load behaviour

A series RL load is connected to a 230 V, 50 Hz supply. Let \(R=30\,\Omega\) and \(L=0.1273\text{ H}\).

First calculate inductive reactance:

\[
X_L=2\pi(50)(0.1273)\approx40\,\Omega
\]

Thus,

\[
Z=30+j40\,\Omega,\quad |Z|=50\,\Omega
\]

\[
I=\frac{230}{50}=4.6\text{ A}
\]

\[
\cos\phi=\frac{R}{|Z|}=\frac{30}{50}=0.6
\]

The load is inductive, so the power factor is **0.6 lagging**.

Real and reactive powers are:

\[
P=VI\cos\phi=230(4.6)(0.6)=634.8\text{ W}
\]

\[
Q=VI\sin\phi=230(4.6)(0.8)=846.4\text{ var}
\]

\[
S=VI=1058\text{ VA}
\]

Check: \(S^2=P^2+Q^2\), allowing for rounding.

## 3. Power-factor correction (ideal calculation)

A capacitor connected in parallel with an inductive load supplies leading reactive power. For ideal unity-power-factor correction, its reactive-power magnitude equals the load's inductive reactive power.

\[
Q_C=V^2\omega C,\qquad \omega=2\pi f
\]

Therefore,

\[
C=\frac{Q_C}{2\pi fV^2}
=\frac{846.4}{2\pi(50)(230)^2}
\approx50.9\,\mu\text{F}
\]

This is a theoretical sizing calculation. A real installation also requires equipment ratings, protection, harmonics and engineering assessment.

At ideal unity power factor, the supply current corresponding to the same real power is:

\[
I_{new}=\frac{P}{V}=\frac{634.8}{230}\approx2.76\text{ A}
\]

The real power has not disappeared; the supply current is lower because the reactive component is compensated.

## 4. Diagnostic clues

| Observation | Likely interpretation |
|---|---|
| Current lags voltage | Net inductive behaviour |
| Current leads voltage | Net capacitive behaviour |
| \(P\) is much smaller than \(S\) | Low power factor |
| \(X_L=X_C\) in an ideal series RLC circuit | Series resonance; impedance is \(R\) |
| Power factor correction changes current but not load real power (ideal case) | Reactive power is being supplied locally |

## 5. Common mistakes

- Using \(P=VI\) for a general AC load. Use \(P=VI\cos\phi\).
- Calling every low power factor “leading”. Determine the sign of \(X_L-X_C\).
- Using peak voltage in an RMS power formula.
- Placing the correction capacitor in series when the stated method is parallel compensation.

## 6. Practice

A 100 V RMS series circuit has \(R=8\,\Omega\) and net reactance \(+6\,\Omega\). Find impedance magnitude, current, power factor and real power.

**Answer:** \(|Z|=10\,\Omega\), \(I=10\text{ A}\), power factor \(0.8\) lagging, \(P=800\text{ W}\).

**Exam takeaway:** Report the magnitude and nature (leading/lagging) of power factor. Check that \(P\leq S\) and that the units are W, var and VA respectively.