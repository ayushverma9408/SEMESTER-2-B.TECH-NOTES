# Lesson 76 — AC Circuits — Formula Sheet and Concept Checks

**Subject:** EE11002 — Electrical and Electronics Science  
**Use:** Last-minute revision and formula verification. Formulae are accompanied by assumptions and conceptual checks; they are not a substitute for the derivations in earlier lessons.

## Sinusoidal quantities

- $v(t)=V_m\sin(\omega t+\theta)$.
- Angular frequency: $\omega=2\pi f$; period: $T=1/f$.
- For a sine wave: $V_{rms}=V_m/\sqrt2$ and $I_{rms}=I_m/\sqrt2$.
- Peak factor: $\sqrt2$; form factor: approximately $1.11$ for a sinusoid.
- A phasor represents magnitude and phase at one frequency; use RMS magnitudes consistently in power calculations.

## R, L and C

- Resistor: $Z_R=R$; voltage and current are in phase.
- Inductor: $X_L=\omega L=2\pi fL$; current lags its voltage by 90° for an ideal inductor.
- Capacitor: $X_C=1/(\omega C)$; current leads its voltage by 90° for an ideal capacitor.
- Series impedance: $Z=R+j(X_L-X_C)$.
- Magnitude: $|Z|=\sqrt{R^2+(X_L-X_C)^2}$.
- Current magnitude: $I=V/|Z|$; phase angle $\phi=\tan^{-1}((X_L-X_C)/R)$.

## Series resonance and power

- Resonance: $X_L=X_C$; $f_0=1/(2\pi\sqrt{LC})$.
- At ideal series resonance: $Z=R$, current is maximum and power factor is unity.
- Real power: $P=VI\cos\phi$.
- Reactive power: $Q=VI\sin\phi$.
- Apparent power: $S=VI$; for sinusoidal conditions, $S^2=P^2+Q^2$.
- Power factor: $pf=P/S=\cos\phi$.

## Concept checks

1. If frequency rises, what happens to $X_L$? It rises.
2. If frequency rises, what happens to $X_C$? It falls.
3. If $X_L>X_C$, is the circuit inductive or capacitive? Inductive; current lags.
4. At series resonance, is current leading or lagging? Neither in the ideal model; voltage and current are in phase.
5. Does a capacitor consume average real power in the ideal model? No; it exchanges energy with the source.

## Exam traps

- Do not mix peak values and RMS values in one calculation.
- Keep the sign of $X_L-X_C$ when finding the phase angle.
- State whether power factor is leading or lagging, not just its magnitude.
- Use RMS voltage and current in standard AC power formulas.

## Revision routine

- [ ] Rewrite the formulae from memory and define every symbol.
- [ ] State the assumptions under which each formula is valid.
- [ ] Solve one numerical problem without looking at the worked examples.
- [ ] Explain the concept checks aloud and correct any uncertain answer.
