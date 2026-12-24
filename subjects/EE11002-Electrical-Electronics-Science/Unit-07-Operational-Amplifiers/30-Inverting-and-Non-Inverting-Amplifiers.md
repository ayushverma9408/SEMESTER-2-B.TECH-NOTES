# Lesson 30 — Inverting and Non-Inverting Op-Amp Amplifiers

## 1. Inverting amplifier

The input signal is applied through resistor $R_1$ to the inverting terminal. The non-inverting terminal is grounded, and feedback resistor $R_f$ connects output to the inverting terminal.

For an ideal op-amp with negative feedback:
- $V_-\approx V_+=0$ (virtual ground).
- No current enters the input terminal.
- Current through $R_1$ therefore flows through $R_f$.

Using KCL:

$$\frac{V_{in}}{R_1}=\frac{-V_o}{R_f}$$

Hence:

$$\boxed{A_v=\frac{V_o}{V_{in}}=-\frac{R_f}{R_1}}$$

The minus sign means the output is inverted (180° phase reversal for a sinusoidal signal in the ideal midband model).

### Example

If $R_1=10$ kΩ and $R_f=100$ kΩ:

$$A_v=-\frac{100}{10}=-10$$

For $V_{in}=0.2$ V:

$$V_o=-10(0.2)=-2\text{ V}$$

This assumes the output can swing to −2 V without saturation.

## 2. Non-inverting amplifier

The input signal is applied to the non-inverting terminal. A feedback divider connects output to the inverting terminal.

The ideal closed-loop gain is:

$$\boxed{A_v=1+\frac{R_f}{R_1}}$$

The output is in phase with the input.

### Example

If $R_f=90$ kΩ and $R_1=10$ kΩ:

$$A_v=1+\frac{90}{10}=10$$

For $V_{in}=0.3$ V:

$$V_o=10(0.3)=3\text{ V}$$

Again, this assumes the op-amp has sufficient supply voltage and output swing.

## 3. Comparison

| Feature | Inverting | Non-inverting |
|---|---|---|
| Input terminal | Inverting, through resistor | Non-inverting |
| Gain | $-R_f/R_1$ | $1+R_f/R_1$ |
| Phase | Inverted | Same phase |
| Input resistance | Approximately $R_1$ in ideal circuit | Very high in ideal model |
| Minimum gain magnitude | Can be below, equal to or above 1 | At least 1 |

## 4. Unity-gain buffer

A non-inverting amplifier with output directly connected to the inverting input has:

$$A_v=1$$

It is called a voltage follower or buffer. It provides high input resistance and low output resistance in the ideal model.

## 5. Problem-solving checklist

1. Identify the feedback path and confirm negative feedback.
2. Apply $V_+\approx V_-$.
3. Set ideal input currents to zero.
4. Use KCL at the inverting node.
5. Check output against supply limits.

## 6. Practice questions

1. Find inverting gain for $R_f=47$ kΩ and $R_1=4.7$ kΩ. **Answer:** −10.
2. Find non-inverting gain for $R_f=30$ kΩ and $R_1=10$ kΩ. **Answer:** 4.
3. If an inverting amplifier has gain −5 and input 0.4 V, find output. **Answer:** −2 V.
4. Which amplifier preserves signal phase? **Answer:** Non-inverting.
5. What is the gain of a voltage follower? **Answer:** 1.
6. Why must output swing be checked? **Answer:** A real op-amp cannot produce voltage beyond its allowed output range.

**Quick revision:** Inverting: $-R_f/R_1$; non-inverting: $1+R_f/R_1$; follower: unity gain.