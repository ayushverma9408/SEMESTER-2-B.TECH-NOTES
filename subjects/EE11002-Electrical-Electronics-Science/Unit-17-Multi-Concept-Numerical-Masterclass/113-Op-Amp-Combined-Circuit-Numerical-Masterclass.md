# Lesson 113 — Op-Amp Combined Circuit Numerical Masterclass

## Problem 1 — Inverting amplifier

An ideal inverting amplifier has \(R_{in}=4\text{ k}\Omega\), \(R_f=20\text{ k}\Omega\), and input \(0.25\text{ V}\).

\[
A_v=-\frac{R_f}{R_{in}}=-5
\]
\[
V_o=-5(0.25)=-1.25\text{ V}
\]

The output is inverted.

## Problem 2 — Non-inverting amplifier

A non-inverting amplifier has \(R_g=2\text{ k}\Omega\) and \(R_f=18\text{ k}\Omega\).

\[
A_v=1+\frac{R_f}{R_g}=1+9=10
\]

For \(V_{in}=0.3\text{ V}\), ideal output is 3 V, provided the supply rails and output capability allow it.

## Problem 3 — Inverting summing amplifier

An ideal summing amplifier has feedback resistor \(R_f=10\text{ k}\Omega\), with \(V_1=0.2\text{ V}\) through \(R_1=10\text{ k}\Omega\), and \(V_2=0.5\text{ V}\) through \(R_2=5\text{ k}\Omega\).

\[
V_o=-R_f\left(\frac{V_1}{R_1}+\frac{V_2}{R_2}\right)
\]

\[
V_o=-10k\left(\frac{0.2}{10k}+\frac{0.5}{5k}\right)
=-(0.2+1.0)=-1.2\text{ V}
\]

## Problem 4 — Integrator response to constant input

For an ideal inverting integrator:

\[
V_o(t)=-\frac{1}{RC}\int V_{in}(t)\,dt+V_o(0)
\]

Let \(R=100\text{ k}\Omega\), \(C=10\,\mu\text{F}\), constant input \(V_{in}=0.2\text{ V}\), and initial output zero.

\[
RC=100\,000(10\times10^{-6})=1\text{ s}
\]

The output slope is \(-V_{in}/RC=-0.2\text{ V/s}\). After 2 s, ideal output is \(-0.4\text{ V}\).

## Real-circuit checks

- Verify supply rails before accepting the calculated output.
- Check input common-mode range and output swing in the datasheet for practical devices.
- Integrators may drift due to offset and bias currents; practical designs often add a feedback resistor.
- Differentiators can amplify high-frequency noise; practical bandwidth limiting is important.

## Practice

A difference-free ideal inverting amplifier uses \(R_{in}=2\text{ k}\Omega\), \(R_f=12\text{ k}\Omega\), and input 0.1 V. Find output.

**Answer:** gain −6; output −0.6 V, if not limited by the supply rails.