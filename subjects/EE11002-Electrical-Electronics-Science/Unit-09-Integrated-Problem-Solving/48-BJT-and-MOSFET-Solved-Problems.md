# Lesson 48 — BJT and MOSFET: Solved Problems

## 1. BJT current relations

\[
I_E=I_C+I_B,\qquad \beta=\frac{I_C}{I_B}
\]

In active mode, a useful approximation is \(I_C\approx\beta I_B\). This relation must not be used as though the transistor remains active after it reaches saturation.

## Example 1 — Collector current

A transistor has \(\beta=100\) and base current \(I_B=20\ \mu A\).

\[
I_C\approx100(20\ \mu A)=2\ mA
\]

\[
I_E\approx2.02\ mA
\]

## Example 2 — Simple collector resistor

An NPN transistor has a 10 V supply, \(R_C=2\ k\Omega\), and the active-region estimate \(I_C=2\ mA\). Assuming emitter grounded:

\[
V_{RC}=I_CR_C=4\ V,\qquad V_{CE}=10-4=6\ V
\]

Check that this operating point is consistent with active mode; if the calculated \(V_{CE}\) were too small, the active-mode assumption would need reconsideration.

## 2. MOSFET regions

For an enhancement n-channel MOSFET:

- Cutoff: \(V_{GS}<V_{th}\), channel is off.
- Triode/ohmic: \(V_{GS}>V_{th}\) and \(V_{DS}<V_{GS}-V_{th}\).
- Saturation: \(V_{GS}>V_{th}\) and \(V_{DS}\ge V_{GS}-V_{th}\).

The saturation boundary is \(V_{DS}=V_{GS}-V_{th}\).

## Example 3 — Region identification

Let \(V_{th}=2\ V\), \(V_{GS}=5\ V\). The overdrive is \(V_{GS}-V_{th}=3\ V\).

- If \(V_{DS}=1\ V\), the device is in triode.
- If \(V_{DS}=4\ V\), it is in saturation.

## 3. Practice

1. If \(\beta=50\) and \(I_B=40\ \mu A\), estimate active-mode \(I_C\). **Answer:** 2 mA.
2. If \(I_C=3\) mA and \(I_B=30\ \mu A\), find \(\beta\). **Answer:** 100.
3. If \(V_{GS}<V_{th}\), which region? **Answer:** Cutoff.
4. What is MOSFET overdrive voltage? **Answer:** \(V_{GS}-V_{th}\) for the stated enhancement n-channel convention.
5. Can BJT active-mode gain equation be used after saturation? **Answer:** No.

## Common errors

Keep μA and mA conversions explicit. Check the transistor region after solving a bias circuit. MOSFET region inequalities depend on device type and voltage convention; these notes use enhancement n-channel MOSFETs.