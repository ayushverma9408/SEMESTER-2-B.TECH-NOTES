# EE11002 Unit VI — BJT and MOSFET Question Bank

**Scope:** NIT Silchar EE11002 Unit VI, aligned with Lessons 25–27 in the subject notes.  
**Question provenance:** All questions in this bank are original practice questions, not verified PYQs or claimed textbook exercise reproductions.

## 1. Syllabus and lesson checklist

- [x] BJT structure: NPN/PNP, emitter, base and collector.
- [x] BJT operation and current relation; active, cutoff and saturation regions.
- [x] BJT current gains, CB/CE/CC configurations and applications.
- [x] Fixed-bias DC analysis, load-line limit and Q-point.
- [x] MOSFET terminals, enhancement n-channel operation and threshold voltage.
- [x] MOSFET cutoff, linear/ohmic and saturation regions.
- [x] Output and transfer characteristics; ideal long-channel square-law model.
- [x] MOSFET biasing concept and BJT/MOSFET comparison.

## 2. Formula and concept sheet

### BJT

\[
I_E=I_C+I_B,\qquad \beta=\frac{I_C}{I_B},\qquad
\alpha=\frac{I_C}{I_E}
\]

\[
\beta=\frac{\alpha}{1-\alpha},\qquad
\alpha=\frac{\beta}{1+\beta}
\]

For the simplified fixed-bias NPN circuit:

\[
I_B=\frac{V_{CC}-V_{BE}}{R_B},\quad
I_C=\beta I_B,\quad
V_{CE}=V_{CC}-I_CR_C
\]

Use the active-region relation only after checking that the collector circuit can support the calculated current. Approximate saturation limit:

\[
I_{C(sat)}\approx\frac{V_{CC}-V_{CE(sat)}}{R_C}
\]

Q-point: \((I_{CQ},V_{CEQ})\).

- Cutoff: transistor OFF; current is approximately zero in the simple model.
- Active: BE forward-biased, BC reverse-biased; used for amplification.
- Saturation: both junctions forward-biased; used as ON switch state.

### MOSFET — enhancement n-channel ideal model

\[
V_{OV}=V_{GS}-V_{th}
\]

- Cutoff: \(V_{GS}\le V_{th}\).
- Linear/triode: \(V_{GS}>V_{th}\), \(0\le V_{DS}<V_{OV}\).
- Saturation: \(V_{GS}>V_{th}\), \(V_{DS}\ge V_{OV}\).

Ideal long-channel model, with the parameter convention used in Lesson 27:

\[
I_D=\frac12 k_n(V_{GS}-V_{th})^2
\quad\text{(saturation)}
\]

\[
I_D=k_n\left[(V_{GS}-V_{th})V_{DS}-\frac{V_{DS}^2}{2}\right]
\quad\text{(linear)}
\]

These are simplified model equations, not universal equations for every device. Check the definition of \(k_n\) in the question.

- Output characteristic: \(I_D\) versus \(V_{DS}\), for fixed \(V_{GS}\).
- Transfer characteristic: \(I_D\) versus \(V_{GS}\), at a stated operating condition.
- Threshold voltage marks channel onset in the model; it does not guarantee a fully enhanced low-resistance switch.

## 3. Worked examples

### Example 1 — BJT current relation

Given \(I_B=35\,\mu A\), \(\beta=120\), find \(I_C\) and \(I_E\).

\[
I_C=\beta I_B=120(35\,\mu A)=4.2\,mA
\]
\[
I_E=I_C+I_B=4.2+0.035=4.235\,mA
\]

### Example 2 — Convert beta to alpha

For \(\beta=99\):

\[
\alpha=\frac{\beta}{1+\beta}=\frac{99}{100}=0.99
\]

### Example 3 — Fixed-bias DC analysis

Given \(V_{CC}=12\,V\), \(R_B=560\,k\Omega\), \(R_C=2\,k\Omega\), \(\beta=80\), and \(V_{BE}=0.7\,V\):

\[
I_B=\frac{12-0.7}{560\,k\Omega}=20.18\,\mu A
\]
\[
I_C=80(20.18\,\mu A)=1.614\,mA
\]
\[
V_{CE}=12-(1.614\,mA)(2\,k\Omega)=8.772\,V
\]

The positive, substantial \(V_{CE}\) is consistent with the assumed active-region approximation.

### Example 4 — Check saturation limit

For \(V_{CC}=10\,V\), \(R_C=1.5\,k\Omega\), and assumed \(V_{CE(sat)}=0.2\,V\):

\[
I_{C(sat)}\approx\frac{10-0.2}{1.5\,k\Omega}=6.53\,mA
\]

If the active-region estimate asks for more than this, the estimate is not physically consistent; use the saturation-limited collector current instead.

### Example 5 — MOSFET overdrive and region

Given \(V_{GS}=5\,V\), \(V_{th}=2\,V\), and \(V_{DS}=1\,V\):

\[
V_{OV}=5-2=3\,V
\]

Since \(0\le1<3\), the ideal enhancement nMOS is in the linear/triode region.

### Example 6 — MOSFET saturation current

Given \(k_n=0.4\,mA/V^2\), \(V_{GS}=5\,V\), \(V_{th}=1\,V\), and confirmed saturation:

\[
I_D=\frac12(0.4)(5-1)^2=3.2\,mA
\]

### Example 7 — Identify MOSFET region

For \(V_{GS}=3.5\,V\), \(V_{th}=1.5\,V\), and \(V_{DS}=2.5\,V\), overdrive is 2 V. Since \(V_{DS}\ge V_{OV}\), the ideal model predicts saturation.

### Example 8 — Find base current

If \(I_C=3.6\,mA\) and \(\beta=90\):

\[
I_B=\frac{I_C}{\beta}=40\,\mu A
\]

Then \(I_E=3.64\,mA\).

## 4. Original practice questions

### A. Short-answer and conceptual

1. Define a BJT and explain why it is called bipolar.
2. Draw/describe the NPN and PNP layer arrangements and identify E, B and C.
3. State two construction differences between emitter, base and collector.
4. Write the BJT current relation and define each current.
5. Define \(\alpha\) and \(\beta\).
6. Derive the relationship between \(\alpha\) and \(\beta\).
7. State the junction-bias conditions in the active region of an NPN transistor.
8. Distinguish cutoff and saturation in switching.
9. Why is the base thin and lightly doped?
10. Compare CB, CE and CC configurations by common terminal and one key feature.
11. Why is CE commonly used for amplification?
12. Define the DC operating point or Q-point.
13. What is the purpose of checking the operating region after fixed-bias calculations?
14. Define a MOSFET and name its terminals.
15. Explain the role of the gate oxide in a MOSFET.
16. Define threshold voltage and overdrive voltage.
17. Distinguish output and transfer characteristics.
18. Name and explain the three ideal enhancement nMOS operating regions.
19. Why does threshold voltage not necessarily mean that a MOSFET is fully ON?
20. Give three differences between BJT and MOSFET control.

### B. Numerical and application

21. A BJT has \(I_B=25\,\mu A\) and \(\beta=100\). Find \(I_C\) and \(I_E\).
22. If \(I_E=5.05\,mA\) and \(I_B=50\,\mu A\), find \(I_C\), \(\alpha\) and \(\beta\).
23. Find \(\alpha\) for \(\beta=49\).
24. Find \(\beta\) for \(\alpha=0.98\).
25. A fixed-bias circuit has \(V_{CC}=9\,V\), \(R_B=415\,k\Omega\), \(R_C=1\,k\Omega\), \(\beta=75\), and \(V_{BE}=0.7\,V\). Find \(I_B\), active-region estimate of \(I_C\), and \(V_{CE}\). Check consistency.
26. For \(V_{CC}=15\,V\), \(R_C=2.2\,k\Omega\), and \(V_{CE(sat)}=0.2\,V\), estimate \(I_{C(sat)}\).
27. A fixed-bias calculation predicts \(I_C=8\,mA\), while the collector circuit has \(V_{CC}=8\,V\), \(R_C=1\,k\Omega\), and \(V_{CE(sat)}=0.2\,V\). Explain why the active estimate cannot be the actual collector current.
28. An enhancement nMOS has \(V_{GS}=4.5\,V\) and \(V_{th}=1.5\,V\). Find \(V_{OV}\).
29. Classify an enhancement nMOS with \(V_{GS}=4\,V\), \(V_{th}=1\,V\), and \(V_{DS}=1.5\,V\).
30. Classify an enhancement nMOS with \(V_{GS}=4\,V\), \(V_{th}=1\,V\), and \(V_{DS}=3.5\,V\).
31. For \(k_n=0.25\,mA/V^2\), \(V_{GS}=5\,V\), and \(V_{th}=2\,V\), calculate ideal saturation current.
32. For \(k_n=0.5\,mA/V^2\), \(V_{GS}=4\,V\), \(V_{th}=1\,V\), and \(V_{DS}=1\,V\), calculate ideal linear-region current.
33. State how increasing \(V_{GS}\) affects the output characteristic family of an enhancement nMOS.
34. A MOSFET has \(V_{th}=2.2\,V\). Classify the ideal state for \(V_{GS}=1.8\,V\), and explain the limitation of this conclusion for a real device.

## 5. Answer key

1. Three-terminal semiconductor device; bipolar because electrons and holes participate.
2. NPN: N-P-N; PNP: P-N-P; terminals are emitter, base, collector.
3. Emitter heavily doped; base thin/lightly doped; collector designed for collection and heat dissipation.
4. \(I_E=I_C+I_B\).
5. \(\alpha=I_C/I_E\); \(\beta=I_C/I_B\).
6. Since \(I_E=I_C+I_B\), \(\alpha=I_C/(I_C+I_B)=\beta/(1+\beta)\); rearranging gives \(\beta=\alpha/(1-\alpha)\).
7. BE forward-biased; BC reverse-biased.
8. Cutoff is OFF; saturation is ON with current limited by the external circuit.
9. To reduce base recombination so most injected carriers reach the collector.
10. CB: base common, low input resistance/current gain below 1; CE: emitter common, useful voltage/current gain; CC: collector common, voltage gain near 1 and high input resistance.
11. It provides useful current and voltage gain.
12. Steady DC values \((I_{CQ},V_{CEQ})\).
13. The assumed active equation may predict more current than the collector circuit can supply.
14. Gate, drain, source, body/substrate.
15. It insulates the gate from the channel, producing very small ideal steady gate current.
16. Threshold marks channel onset; overdrive is \(V_{GS}-V_{th}\).
17. Output: \(I_D\) vs \(V_{DS}\) at fixed \(V_{GS}\); transfer: \(I_D\) vs \(V_{GS}\) at stated operating condition.
18. Cutoff: below threshold; linear: channel behaves approximately resistively; saturation: ideal current is mainly controlled by gate overdrive.
19. Threshold is channel onset, not a guarantee of low on-resistance at the required current.
20. BJT is base-current controlled in basic active analysis; MOSFET is gate-voltage controlled; MOSFET has very small steady gate current and high input impedance.
21. \(I_C=2.5\,mA\), \(I_E=2.525\,mA\).
22. \(I_C=5.00\,mA\); \(\alpha=5/5.05\approx0.9901\); \(\beta=100\).
23. \(\alpha=49/50=0.98\).
24. \(\beta=0.98/0.02=49\).
25. \(I_B=8.3/415k=20\,\mu A\); \(I_C=1.5\,mA\); \(V_{CE}=9-1.5=7.5\,V\), consistent with active approximation.
26. \((15-0.2)/2.2k\approx6.73\,mA\).
27. Saturation limit is approximately \((8-0.2)/1k=7.8\,mA\), so 8 mA exceeds the available collector-circuit current.
28. \(3\,V\).
29. \(V_{OV}=3\,V\); \(1.5<3\), linear/triode.
30. \(V_{OV}=3\,V\); \(3.5\ge3\), saturation.
31. \(I_D=\frac12(0.25)(3)^2=1.125\,mA\).
32. \(I_D=0.5[(3)(1)-0.5]=1.25\,mA\).
33. Higher \(V_{GS}\) generally increases drain current; curves move to higher \(I_D\).
34. Ideal cutoff because \(1.8<2.2\,V\); real devices have leakage and parameter variation, so use device data.

## 6. 50-mark mock examination

**Time suggestion:** 90 minutes. Attempt without notes. All questions are original mock questions.

### Section A — 5 × 2 = 10 marks

1. State the BJT current relation. (2)
2. Define \(\alpha\) and \(\beta\). (2)
3. What is the BJT Q-point? (2)
4. Define MOSFET threshold voltage and overdrive voltage. (2)
5. What do output characteristics of a MOSFET show? (2)

### Section B — 4 × 5 = 20 marks

6. Explain NPN transistor structure and the active, cutoff and saturation regions. (5)
7. Compare CB, CE and CC configurations. (5)
8. Explain fixed-bias BJT DC analysis and why the operating-region check is essential. (5)
9. Explain enhancement nMOS output and transfer characteristics, with region boundaries. (5)

### Section C — 2 × 10 = 20 marks

10. A fixed-bias NPN transistor has \(V_{CC}=12\,V\), \(R_B=470\,k\Omega\), \(R_C=1.5\,k\Omega\), \(\beta=100\), and \(V_{BE}=0.7\,V\). Calculate \(I_B\), the active-region estimate of \(I_C\), and \(V_{CE}\). State whether the active assumption is consistent. (10)

11. An ideal enhancement nMOS has \(V_{th}=1.5\,V\), \(k_n=0.4\,mA/V^2\), and \(V_{GS}=4.5\,V\). (a) Find overdrive voltage. (b) Find saturation drain current. (c) Classify the region for \(V_{DS}=2\,V\) and for \(V_{DS}=3.5\,V\). (d) Explain why threshold voltage alone is not a sufficient fully-ON design criterion. (10)

### Mock answer outline

- Q1: \(I_E=I_C+I_B\).
- Q2: \(\alpha=I_C/I_E\), \(\beta=I_C/I_B\).
- Q3: \((I_{CQ},V_{CEQ})\).
- Q4: threshold is channel-onset voltage; \(V_{OV}=V_{GS}-V_{th}\).
- Q5: \(I_D\)-versus-\(V_{DS}\) curves for fixed gate voltages.
- Q6–9: award marks for correct structure, bias conditions, definitions, labelled comparisons and region boundaries.
- Q10: \(I_B=11.3/470k\approx24.04\,\mu A\); \(I_C\approx2.404\,mA\); \(V_{CE}=12-(2.404mA)(1.5k)\approx8.394\,V\), consistent with active operation in the stated simplified model.
- Q11: \(V_{OV}=3\,V\); \(I_D=\frac12(0.4)(3)^2=1.8\,mA\); at 2 V, linear; at 3.5 V, saturation; threshold does not guarantee specified low on-resistance.

## 7. Common mistakes to avoid

- Confusing emitter current with collector current.
- Using \(I_C=\beta I_B\) after the transistor has entered saturation.
- Forgetting to check the fixed-bias operating region.
- Mixing up \(\alpha\) and \(\beta\) definitions.
- Reversing NPN and PNP layer arrangements or arrow directions.
- Treating the MOSFET gate as a normal DC current-input terminal.
- Confusing MOSFET output and transfer curves.
- Applying the saturation equation without checking \(V_{DS}\ge V_{OV}\).
- Ignoring the parameter convention for \(k_n\).
- Treating threshold voltage as a guaranteed fully-ON gate voltage.

## 8. Readiness tracker

- [ ] I can draw and explain NPN and PNP structures.
- [ ] I can calculate \(I_B\), \(I_C\), \(I_E\), \(\alpha\) and \(\beta\).
- [ ] I can distinguish cutoff, active and saturation.
- [ ] I can solve a fixed-bias problem and check its Q-point.
- [ ] I can compare CB, CE and CC.
- [ ] I can explain MOSFET terminals and gate control.
- [ ] I can classify an enhancement nMOS operating region.
- [ ] I can interpret output and transfer characteristics.
- [ ] I can use the stated square-law model with correct units.
- [ ] I attempted the 50-mark mock and reviewed every error.

**Practical safety:** This bank is for theory and calculations. Any physical electronics work must use approved low-voltage training equipment under instructor supervision; do not work on mains-powered circuits.
