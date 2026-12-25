# Lesson 57 — Operational Amplifiers: Advanced Exam Practice

**Level:** Challenging · **Focus:** multi-stage gains, summing/difference circuits and time-domain response

## 1. Ideal op-amp rules (with negative feedback)

- Input currents are approximately zero.
- The two input-terminal voltages are approximately equal: \(V_+\approx V_-\).
- These are analysis rules, not universal properties of every open-loop or saturated circuit.

## 2. Worked problem A — Cascaded amplifier stages (5 marks)

An inverting amplifier has \(R_{in}=10\,k\Omega\), \(R_f=40\,k\Omega\). Its output feeds a non-inverting amplifier with \(R_g=10\,k\Omega\) and \(R_f=30\,k\Omega\). Find overall gain.

First-stage gain:

\[
A_1=-\frac{40}{10}=-4
\]

Second-stage gain:

\[
A_2=1+\frac{30}{10}=4
\]

Overall gain:

\[
A=A_1A_2=-16
\]

For an input of \(0.2\) V, ideal output is \(-3.2\) V, provided the supply rails permit it.

## 3. Worked problem B — Weighted summing amplifier (5 marks)

An inverting summer has \(R_f=20\,k\Omega\), with inputs \(V_1=0.5\) V through \(10\,k\Omega\) and \(V_2=1\) V through \(20\,k\Omega\).

\[
V_o=-R_f\left(\frac{V_1}{R_1}+\frac{V_2}{R_2}\right)
\]

\[
V_o=-20k\left(\frac{0.5}{10k}+\frac{1}{20k}\right)=-2.0\text{ V}
\]

The output is the negative weighted sum, not simply the negative arithmetic sum unless the input resistors are equal.

## 4. Worked problem C — Integrator response (5 marks)

An ideal inverting integrator has \(R=100\,k\Omega\), \(C=1\,\mu\text{F}\), and a constant input \(V_{in}=0.5\) V. If the initial output is zero, find output after \(0.2\) s.

\[
V_o(t)=-\frac{1}{RC}\int_0^t V_{in}\,dt
\]

\[
RC=(100\,000)(10^{-6})=0.1\text{ s}
\]

\[
V_o(0.2)=-\frac{0.5(0.2)}{0.1}=-1.0\text{ V}
\]

This ideal result assumes no saturation and no practical bias/leakage limitations.

## 5. Exam practice

**Q1 (2 marks).** Find gain of a non-inverting amplifier with \(R_f=90\,k\Omega\), \(R_g=10\,k\Omega\).  
**Answer:** \(1+90/10=10\).

**Q2 (5 marks).** An inverting differentiator has \(R_f=100\,k\Omega\), \(C=0.01\,\mu\text{F}\), and input ramp slope \(dV_{in}/dt=2\) V/s. Find output.  
**Answer:** \(V_o=-R_fC(dV_{in}/dt)=-(100000)(10^{-8})(2)=-0.002\) V = \(-2\) mV.

**Q3 (5 marks).** Why can the calculated ideal output differ from a laboratory output?  
**Answer:** Finite supply rails, non-ideal gain/bandwidth, input offset/bias currents, slew-rate limits and component tolerances.

## Common traps

- Forgetting the negative sign of inverting configurations.
- Adding gains instead of multiplying gains in cascaded stages.
- Applying virtual short without negative feedback and linear operation.
- Forgetting the initial condition in an integrator.
