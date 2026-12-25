# Lesson 105 — Op-Amp Design and Non-Ideal Limitations

## 1. Design from the required gain

For an ideal non-inverting amplifier:

\[
A_v=1+\frac{R_f}{R_g}
\]

For an ideal inverting amplifier:

\[
A_v=-\frac{R_f}{R_{in}}
\]

The negative sign indicates a 180° phase reversal, not a negative resistance.

## 2. Worked case: non-inverting amplifier

Design for a voltage gain of 5. Choose \(R_g=10\text{ k}\Omega\).

\[
5=1+\frac{R_f}{10\text{ k}\Omega}
\]

\[
R_f=40\text{ k}\Omega
\]

If the input is 0.4 V, the ideal output is:

\[
V_o=5(0.4)=2.0\text{ V}
\]

This assumes the amplifier has adequate supply rails and the output is not loaded beyond its capability.

## 3. Worked case: inverting amplifier

Let \(R_{in}=10\text{ k}\Omega\) and \(R_f=47\text{ k}\Omega\).

\[
A_v=-\frac{47}{10}=-4.7
\]

For \(V_{in}=0.2\text{ V}\):

\[
V_o=-4.7(0.2)=-0.94\text{ V}
\]

The output is inverted and has magnitude 0.94 V.

## 4. Why a real op-amp may not match the ideal answer

| Non-ideality | Effect |
|---|---|
| Finite open-loop gain | Closed-loop gain differs slightly from the ideal expression |
| Limited bandwidth | Gain falls as signal frequency rises |
| Slew-rate limit | Fast output transitions become distorted |
| Input offset voltage | Small output error can exist even when ideal input difference is zero |
| Input bias current | Small voltage errors arise through input resistances |
| Limited output swing | Output cannot reach or exceed its supply rails |

An ideal op-amp has infinite open-loop gain, infinite input resistance and zero output resistance. These are modelling assumptions, not properties of a physical device.

## 5. Fault-finding logic

- If the output is stuck near a supply rail, check input polarity, feedback path and whether the input difference demands an impossible output.
- If a high-frequency waveform is distorted, consider bandwidth and slew rate.
- If the gain is wrong, verify which resistor is \(R_f\) and which is the input/ground resistor.
- If the output clips, reduce the requested amplitude or check the available supply/output swing in the model.

## 6. Practice

An inverting amplifier has \(R_{in}=5\text{ k}\Omega\), \(R_f=25\text{ k}\Omega\), and input \(0.3\text{ V}\). Find gain and ideal output.

\[
A_v=-25/5=-5,\qquad V_o=-5(0.3)=-1.5\text{ V}
\]

**Answer:** gain −5 and output −1.5 V, provided the supply rails permit it.

**Exam takeaway:** Always calculate the ideal output first, then state whether saturation, bandwidth or slew rate could invalidate that result in a real circuit.