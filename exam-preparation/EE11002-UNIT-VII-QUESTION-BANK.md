# EE11002 Unit VII — Operational Amplifiers Question Bank

**Scope:** NIT Silchar EE11002 Unit VII, aligned with Lessons 28–32.  
**Provenance:** Original practice material; not verified PYQs or claimed textbook exercise reproductions.

## 1. Syllabus and lesson checklist

- [x] Ideal op-amp assumptions and differential operation.
- [x] Open-loop gain and transfer characteristics; saturation and comparator action.
- [x] Negative feedback, virtual short and virtual ground.
- [x] Inverting and non-inverting amplifiers; voltage follower.
- [x] Summing and difference amplifiers.
- [x] Integrator and differentiator circuits.
- [x] Practical limitations: output swing, finite bandwidth, slew rate, offsets and noise.

## 2. Formula sheet

### Ideal op-amp and feedback

\[
V_o=A_{OL}(V_+-V_-),\qquad I_+=I_-=0
\]

For linear operation with negative feedback:

\[
V_+\approx V_-
\]

Virtual short means equal input voltages approximately, not a physical connection. Virtual ground is a node held near 0 V by feedback, not directly wired to ground.

### Closed-loop amplifier circuits

Inverting:

\[
A_v=\frac{V_o}{V_{in}}=-\frac{R_f}{R_1}
\]

Non-inverting:

\[
A_v=1+\frac{R_f}{R_1}
\]

Voltage follower:

\[
A_v=1
\]

Inverting summing amplifier:

\[
V_o=-R_f\left(\frac{V_1}{R_1}+\frac{V_2}{R_2}+\cdots+\frac{V_n}{R_n}\right)
\]

Matched difference amplifier, with the input convention in Lesson 31:

\[
\frac{R_2}{R_1}=\frac{R_4}{R_3},\qquad
V_o=\frac{R_2}{R_1}(V_2-V_1)
\]

### Integrator and differentiator

Ideal inverting integrator:

\[
V_o(t)=-\frac{1}{RC}\int_{t_0}^{t}V_{in}(\tau)\,d\tau+V_o(t_0)
\]

Ideal inverting differentiator:

\[
V_o=-RC\frac{dV_{in}}{dt}
\]

Remember: \(RC\) has units of seconds. Check initial conditions for integration and convert time units before differentiation calculations.

## 3. Worked examples

### Example 1 — Open-loop output

An op-amp has \(A_{OL}=80,000\) and differential input \(V_d=15\,\mu V\).

\[
V_o=A_{OL}V_d=80,000(15\times10^{-6})=1.2\,V
\]

This is the ideal linear estimate. The actual output must remain within the device's available output swing.

### Example 2 — Inverting amplifier

Given \(R_1=5\,k\Omega\), \(R_f=50\,k\Omega\), and \(V_{in}=0.15\,V\):

\[
A_v=-\frac{50}{5}=-10,\qquad V_o=-1.5\,V
\]

The output is inverted and has ten times the input magnitude, assuming no saturation.

### Example 3 — Non-inverting amplifier

Given \(R_f=36\,k\Omega\), \(R_1=4\,k\Omega\), and \(V_{in}=0.25\,V\):

\[
A_v=1+\frac{36}{4}=10,\qquad V_o=2.5\,V
\]

The output is in phase with the input.

### Example 4 — Summing amplifier

An inverting summer has \(R_f=20\,k\Omega\), \(R_1=10\,k\Omega\), \(R_2=20\,k\Omega\), \(V_1=1\,V\), and \(V_2=2\,V\).

\[
V_o=-20k\left(\frac{1}{10k}+\frac{2}{20k}\right)=-4\,V
\]

### Example 5 — Difference amplifier

A matched difference amplifier has resistor ratio \(R_2/R_1=3\), with \(V_2=1.4\,V\) and \(V_1=0.9\,V\).

\[
V_o=3(1.4-0.9)=1.5\,V
\]

### Example 6 — Integrator

An ideal integrator has \(R=200\,k\Omega\), \(C=0.05\,\mu F\), constant input \(0.5\,V\), and zero initial output.

\[
RC=200,000(0.05\times10^{-6})=0.01\,s
\]
\[
\frac{dV_o}{dt}=-\frac{0.5}{0.01}=-50\,V/s
\]

After 4 ms, \(V_o=-50(0.004)=-0.2\,V\).

### Example 7 — Differentiator

An ideal differentiator has \(R=20\,k\Omega\), \(C=0.005\,\mu F\), and input ramp slope \(3\,V/ms\).

\[
RC=20,000(0.005\times10^{-6})=10^{-4}\,s
\]
\[
3\,V/ms=3000\,V/s
\]
\[
V_o=-10^{-4}(3000)=-0.3\,V
\]

### Example 8 — Output saturation check

An inverting amplifier has gain \(-20\) and input \(0.4\,V\). Its calculated output is \(-8\,V\). If the available negative output swing is only \(-6\,V\), the linear calculation cannot be achieved: the output clips near the negative swing limit. The gain formula assumes linear operation.

## 4. Original practice questions

### A. Concepts and short answers

1. Define an operational amplifier and state what quantity it amplifies.
2. Write the open-loop output equation using differential input voltage.
3. List any four ideal op-amp assumptions.
4. What is meant by infinite input resistance?
5. Define virtual short and explain why it is not a physical short circuit.
6. Explain virtual ground.
7. Why does an op-amp commonly saturate in open-loop operation?
8. Describe the three regions of the transfer characteristic.
9. Explain comparator action when (a) \(V_+>V_-\) and (b) \(V_+<V_-\).
10. Why is negative feedback used in linear amplifier circuits?
11. Draw/describe an inverting amplifier and state its gain.
12. Draw/describe a non-inverting amplifier and state its gain.
13. Why is the inverting amplifier output 180° out of phase in the ideal midband model?
14. What is a voltage follower? State its gain and purpose.
15. Compare inverting and non-inverting amplifiers.
16. Explain the operation of an inverting summing amplifier.
17. State the matched-resistor-ratio condition for a difference amplifier.
18. Why does resistor-ratio matching matter in a difference amplifier?
19. Explain the function and ideal equation of an op-amp integrator.
20. Explain the function and ideal equation of an op-amp differentiator.
21. What output does an ideal integrator produce for constant positive input?
22. What output does an ideal differentiator produce for a constant input after transients?
23. State two practical limitations of real op-amps.
24. Why can an ideal calculated output differ from the actual output of a real op-amp?

### B. Numerical and application

25. An op-amp has open-loop gain 100,000 and differential input 10 µV. Find the ideal linear output estimate.
26. An inverting amplifier has \(R_f=68\,k\Omega\) and \(R_1=6.8\,k\Omega\). Find gain and output for input 0.1 V.
27. A non-inverting amplifier has \(R_f=47\,k\Omega\), \(R_1=10\,k\Omega\), and input 0.2 V. Find gain and output.
28. An inverting amplifier has gain −8. Find output for inputs (a) +0.25 V and (b) −0.1 V.
29. A non-inverting amplifier must have gain 6. If \(R_1=2\,k\Omega\), find \(R_f\).
30. An inverting summer has \(R_f=10\,k\Omega\), equal input resistors of 10 kΩ, and inputs 0.4 V, 0.8 V and 1.2 V. Find output.
31. A weighted summer has \(R_f=30\,k\Omega\), \(R_1=10\,k\Omega\), \(R_2=15\,k\Omega\), \(V_1=0.5\,V\), and \(V_2=1\,V\). Find output.
32. A matched difference amplifier has ratio \(R_2/R_1=4\), \(V_2=1.1\,V\), and \(V_1=0.6\,V\). Find output.
33. An ideal integrator has \(R=100\,k\Omega\), \(C=0.2\,\mu F\), constant input 2 V and zero initial output. Find output after 10 ms.
34. An ideal differentiator has \(R=5\,k\Omega\), \(C=0.02\,\mu F\), and input slope −4 V/ms. Find output.
35. An inverting amplifier has gain −12 and input 0.8 V. If the available negative output swing is 8 V, explain the output condition.
36. A non-inverting amplifier has \(R_f=90\,k\Omega\) and \(R_1=10\,k\Omega\). Find output for input −0.15 V and state phase relationship.

## 5. Detailed answer key

1. High-gain differential voltage amplifier; it amplifies \(V_+-V_-\).
2. \(V_o=A_{OL}(V_+-V_-)\), before output limiting.
3. Any four: infinite open-loop gain, infinite input resistance, zero output resistance, infinite bandwidth, infinite slew rate, zero offset voltage.
4. Ideal input current is zero.
5. Under linear negative feedback, input voltages are approximately equal; terminals are not physically connected.
6. A node maintained near 0 V by feedback, not a direct ground connection.
7. Very high open-loop gain makes even a small differential input demand output beyond the supply-limited swing.
8. Positive saturation, narrow linear region, negative saturation.
9. Output tends positive for \(V_+>V_-\); negative for \(V_+<V_-\), subject to actual supply and device limits.
10. It makes closed-loop gain controlled and supports predictable linear operation.
11. Input through \(R_1\) to inverting terminal, feedback \(R_f\); gain \(-R_f/R_1\).
12. Input at non-inverting terminal with feedback divider; gain \(1+R_f/R_1\).
13. The negative gain indicates sign reversal.
14. Output fed back to inverting input; gain 1; used for buffering.
15. Inverting gain is negative and input is applied through a resistor to the minus terminal; non-inverting gain is positive and input goes to plus terminal.
16. Input currents sum at the virtual-ground node and flow through feedback resistor, producing a negative weighted sum.
17. \(R_2/R_1=R_4/R_3\).
18. Matching improves rejection of signals common to both inputs.
19. Output is negative time integral: \(-1/(RC)\int V_{in}dt\), plus initial-condition term.
20. Output is negative rate of change: \(-RC\,dV_{in}/dt\).
21. A negative-going ramp for constant positive input.
22. Zero ideal output after transients.
23. Any two: finite bandwidth, finite slew rate, input offset, bias currents, limited output swing/current, noise.
24. Real devices have finite gain and bandwidth, nonzero offsets and supply/output limitations.
25. \(100000(10\times10^{-6})=1\,V\).
26. Gain \(-10\); output \(-1\,V\).
27. Gain \(1+47/10=5.7\); output \(1.14\,V\).
28. (a) −2 V; (b) +0.8 V.
29. \(6=1+R_f/2k\Rightarrow R_f=10\,k\Omega\).
30. \(V_o=-(0.4+0.8+1.2)=-2.4\,V\).
31. \(V_o=-30k(0.5/10k+1/15k)=-3.5\,V\).
32. \(V_o=4(1.1-0.6)=2\,V\).
33. \(RC=0.02\,s\); slope \(-2/0.02=-100\,V/s\); after 0.01 s, \(V_o=-1\,V\).
34. \(RC=5,000(0.02\times10^{-6})=10^{-4}\,s\); slope \(-4000\,V/s\); \(V_o=+0.4\,V\).
35. Ideal calculation is −9.6 V, beyond the stated negative swing; output clips near −8 V and linear gain relation no longer applies.
36. Gain 10; output −1.5 V; output is in phase with input (both negative).

## 6. 50-mark mock examination

**Suggested time:** 90 minutes. Original mock questions, not verified PYQs.

### Section A — 5 × 2 = 10 marks

1. Define virtual short. (2)
2. State the ideal input current of an op-amp. (2)
3. Write the gain of an inverting amplifier. (2)
4. State the output equation of an ideal differentiator. (2)
5. What is the function of a voltage follower? (2)

### Section B — 4 × 5 = 20 marks

6. Explain ideal op-amp assumptions and the virtual-ground concept. (5)
7. Explain the open-loop transfer characteristic and comparator action. (5)
8. Derive the gain expressions for inverting and non-inverting amplifiers. (5)
9. Explain summing and difference amplifiers, including the resistor-matching condition. (5)

### Section C — 2 × 10 = 20 marks

10. An inverting summing amplifier has \(R_f=20\,k\Omega\), \(R_1=10\,k\Omega\), \(R_2=20\,k\Omega\), \(R_3=40\,k\Omega\), and inputs 1 V, 2 V and 4 V respectively. Calculate output. Then state one reason the actual output may differ. (10)

11. An ideal inverting integrator has \(R=100\,k\Omega\), \(C=0.1\,\mu F\), zero initial output and constant input 1.5 V. (a) Find \(RC\). (b) Find output slope. (c) Find output after 4 ms. (d) State the effect of output saturation on the ideal result. (10)

### Mock answer outline

- Q1: Input voltages approximately equal under linear negative feedback, not physically shorted.
- Q2: Zero in the ideal model.
- Q3: \(-R_f/R_1\).
- Q4: \(-RC\,dV_{in}/dt\).
- Q5: Unity-gain buffering / impedance isolation.
- Q6–9: Award marks for assumptions, correct feedback reasoning, equations and labelled circuit descriptions.
- Q10: \(V_o=-20k(1/10k+2/20k+4/40k)=-4\,V\). Actual output may differ due to finite output swing, finite gain, resistor tolerances or nonideal device effects.
- Q11: \(RC=0.01\,s\); slope \(-1.5/0.01=-150\,V/s\); after 0.004 s, \(V_o=-0.6\,V\). If output reaches its swing limit, it clips and the ideal linear integration expression no longer describes the output.

## 7. Common mistakes

- Applying the virtual-short rule when feedback is absent, positive, or the output is saturated.
- Treating virtual ground as a physical wire to ground.
- Dropping the negative sign in inverting, summing, integrator or differentiator equations.
- Using the non-inverting gain formula for an inverting circuit.
- Forgetting resistor-ratio matching in the difference amplifier.
- Mixing up integration and differentiation responses.
- Failing to convert milliseconds and microfarads to SI units.
- Ignoring output swing and supply limits.
- Assuming real op-amps have infinite bandwidth or slew rate.

## 8. Readiness tracker

- [ ] I can state ideal op-amp assumptions.
- [ ] I can explain open-loop transfer characteristics and comparator action.
- [ ] I can apply negative feedback and virtual-short reasoning correctly.
- [ ] I can derive and use inverting/non-inverting gains.
- [ ] I can solve summing and difference amplifier numericals.
- [ ] I can derive and use integrator/differentiator equations.
- [ ] I can check output swing and identify saturation.
- [ ] I attempted the 50-mark mock and reviewed mistakes.

**Practical safety:** This bank is for theory and calculations. Any physical circuit work must use approved low-voltage training equipment under instructor supervision.
