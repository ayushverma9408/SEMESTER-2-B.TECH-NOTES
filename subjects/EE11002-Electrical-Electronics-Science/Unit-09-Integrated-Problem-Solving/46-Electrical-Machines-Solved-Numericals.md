# Lesson 46 — Electrical Machines: Solved Numericals

## 1. DC machine

Generated or back EMF magnitude:

\[
E=\frac{P\Phi ZN}{60A}
\]

Here \(P\) is number of poles, \(\Phi\) flux per pole in weber, \(Z\) total armature conductors, \(N\) speed in rpm and \(A\) parallel paths.

## Example 1 — DC generator EMF

A 4-pole wave-wound generator has \(\Phi=0.02\ Wb\), \(Z=400\), and \(N=900\ rpm\). For wave winding, \(A=2\).

\[
E=\frac{4(0.02)(400)(900)}{60(2)}=240\ V
\]

## 2. Transformer

For sinusoidal flux:

\[
E=4.44fN\Phi_m
\]

Ideal transformer ratios:

\[
\frac{V_1}{V_2}=\frac{N_1}{N_2},\qquad
\frac{I_1}{I_2}=\frac{N_2}{N_1}
\]

## Example 2 — Turns ratio

A transformer has 1000 primary turns and 200 secondary turns. If primary voltage is 230 V:

\[
V_2=230\frac{200}{1000}=46\ V
\]

For an ideal transformer, a step-down voltage ratio means a step-up current ratio.

## Example 3 — Transformer efficiency

Output is 900 W and total losses are 100 W.

\[
\eta=\frac{P_{out}}{P_{out}+P_{loss}}\times100
=\frac{900}{1000}\times100=90\%
\]

## 3. Induction motor

\[
N_s=\frac{120f}{P},\qquad s=\frac{N_s-N_r}{N_s}
\]

Rotor frequency \(f_r=sf\).

## Example 4 — Slip

A 4-pole, 50 Hz motor runs at 1440 rpm.

\[
N_s=120(50)/4=1500\ rpm
\]

\[
s=(1500-1440)/1500=0.04=4\%
\]

\[
f_r=0.04(50)=2\ Hz
\]

## Practice

1. Find synchronous speed for 6 poles at 50 Hz. **Answer:** 1000 rpm.
2. Find slip if \(N_s=1000\) rpm and \(N_r=960\) rpm. **Answer:** 4%.
3. A 1:5 ideal turns ratio (primary:secondary) is supplied with 20 V. Find secondary voltage. **Answer:** 100 V.
4. What happens to transformer frequency from primary to secondary? **Answer:** It remains the same.
5. State the unit of flux per pole. **Answer:** Weber.

## Numerical discipline

Use consistent SI units. Identify winding type before selecting \(A\) in the DC EMF equation. For motor slip, use synchronous speed in the denominator.