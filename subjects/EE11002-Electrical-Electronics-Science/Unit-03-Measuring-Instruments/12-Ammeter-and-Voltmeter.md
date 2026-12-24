# Lesson 12 — Ammeter and Voltmeter

## 1. Purpose

An ammeter measures electric current in amperes (A). A voltmeter measures potential difference in volts (V).

## 2. Ammeter

An ammeter is connected **in series** with the branch being measured, so the branch current passes through it.

- Ideal ammeter resistance: zero.
- Practical ammeter resistance: very low.
- Low resistance minimizes the voltage drop and disturbance introduced by the meter.

**Never connect an ordinary ammeter directly across a voltage source.** Its low resistance can cause excessive current and damage.

## 3. Voltmeter

A voltmeter is connected **in parallel** across the component.

- Ideal voltmeter resistance: infinite.
- Practical voltmeter resistance: very high.
- High resistance minimizes current drawn by the meter.

## 4. Comparison

| Property | Ammeter | Voltmeter |
|---|---|---|
| Measures | Current | Voltage |
| Connection | Series | Parallel |
| Ideal resistance | Zero | Infinite |
| Practical resistance | Very low | Very high |

## 5. Common instrument movements

### PMMC (permanent-magnet moving-coil)

A current-carrying coil experiences torque in a permanent magnetic field. Deflection is proportional to current, producing a uniform scale.

Advantages: sensitive, accurate and uniform scale. A basic PMMC instrument is used for DC; direct AC reverses torque each half-cycle, so average deflection is zero.

### Moving-iron (MI)

A soft-iron element moves in the magnetic field produced by a current-carrying coil. Deflecting torque is approximately proportional to $I^2$.

It can measure AC and DC. Its scale is generally non-uniform; hysteresis and frequency effects can cause errors.

## 6. Extending ammeter range

A low-resistance shunt is connected in parallel with the meter movement.

$$I_mR_m=(I-I_m)R_{sh}$$

$$\boxed{R_{sh}=\frac{I_mR_m}{I-I_m}}$$

Here $I_m$ is full-scale movement current, $R_m$ is movement resistance and $I$ is desired full-scale current.

### Example 1

A movement has $R_m=10\ \Omega$, $I_m=1$ mA. Find shunt for a 1 A range.

$$R_{sh}=\frac{0.001(10)}{1-0.001}=0.01001\ \Omega$$

## 7. Extending voltmeter range

A high resistance is connected in series with the meter movement.

$$V=I_m(R_m+R_s)$$

$$\boxed{R_s=\frac{V}{I_m}-R_m}$$

### Example 2

A movement has $R_m=100\ \Omega$, $I_m=1$ mA. Find series resistance for a 10 V range.

$$R_s=\frac{10}{0.001}-100=9900\ \Omega=9.9\text{ k}\Omega$$

## 8. Measurement practice

Select the correct range and instrument category, observe DC polarity, avoid parallax, use undamaged rated leads, and follow laboratory supervision. Never exceed an instrument's rating.

## 9. Practice and answers

1. Why is an ammeter in series? **Answer:** So the branch current passes through it.
2. Why is a voltmeter in parallel? **Answer:** It measures the potential difference across a component.
3. Why is voltmeter resistance high? **Answer:** To draw negligible current.
4. Which movement is suitable for AC and DC: basic PMMC or MI? **Answer:** MI.
5. Find shunt for $R_m=5\ \Omega$, $I_m=2$ mA, range 0.5 A. **Answer:** $R_{sh}=0.002(5)/(0.5-0.002)=0.02008\ \Omega$.
6. Find multiplier for $R_m=50\ \Omega$, $I_m=1$ mA, range 5 V. **Answer:** $R_s=5/0.001-50=4950\ \Omega$.

**Quick revision:** Ammeter—series, low resistance, shunt. Voltmeter—parallel, high resistance, series multiplier.