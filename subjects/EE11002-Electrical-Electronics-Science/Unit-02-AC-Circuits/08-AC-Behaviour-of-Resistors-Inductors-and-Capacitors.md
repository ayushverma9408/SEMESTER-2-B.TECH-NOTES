# Lesson 08 — AC Behaviour of Resistors, Inductors and Capacitors

## 1. The three basic circuit elements

In AC circuits, a resistor, inductor and capacitor respond differently to changing voltage and current.

| Element | Main property | AC opposition |
|---|---|---|
| Resistor ($R$) | Dissipates energy as heat | Resistance |
| Inductor ($L$) | Stores energy in magnetic field | Inductive reactance |
| Capacitor ($C$) | Stores energy in electric field | Capacitive reactance |

Reactance is measured in ohms ($\Omega$), just like resistance.

## 2. Pure resistor connected to AC

For a resistor:

$$v(t)=Ri(t)$$

If:

$$v(t)=V_m\sin\omega t$$

then:

$$i(t)=\frac{V_m}{R}\sin\omega t$$

Voltage and current reach zero and their peaks at the same instants. They are **in phase**.

Phasor relationship:

$$\mathbf V=R\mathbf I$$

For a pure resistor, impedance is:

$$Z_R=R\angle0^\circ$$

The current is not shifted in phase relative to voltage.

## 3. Pure inductor connected to AC

For an ideal inductor:

$$v(t)=L\frac{di(t)}{dt}$$

If the applied voltage is:

$$v(t)=V_m\sin\omega t$$

then integrating gives:

$$i(t)=\frac{V_m}{\omega L}\sin(\omega t-90^\circ)$$

Therefore, in a pure inductor, **current lags voltage by $90^\circ$**.

### Inductive reactance

$$X_L=\omega L=2\pi fL$$

where:
- $X_L$ = inductive reactance in ohms,
- $f$ = frequency in hertz,
- $L$ = inductance in henry.

As frequency increases, inductive reactance increases.

Ideal inductor impedance:

$$Z_L=jX_L=j\omega L=X_L\angle90^\circ$$

### Example 1

An ideal inductor of $0.2$ H is connected to a 50 Hz AC supply. Find its reactance.

$$X_L=2\pi fL$$

$$=2\pi(50)(0.2)$$

$$\boxed{X_L=62.83\ \Omega}$$

## 4. Pure capacitor connected to AC

For an ideal capacitor:

$$i(t)=C\frac{dv(t)}{dt}$$

If:

$$v(t)=V_m\sin\omega t$$

then:

$$i(t)=\omega CV_m\sin(\omega t+90^\circ)$$

Therefore, in a pure capacitor, **current leads voltage by $90^\circ$**.

### Capacitive reactance

$$X_C=\frac{1}{\omega C}=\frac{1}{2\pi fC}$$

where:
- $X_C$ = capacitive reactance in ohms,
- $C$ = capacitance in farad,
- $f$ = frequency in hertz.

As frequency increases, capacitive reactance decreases.

Ideal capacitor impedance:

$$Z_C=-jX_C=\frac{1}{j\omega C}=X_C\angle-90^\circ$$

### Example 2

A capacitor of $100\ \mu$F is connected to a 50 Hz AC supply. Find its reactance.

Convert capacitance:

$$C=100\times10^{-6}\text{ F}=0.0001\text{ F}$$

Then:

$$X_C=\frac{1}{2\pi(50)(0.0001)}$$

$$\boxed{X_C=31.83\ \Omega}$$

## 5. Phase relationships — remember this table

| Element | Phase relationship |
|---|---|
| Pure resistor | Voltage and current are in phase |
| Pure inductor | Current lags voltage by $90^\circ$ |
| Pure capacitor | Current leads voltage by $90^\circ$ |

Memory aid:
- **L:** current Lags.
- **C:** current Comes ahead (leads).
- **R:** Remains in phase.

## 6. Impedance

Impedance is the total opposition offered by a circuit to AC. It combines resistance and reactance.

$$Z=R+jX$$

For a series circuit, $X$ is the net reactance:

$$X=X_L-X_C$$

Magnitude:

$$|Z|=\sqrt{R^2+(X_L-X_C)^2}$$

Phase angle:

$$\phi=\tan^{-1}\left(\frac{X_L-X_C}{R}\right)$$

- If $X_L>X_C$, net behaviour is inductive and current lags.
- If $X_C>X_L$, net behaviour is capacitive and current leads.
- If $X_L=X_C$, the series circuit is at resonance (for a series RLC circuit).

## 7. Frequency effect

| Frequency increases | Result |
|---|---|
| $X_L=2\pi fL$ | Increases |
| $X_C=1/(2\pi fC)$ | Decreases |

This opposite frequency dependence is important in resonant circuits.

## 8. Practice questions

1. State the phase relationship in a pure resistor.
2. In a pure inductor, which quantity lags?
3. In a pure capacitor, which quantity leads?
4. Find $X_L$ for $L=0.1$ H and $f=50$ Hz.
5. Find $X_C$ for $C=50\ \mu$F and $f=50$ Hz.
6. What happens to inductive reactance if frequency doubles?
7. What happens to capacitive reactance if frequency doubles?
8. A series circuit has $R=6\ \Omega$, $X_L=10\ \Omega$, and $X_C=2\ \Omega$. Find net reactance and impedance magnitude.

## 9. Answers

1. Voltage and current are in phase.
2. Current lags voltage by $90^\circ$.
3. Current leads voltage by $90^\circ$.
4. $X_L=2\pi(50)(0.1)=31.42\ \Omega$.
5. $X_C=1/[2\pi(50)(50\times10^{-6})]=63.66\ \Omega$.
6. It doubles.
7. It becomes half.
8. $X=10-2=8\ \Omega$; $|Z|=\sqrt{6^2+8^2}=10\ \Omega$.

## 10. Quick revision

$$X_L=2\pi fL,\qquad X_C=\frac{1}{2\pi fC}$$

$$Z_R=R,\qquad Z_L=jX_L,\qquad Z_C=-jX_C$$

- R: in phase.
- L: current lags.
- C: current leads.

**Next:** Combine these elements in series RL, RC and RLC circuits.
