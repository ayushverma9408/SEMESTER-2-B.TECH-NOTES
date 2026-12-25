# Lesson 56 — BJT and MOSFET: Advanced Exam Practice

**Level:** Challenging · **Focus:** bias calculations, operating-region checks and device interpretation

## 1. BJT checklist

For a simple silicon NPN fixed-bias circuit in active mode:

\[
I_B=\frac{V_{CC}-V_{BE}}{R_B},\quad I_C\approx\beta I_B,\quad I_E=I_B+I_C
\]

Then check the assumed region using the collector-emitter voltage. If the predicted \(I_C\) would require an impossible negative or very small \(V_{CE}\), the transistor may be saturated and the active-mode estimate is invalid.

## 2. Worked problem A — Fixed-bias estimate (5 marks)

An NPN transistor has \(V_{CC}=12\) V, \(R_B=470\,k\Omega\), \(R_C=2\,k\Omega\), \(\beta=100\), and \(V_{BE}=0.7\) V. The emitter is grounded. Estimate the active-mode currents and verify the region.

\[
I_B=\frac{12-0.7}{470\,000}=24.04\,\mu\text{A}
\]

\[
I_C\approx100(24.04\,\mu\text{A})=2.404\text{ mA}
\]

\[
V_{CE}=12-I_CR_C=12-(0.002404)(2000)=7.19\text{ V}
\]

The collector-emitter voltage is comfortably above saturation voltage, so the active-mode assumption is consistent.

## 3. Worked problem B — MOSFET region check (5 marks)

For an enhancement NMOS, let \(V_{th}=2\) V, \(V_{GS}=5\) V and \(V_{DS}=1\) V. Determine the region using the long-channel ideal model.

Overdrive voltage:

\[
V_{OV}=V_{GS}-V_{th}=3\text{ V}
\]

Since \(V_{DS}<V_{OV}\), the device is in the triode (ohmic) region, not saturation.

For an enhancement NMOS, the ideal region conditions are:
- Cutoff: \(V_{GS}\le V_{th}\).
- Triode: \(V_{GS}>V_{th}\) and \(0\le V_{DS}<V_{GS}-V_{th}\).
- Saturation: \(V_{GS}>V_{th}\) and \(V_{DS}\ge V_{GS}-V_{th}\).

## 4. Worked problem C — MOSFET saturation current (5 marks)

An ideal long-channel NMOS has \(k_n=1\text{ mA/V}^2\), \(V_{th}=2\) V, \(V_{GS}=5\) V, and \(V_{DS}=4\) V. Use \(I_D=\frac12k_n(V_{GS}-V_{th})^2\) in saturation.

\[
V_{OV}=3\text{ V},\quad V_{DS}=4\text{ V}\ge3\text{ V}
\]

\[
I_D=\frac12(1)(3^2)=4.5\text{ mA}
\]

This uses the stated convention for \(k_n\); some textbooks define the device parameter without the one-half factor, so always follow the formula convention given.

## 5. Exam practice

**Q1 (2 marks).** If \(\beta=80\) and \(I_B=25\,\mu\text{A}\), estimate active-mode \(I_C\).  
**Answer:** \(2\) mA.

**Q2 (5 marks).** An NMOS has \(V_{th}=1.5\) V, \(V_{GS}=4.5\) V and \(V_{DS}=4\) V. Identify its ideal region.  
**Answer:** \(V_{OV}=3\) V and \(V_{DS}\ge V_{OV}\), so saturation.

**Q3 (5 marks).** Why is a BJT base current required in the common-emitter active region, while a MOSFET gate ideally draws negligible DC current?  
**Answer:** A BJT is a bipolar device whose base-emitter junction is forward biased; a MOSFET gate is insulated by an oxide layer, so its ideal steady-state DC gate current is approximately zero.

## Common traps

- Applying \(I_C=\beta I_B\) without checking saturation.
- Confusing \(V_{DS}<V_{OV}\) with saturation; it is triode.
- Mixing MOSFET parameter conventions that differ by a factor of two.
