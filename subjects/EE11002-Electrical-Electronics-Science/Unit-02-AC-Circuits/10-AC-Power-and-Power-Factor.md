# Lesson 10 — AC Power and Power Factor

## 1. Why is AC power different from DC power?

In a DC resistive circuit, power is simply:

$$P=VI=I^2R=\frac{V^2}{R}$$

In AC circuits, voltage and current may have a phase difference. Therefore, their instantaneous product changes with time, and we distinguish real, reactive and apparent power.

Unless stated otherwise, $V$ and $I$ in this lesson mean RMS values.

## 2. Instantaneous power

Instantaneous power is the product of instantaneous voltage and current:

$$p(t)=v(t)i(t)$$

Suppose:

$$v(t)=V_m\sin\omega t$$

$$i(t)=I_m\sin(\omega t-\phi)$$

Here, current lags voltage by $\phi$. Using a trigonometric identity, the average power over one complete cycle becomes:

$$P=VI\cos\phi$$

where $V=V_m/\sqrt2$ and $I=I_m/\sqrt2$.

The angle $\phi$ is the phase difference between supply voltage and current.

## 3. Real (active) power

Real power is the average power actually converted into useful work, heat, light or other energy forms.

$$\boxed{P=VI\cos\phi}$$

Unit: watt (W).

For a pure resistor, $\phi=0^\circ$ and $\cos\phi=1$:

$$P=VI=I^2R$$

For ideal pure inductors and capacitors, average real power over a complete cycle is zero. They store and return energy rather than consume it ideally.

## 4. Reactive power

Reactive power represents the alternating energy exchange between the source and ideal reactive elements (inductors and capacitors).

$$\boxed{Q=VI\sin\phi}$$

Unit: volt-ampere reactive (var).

- Inductive loads are conventionally assigned positive reactive power.
- Capacitive loads are conventionally assigned negative reactive power.

Reactive power is not the same as real power; it does not represent net energy converted into useful work over a complete ideal cycle.

## 5. Apparent power

Apparent power is the product of RMS voltage and RMS current:

$$\boxed{S=VI}$$

Unit: volt-ampere (VA).

The power triangle relates the three quantities:

$$S^2=P^2+Q^2$$

Also:

$$P=S\cos\phi,\qquad Q=S\sin\phi$$

## 6. Power factor

Power factor is the ratio of real power to apparent power:

$$\boxed{\text{PF}=\frac{P}{S}=\cos\phi}$$

For a sinusoidal voltage and current:
- Unity power factor: $\phi=0^\circ$.
- Lagging power factor: current lags voltage (typically inductive load).
- Leading power factor: current leads voltage (typically capacitive load).

Power factor has no unit and its magnitude lies between 0 and 1 for the usual sinusoidal passive-load case.

A low power factor means more RMS current is required to deliver the same real power at a fixed voltage.

## 7. Power triangle

For a lagging load, draw:
- $P$ horizontally to the right.
- $Q$ vertically upward.
- $S$ as the hypotenuse.
- $\phi$ between $P$ and $S$.

For a leading load under the usual sign convention, reactive power is negative and the triangle's vertical component points downward.

$$\tan\phi=\frac{Q}{P}$$

### Example 1 — Calculate AC power

A load takes 10 A from a 230 V RMS supply at power factor 0.8 lagging. Find real, apparent and reactive power.

Apparent power:

$$S=VI=230(10)=2300\text{ VA}$$

Real power:

$$P=VI\cos\phi=2300(0.8)=1840\text{ W}$$

Since $\cos\phi=0.8$, $\sin\phi=0.6$:

$$Q=VI\sin\phi=2300(0.6)=1380\text{ var}$$

**Answer:** $P=1840$ W, $S=2300$ VA, $Q=1380$ var (lagging).

Check:

$$\sqrt{P^2+Q^2}=\sqrt{1840^2+1380^2}=2300\text{ VA}$$

## 8. Power in pure R, L and C

| Element | Phase angle | Power factor | Average real power |
|---|---:|---:|---:|
| Ideal resistor | $0^\circ$ | 1 | $VI$ |
| Ideal inductor | $+90^\circ$ (current lags) | 0 lagging | 0 |
| Ideal capacitor | $-90^\circ$ (current leads) | 0 leading | 0 |

Real components may have losses, so practical inductors and capacitors need not have zero real power.

## 9. Power factor improvement — concept

Many industrial loads are inductive and draw lagging current. A capacitor bank connected appropriately can supply leading reactive power and reduce the net reactive power drawn from the source.

The intended result is:
- Power factor closer to unity.
- Lower supply current for the same real power and voltage.
- Reduced current-related losses in supply conductors.

Power factor correction does not create additional real power; it reduces the reactive component of the supply demand.

## 10. Power factor correction numerical

A single-phase load takes 10 kW at 0.8 lagging power factor. Find its reactive power.

Given:

$$P=10\text{ kW},\qquad \cos\phi=0.8$$

$$\sin\phi=0.6,\qquad \tan\phi=\frac{0.6}{0.8}=0.75$$

Then:

$$Q=P\tan\phi=10(0.75)$$

$$\boxed{Q=7.5\text{ kVAr}}$$

If the load is corrected to unity power factor, the ideal net reactive power drawn from the supply becomes zero. The load's real power remains 10 kW.

## 11. Practice questions

1. Define real, reactive and apparent power, including their units.
2. A load takes 5 A from a 200 V supply at unity power factor. Find real and apparent power.
3. A 230 V load draws 4 A at 0.6 lagging power factor. Find $P$, $S$ and $Q$.
4. What is the power factor of an ideal inductor?
5. What does a leading power factor indicate?
6. A load consumes 6 kW at 0.8 lagging power factor. Find its reactive power.
7. Why can improving power factor reduce current drawn from the supply for the same real power?

## 12. Answers

1. Real power: average energy conversion rate, W. Reactive power: energy exchange associated with reactance, var. Apparent power: RMS voltage-current product, VA.
2. $S=VI=1000$ VA; at unity PF, $P=1000$ W.
3. $S=230(4)=920$ VA; $P=920(0.6)=552$ W. Since $\sin\phi=0.8$, $Q=920(0.8)=736$ var lagging.
4. Zero lagging power factor (ideal case).
5. Current leads voltage; the net load behaviour is capacitive under the usual convention.
6. $\sin\phi=0.6$, $\tan\phi=0.6/0.8=0.75$; $Q=P\tan\phi=6(0.75)=4.5$ kVAr.
7. For fixed real power and voltage, $I=P/(V\cos\phi)$; increasing power factor reduces the required current.

## 13. Quick revision

$$P=VI\cos\phi\quad\text{(W)}$$

$$Q=VI\sin\phi\quad\text{(var)}$$

$$S=VI\quad\text{(VA)}$$

$$S^2=P^2+Q^2,\qquad \text{PF}=\cos\phi$$

- Lagging current: inductive behaviour.
- Leading current: capacitive behaviour.
- Unity power factor: voltage and current are in phase.

**Next:** Balanced three-phase star and delta connections, including line and phase relationships.
