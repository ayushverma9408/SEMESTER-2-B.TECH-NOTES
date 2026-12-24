# Lesson 09 — Series RL, RC and RLC Circuits

## 1. The key idea

In a series AC circuit, the same current flows through every element. The supply voltage is the **phasor sum** of the individual voltage drops.

We use RMS phasors unless stated otherwise.

For a series circuit:

$$\mathbf V=\mathbf V_R+\mathbf V_L+\mathbf V_C$$

The resistor voltage is in phase with current, the inductor voltage leads current by $90^\circ$, and capacitor voltage lags current by $90^\circ$.

## 2. Series RL circuit

A resistor $R$ and inductor $L$ are connected in series.

Inductive reactance:

$$X_L=2\pi fL$$

Impedance:

$$Z=R+jX_L$$

Magnitude:

$$|Z|=\sqrt{R^2+X_L^2}$$

Phase angle:

$$\phi=\tan^{-1}\left(\frac{X_L}{R}\right)$$

Current:

$$I=\frac{V}{|Z|}$$

Since the circuit is inductive, current lags supply voltage by $\phi$.

### Voltage drops

$$V_R=IR,\qquad V_L=IX_L$$

The two voltage drops are perpendicular in the phasor diagram, so:

$$V=\sqrt{V_R^2+V_L^2}$$

### Example 1 — Series RL

A series RL circuit has $R=30\ \Omega$, $L=0.1$ H and supply $V=100$ V RMS at 50 Hz. Find current and phase angle.

First calculate reactance:

$$X_L=2\pi(50)(0.1)=31.42\ \Omega$$

Impedance magnitude:

$$|Z|=\sqrt{30^2+31.42^2}=43.45\ \Omega$$

Current:

$$I=\frac{100}{43.45}=2.30\text{ A}$$

Phase angle:

$$\phi=\tan^{-1}(31.42/30)\approx46.3^\circ$$

**Answer:** $I\approx2.30$ A; current lags voltage by approximately $46.3^\circ$.

## 3. Series RC circuit

A resistor $R$ and capacitor $C$ are connected in series.

Capacitive reactance:

$$X_C=\frac{1}{2\pi fC}$$

Impedance:

$$Z=R-jX_C$$

Magnitude:

$$|Z|=\sqrt{R^2+X_C^2}$$

The magnitude of phase angle is:

$$|\phi|=\tan^{-1}\left(\frac{X_C}{R}\right)$$

Current:

$$I=\frac{V}{|Z|}$$

The circuit is capacitive, so current leads supply voltage by $|\phi|$.

Voltage drops:

$$V_R=IR,\qquad V_C=IX_C$$

Supply voltage magnitude:

$$V=\sqrt{V_R^2+V_C^2}$$

### Example 2 — Series RC

A series RC circuit has $R=40\ \Omega$, $C=100\ \mu$F and supply $V=100$ V RMS at 50 Hz. Find current and phase angle.

Capacitive reactance:

$$X_C=\frac{1}{2\pi(50)(100\times10^{-6})}=31.83\ \Omega$$

Impedance magnitude:

$$|Z|=\sqrt{40^2+31.83^2}=51.11\ \Omega$$

Current:

$$I=\frac{100}{51.11}=1.96\text{ A}$$

Phase angle:

$$|\phi|=\tan^{-1}(31.83/40)\approx38.5^\circ$$

**Answer:** $I\approx1.96$ A; current leads voltage by approximately $38.5^\circ$.

## 4. Series RLC circuit

A resistor, inductor and capacitor are connected in series.

Net reactance:

$$X=X_L-X_C$$

Impedance:

$$Z=R+j(X_L-X_C)$$

Magnitude:

$$|Z|=\sqrt{R^2+(X_L-X_C)^2}$$

Current:

$$I=\frac{V}{|Z|}$$

Phase angle:

$$\phi=\tan^{-1}\left(\frac{X_L-X_C}{R}\right)$$

Interpret the sign:

- $X_L>X_C$: inductive; current lags voltage.
- $X_C>X_L$: capacitive; current leads voltage.
- $X_L=X_C$: resonance; current and voltage are in phase.

### Example 3 — Series RLC

A series RLC circuit has $R=20\ \Omega$, $X_L=50\ \Omega$ and $X_C=30\ \Omega$. Supply voltage is 100 V RMS. Find current and phase angle.

Net reactance:

$$X=50-30=20\ \Omega$$

Impedance magnitude:

$$|Z|=\sqrt{20^2+20^2}=28.28\ \Omega$$

Current:

$$I=\frac{100}{28.28}=3.54\text{ A}$$

Phase angle:

$$\phi=\tan^{-1}(20/20)=45^\circ$$

**Answer:** $I\approx3.54$ A; current lags voltage by $45^\circ$.

## 5. Series resonance

At resonance:

$$X_L=X_C$$

Thus:

$$2\pi f_rL=\frac{1}{2\pi f_rC}$$

Rearranging:

$$f_r=\frac{1}{2\pi\sqrt{LC}}$$

At series resonance:

- Net reactance is zero.
- Impedance is minimum and equals $R$.
- Current is maximum for a fixed supply voltage.
- Power factor is unity.
- Supply voltage and current are in phase.

The inductor and capacitor voltage drops are equal in magnitude and opposite in phase; they cancel in the phasor sum. Their individual voltages can still be substantial.

### Example 4 — Resonant frequency

For $L=0.1$ H and $C=100\ \mu$F:

$$f_r=\frac{1}{2\pi\sqrt{(0.1)(100\times10^{-6})}}$$

$$\boxed{f_r\approx50.33\text{ Hz}}$$

## 6. Comparison table

| Circuit | Impedance | Current relation |
|---|---|---|
| Series RL | $R+jX_L$ | Current lags |
| Series RC | $R-jX_C$ | Current leads |
| Series RLC, $X_L>X_C$ | $R+j(X_L-X_C)$ | Current lags |
| Series RLC, $X_C>X_L$ | $R-j(X_C-X_L)$ | Current leads |
| Series RLC at resonance | $R$ | In phase |

## 7. A reliable method for solving numericals

1. Write down the given $R$, $L$, $C$, frequency and supply RMS voltage.
2. Calculate $X_L=2\pi fL$ and/or $X_C=1/(2\pi fC)$.
3. Calculate net reactance.
4. Calculate impedance magnitude.
5. Calculate current using $I=V/|Z|$.
6. Calculate phase angle.
7. State clearly whether current leads or lags.
8. If asked, calculate individual voltage drops and verify their phasor sum.

## 8. Practice questions

1. A series RL circuit has $R=8\ \Omega$ and $X_L=6\ \Omega$. Find impedance magnitude and phase angle.
2. A series RC circuit has $R=12\ \Omega$ and $X_C=5\ \Omega$. Find impedance magnitude and current phase relation.
3. A series RLC circuit has $R=10\ \Omega$, $X_L=18\ \Omega$ and $X_C=6\ \Omega$. Find net reactance, impedance magnitude and phase angle.
4. A series RLC circuit has $L=0.2$ H and $C=50\ \mu$F. Find resonant frequency.
5. At series resonance, what happens to impedance, current and power factor?
6. A series RL circuit has $R=3\ \Omega$, $X_L=4\ \Omega$ and supply voltage 50 V RMS. Find current and phase angle.

## 9. Answers

1. $|Z|=\sqrt{8^2+6^2}=10\ \Omega$; $\phi=\tan^{-1}(6/8)=36.87^\circ$; current lags.
2. $|Z|=\sqrt{12^2+5^2}=13\ \Omega$; current leads by $\tan^{-1}(5/12)=22.62^\circ$.
3. $X=18-6=12\ \Omega$; $|Z|=\sqrt{10^2+12^2}=15.62\ \Omega$; $\phi=\tan^{-1}(12/10)=50.19^\circ$; current lags.
4. $f_r=1/[2\pi\sqrt{(0.2)(50\times10^{-6})}]\approx50.33$ Hz.
5. Impedance becomes $R$ (minimum), current is maximum for fixed voltage, and power factor is unity.
6. $|Z|=5\ \Omega$; $I=50/5=10$ A; $\phi=\tan^{-1}(4/3)=53.13^\circ$; current lags.

## 10. Quick revision

$$Z_{RL}=R+jX_L,\qquad Z_{RC}=R-jX_C$$

$$Z_{RLC}=R+j(X_L-X_C)$$

$$|Z|=\sqrt{R^2+(X_L-X_C)^2}$$

$$f_r=\frac{1}{2\pi\sqrt{LC}}$$

**Next:** Real, reactive and apparent power, and power factor in AC circuits.
