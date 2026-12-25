# Lesson 112 — BJT Bias Point and MOSFET Region Analysis Masterclass

## Problem 1 — BJT collector current and operating point

A silicon NPN transistor has \(V_{CC}=10\text{ V}\), \(R_C=2\text{ k}\Omega\), base current \(I_B=30\,\mu\text{A}\), and \(\beta=80\). Assume \(V_{BE}=0.7\text{ V}\).

\[
I_C=\beta I_B=80(30\,\mu\text{A})=2.4\text{ mA}
\]
\[
V_{CE}=V_{CC}-I_CR_C
=10-(2.4\text{ mA})(2\text{ k}\Omega)
=5.2\text{ V}
\]

The result is compatible with the forward-active approximation because the collector-emitter voltage remains well above the small saturation voltage.

## Problem 2 — Saturation consistency check

For the same supply and collector resistor, the maximum collector current under an approximate \(V_{CE(sat)}=0.2\text{ V}\) model is:

\[
I_{C(sat)}\approx\frac{10-0.2}{2000}=4.9\text{ mA}
\]

If an active-region calculation predicts 7 mA, that prediction cannot be sustained by the collector circuit. The transistor is saturated; do not report 7 mA as the actual collector current.

## Problem 3 — NMOS region

An enhancement NMOS has \(V_{TH}=1.5\text{ V}\), \(V_{GS}=4.5\text{ V}\), and \(V_{DS}=1\text{ V}\).

\[
V_{OV}=V_{GS}-V_{TH}=3\text{ V}
\]

Since \(V_{GS}>V_{TH}\) and \(V_{DS}<V_{OV}\), it operates in the triode/linear region under the long-channel model.

If \(V_{DS}=4\text{ V}\), then \(V_{DS}\geq V_{OV}\), so it operates in saturation.

## Formula and interpretation check

- BJT active region: \(I_C\approx\beta I_B\), subject to operating-point consistency.
- BJT saturation: collector current is limited by the external circuit.
- NMOS cutoff: \(V_{GS}\leq V_{TH}\).
- NMOS triode: \(V_{GS}>V_{TH}\) and \(V_{DS}<V_{GS}-V_{TH}\).
- NMOS saturation: \(V_{GS}>V_{TH}\) and \(V_{DS}\geq V_{GS}-V_{TH}\).

## Practice

An NPN transistor has \(\beta=50\), \(I_B=40\,\mu\text{A}\), \(V_{CC}=12\text{ V}\), and \(R_C=1\text{ k}\Omega\). Find the active-region estimate of \(I_C\) and \(V_{CE}\), then check consistency.

**Answer:** \(I_C=2\text{ mA}\), \(V_{CE}=10\text{ V}\); active-region estimate is consistent in the simplified model.