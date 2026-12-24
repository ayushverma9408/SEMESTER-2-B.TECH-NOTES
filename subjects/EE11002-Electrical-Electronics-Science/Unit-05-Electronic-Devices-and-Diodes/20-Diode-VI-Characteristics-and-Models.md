# Lesson 20 — Diode V-I Characteristics and Models

## 1. What is the V-I characteristic?

The volt-ampere (V-I) characteristic describes how diode current changes with the voltage across it. The horizontal axis is diode voltage $V_D$; the vertical axis is diode current $I_D$.

## 2. Forward characteristic

At small forward voltage, current is small. As voltage rises through the knee region, current increases rapidly.

A commonly used simplified model for silicon is:

$$V_D\approx0.7\text{ V when forward conducting}$$

For germanium, a common approximate value is 0.3 V. Actual forward voltage depends on current, temperature and device construction.

## 3. Reverse characteristic

In reverse bias, a small leakage current flows. If reverse voltage reaches the breakdown region, current can rise sharply. A normal diode can be damaged if breakdown current is not limited. Zener diodes are designed to operate in a specified reverse-breakdown region with suitable current limiting.

## 4. Three circuit models

### Ideal diode model

- Forward biased: short circuit, $V_D=0$.
- Reverse biased: open circuit, $I_D=0$.

This model is useful for quick first-pass circuit analysis.

### Constant-voltage-drop model

When forward conducting, use an approximate fixed drop:

$$V_D\approx0.7\text{ V for silicon}$$

When reverse biased, treat it as open circuit (before breakdown).

### Piecewise-linear model

This model includes a threshold voltage and a small forward resistance:

$$V_D=V_\gamma+I_Dr_d$$

Here $V_\gamma$ is the approximate threshold and $r_d$ is the model's forward resistance.

## 5. Solving a simple diode circuit

A 5 V DC source feeds a silicon diode and a 1 kΩ resistor in series. Assume the diode is forward conducting with a 0.7 V drop.

Using KVL:

$$5-0.7-I_DR=0$$

$$I_D=\frac{5-0.7}{1000}=0.0043\text{ A}=4.3\text{ mA}$$

Check the assumption: the calculated current is positive in the assumed forward direction, so the conducting model is consistent.

## 6. Static and dynamic resistance

At a selected operating point, static (DC) resistance is:

$$R_{DC}=\frac{V_D}{I_D}$$

Small-signal or dynamic resistance is the local slope ratio:

$$r_d=\frac{\Delta V_D}{\Delta I_D}$$

They are not generally equal because the diode characteristic is nonlinear.

## 7. Temperature effect

For a silicon diode at a fixed forward current, forward voltage generally decreases as junction temperature rises. Reverse leakage current generally increases with temperature. Exact changes depend on the device and operating point.

## 8. Problem-solving method

1. Assume a diode state (ON or OFF).
2. Replace it with the chosen model.
3. Solve using KVL/KCL.
4. Check whether the calculated current and voltage agree with the assumed state.
5. If inconsistent, revise the state and solve again.

## 9. Practice questions

1. What does a diode V-I curve show? **Answer:** Current as a function of voltage.
2. In the ideal ON model, what is diode voltage? **Answer:** Zero.
3. A 10 V source, 0.7 V diode and 2 kΩ series resistor: find current. **Answer:** $(10-0.7)/2000=4.65$ mA.
4. Define static resistance. **Answer:** $V_D/I_D$ at an operating point.
5. Define dynamic resistance. **Answer:** Local change in voltage divided by change in current.
6. Why must reverse breakdown current be limited? **Answer:** Excessive current can overheat and damage an ordinary diode.

**Quick revision:** Ideal ON = short; ideal OFF = open; silicon constant-drop model ≈ 0.7 V; always verify the assumed diode state.