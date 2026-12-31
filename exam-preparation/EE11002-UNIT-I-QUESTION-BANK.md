# EE11002 — Unit I Question Bank: Electrical Safety and DC Networks

> **Classification:** ORIGINAL-PRACTICE. Questions and worked solutions in this bank are newly written for syllabus revision. They are not represented as verified PYQs or exact textbook exercises. Follow the instructor's notes and laboratory rules for assessed work.

## 1. Syllabus checklist

- [ ] Electrical hazards, safe conduct, insulation, protective devices and protective earthing.
- [ ] Basic electrical quantities, units, Ohm's law and power.
- [ ] Kirchhoff's Current Law (KCL) and Kirchhoff's Voltage Law (KVL).
- [ ] Series/parallel resistance, voltage division and current division.
- [ ] Source transformation.
- [ ] Superposition theorem for linear circuits.
- [ ] Thevenin's theorem and Norton’s theorem.
- [ ] Maximum-power-transfer theorem.

## 2. Concepts and formula sheet

### Basic quantities

| Quantity | Symbol | SI unit | Relationship |
|---|---|---|---|
| Charge | $Q$ | coulomb (C) | $Q=It$ for constant current |
| Current | $I$ | ampere (A) | $I=dQ/dt$ |
| Potential difference | $V$ | volt (V) | energy per unit charge |
| Resistance | $R$ | ohm ($\Omega$) | $R=V/I$ for an ohmic element |
| Power | $P$ | watt (W) | $P=VI=I^2R=V^2/R$ |
| Energy | $W$ or $E$ | joule (J) | $E=Pt$ for constant power |

Ohm's law: $V=IR$ for an ohmic element under specified physical conditions.

### Kirchhoff's laws

**KCL:** Algebraic sum of currents at a node is zero.

$$\sum I_{\text{entering}}=\sum I_{\text{leaving}}$$

**KVL:** Algebraic sum of voltage rises and drops around a closed loop is zero.

$$\sum_{\text{loop}}V=0$$

Choose reference directions first. A negative calculated current means the actual current is opposite to the assumed direction.

### Series and parallel networks

$$R_s=R_1+R_2+\cdots+R_n$$

$$\frac1{R_p}=\frac1{R_1}+\frac1{R_2}+\cdots+\frac1{R_n}$$

For two parallel resistors:

$$R_p=\frac{R_1R_2}{R_1+R_2}$$

Voltage division in a series string:

$$V_k=V_{total}\frac{R_k}{\sum R}$$

Current division for two parallel branches:

$$I_1=I_{total}\frac{R_2}{R_1+R_2},\qquad
I_2=I_{total}\frac{R_1}{R_1+R_2}$$

### Source transformation and superposition

A practical voltage source $V_s$ in series with $R_s$ is equivalent at its terminals to a practical current source $I_s=V_s/R_s$ in parallel with the same resistance.

For a linear circuit, the response (voltage or current) in one element equals the algebraic sum of responses due to each independent source acting alone. When considering one independent source:
- replace other ideal independent voltage sources by short circuits;
- replace other ideal independent current sources by open circuits;
- keep dependent sources active.

**Do not apply superposition directly to power**, because power is nonlinear in voltage/current. Find the total voltage or current first, then calculate power.

### Thevenin, Norton and maximum power

$$V_{th}=V_{OC},\qquad R_{th}=R_{N},\qquad I_N=\frac{V_{th}}{R_{th}}$$

For independent sources only, deactivate them to find resistance seen at the open load terminals: ideal voltage source → short; ideal current source → open. If dependent sources exist, keep them active and use a test source.

With load $R_L$:

$$I_L=\frac{V_{th}}{R_{th}+R_L},\qquad
V_L=I_LR_L$$

For a resistive DC Thevenin equivalent:

$$R_L=R_{th}\quad\text{for maximum load power}$$

$$P_{max}=\frac{V_{th}^2}{4R_{th}}$$

## 3. Safety concepts — theory only

Electrical safety is part of the examinable syllabus. The following are conceptual principles, not instructions for handling or testing live equipment.

- Treat exposed conductors and damaged equipment as hazardous.
- A switch being off does not by itself establish that equipment is safely isolated.
- Isolation and verification are performed by qualified personnel using approved procedures and suitable equipment.
- Protective earthing provides a low-impedance fault-current path so protective devices can operate; it is not a substitute for safe isolation.
- Fuses and circuit breakers protect against specified overcurrent conditions; they do not eliminate every shock risk.
- Do not overload sockets or use electrical equipment in unsuitable wet conditions.
- In laboratories, follow the instructor's authorised procedure and never energise or modify a circuit without permission.

## 4. Worked examples

### Example 1 — Ohm's law and power
A 12 $\Omega$ resistor is connected across an ideal 24 V DC source. Find current and power.

$$I=\frac VR=\frac{24}{12}=\boxed{2\text{ A}}$$
$$P=VI=24(2)=\boxed{48\text{ W}}$$

### Example 2 — KCL at a node
At a node, 4 A and 2.5 A enter. Currents of 1.5 A and $I_x$ leave. Find $I_x$.

$$4+2.5=1.5+I_x$$
$$\boxed{I_x=5\text{ A}}$$

### Example 3 — KVL in a series loop
A 30 V source supplies 5 $\Omega$ and 10 $\Omega$ resistors in series. Find loop current and voltage across each resistor.

$$R_{eq}=5+10=15\ \Omega$$
$$I=\frac{30}{15}=2\text{ A}$$
$$V_1=2(5)=\boxed{10\text{ V}},\qquad V_2=2(10)=\boxed{20\text{ V}}$$
KVL check: $30-10-20=0$.

### Example 4 — Mixed series-parallel network
A 4 $\Omega$ resistor is in series with a parallel combination of 6 $\Omega$ and 3 $\Omega$. The network is connected to 18 V. Find source current and branch currents.

$$R_p=\frac{6(3)}{6+3}=2\ \Omega,\quad R_{eq}=4+2=6\ \Omega$$
$$I=\frac{18}{6}=3\text{ A}$$
Voltage across the parallel pair is $V_p=3(2)=6$ V.
$$I_{6\Omega}=\frac66=1\text{ A},\qquad I_{3\Omega}=\frac63=2\text{ A}$$
KCL check: $1+2=3$ A.

### Example 5 — Source transformation
Transform a 20 V ideal voltage source in series with 5 $\Omega$ into its Norton equivalent.

$$I_N=\frac{V_s}{R_s}=\frac{20}{5}=\boxed{4\text{ A}}$$
The equivalent current source is 4 A in parallel with 5 $\Omega$; its arrow and voltage polarity must be consistent.

### Example 6 — Superposition in a one-loop circuit
A 12 V source and a 6 V source oppose each other in a loop with a 3 $\Omega$ resistor. Find current by source contributions.

With the 12 V source acting alone, replace the other ideal voltage source by a short:
$$I_1=\frac{12}{3}=4\text{ A}$$
With the 6 V source acting alone:
$$I_2=-\frac{6}{3}=-2\text{ A}$$
Therefore:
$$I=I_1+I_2=\boxed{2\text{ A}}$$
The sign is relative to the direction selected for the 12 V source contribution.

### Example 7 — Thevenin equivalent and load current
A 12 V source feeds a divider consisting of 4 $\Omega$ in series with 8 $\Omega$. A load $R_L$ is connected across the 8 $\Omega$ resistor. Find the Thevenin equivalent seen by the load, then find load current for $R_L=4\ \Omega$.

Open-circuit voltage:
$$V_{th}=12\frac8{4+8}=8\text{ V}$$
Deactivate the ideal voltage source (short it). Looking into the load terminals:
$$R_{th}=4\parallel8=\frac{4(8)}{4+8}=\frac83\ \Omega$$
Load current:
$$I_L=\frac8{\frac83+4}=\boxed{1.2\text{ A}}$$

### Example 8 — Maximum power transfer
A Thevenin source has $V_{th}=18$ V and $R_{th}=6\ \Omega$. Find the load for maximum power and the maximum power.

$$R_L=R_{th}=6\ \Omega$$
$$P_{max}=\frac{18^2}{4(6)}=\boxed{13.5\text{ W}}$$

## 5. Practice questions

All questions below are **ORIGINAL-PRACTICE**. Use consistent current directions and show equations.

### A. Safety and basic quantities
1. Define current, voltage, resistance, power and electrical energy with SI units.
2. State four general electrical safety principles relevant to an engineering laboratory.
3. Distinguish a fuse from a circuit breaker.
4. Explain the purpose of protective earthing and why it does not replace safe isolation.
5. A charge of 36 C passes a point in 12 s. Find the average current.
6. A 20 $\Omega$ resistor carries 0.5 A. Find its voltage and power dissipation.

### B. KCL, KVL and resistor networks
7. At a node, 8 A enters and 3 A, 1.5 A and $I_x$ leave. Find $I_x$.
8. A loop has a 24 V source and 4 $\Omega$, 2 $\Omega$ and 6 $\Omega$ series resistors. Find current and individual drops.
9. Find equivalent resistance of 8 $\Omega$ and 12 $\Omega$ in parallel.
10. A 5 $\Omega$ resistor is in series with 10 $\Omega$ and 15 $\Omega$ in parallel. Find total resistance.
11. A 30 V source is applied across 5 $\Omega$ and 10 $\Omega$ in series. Find the voltage across each.
12. A total current of 6 A enters parallel branches of 3 $\Omega$ and 6 $\Omega$. Find branch currents.
13. Explain why the equivalent resistance of positive resistors in parallel is less than the smallest branch resistance.
14. A 10 $\Omega$ resistor has 5 V across it. Find current and power.
15. Write KCL and KVL equations for a two-loop circuit and explain the sign convention used.

### C. Source transformation and superposition
16. Transform a 15 V source in series with 3 $\Omega$ into Norton form.
17. Transform a 2.5 A source in parallel with 8 $\Omega$ into Thevenin form.
18. State the conditions under which source transformation preserves terminal behaviour.
19. State the superposition theorem and identify which circuit responses can be superposed.
20. A 10 V source and 4 V source oppose each other across a 3 $\Omega$ resistor. Find current using superposition.
21. Explain why power cannot be found by adding individual-source power contributions in a superposition calculation.
22. In a circuit with two independent voltage sources and one independent current source, describe how the other sources are treated when each source acts alone.

### D. Thevenin, Norton and maximum power
23. State Thevenin's theorem and define $V_{th}$ and $R_{th}$.
24. State Norton's theorem and explain the relationship between Thevenin and Norton equivalents.
25. A Thevenin source has $V_{th}=24$ V and $R_{th}=4\ \Omega$. Find load current for $R_L=8\ \Omega$.
26. For $V_{th}=20$ V and $R_{th}=5\ \Omega$, find the load resistance for maximum power and calculate that power.
27. A network has open-circuit terminal voltage 10 V. Its short-circuit current is 2 A. Find its Thevenin resistance, assuming a linear two-terminal network.
28. Explain how dependent sources affect the process of finding Thevenin resistance.
29. A Thevenin equivalent has $V_{th}=12$ V and $R_{th}=3\ \Omega$. Find load voltage and power when $R_L=6\ \Omega$.
30. Compare the Thevenin and Norton equivalent circuits and give one situation where each is convenient.

## 6. Answer key

1. Current: charge flow rate, A; voltage: energy per charge, V; resistance: voltage/current, $\Omega$; power: energy rate, W; energy: work/energy transferred, J.
2. Any four: avoid exposed/damaged conductors; do not overload outlets; keep equipment dry and suitably rated; follow authorised lab procedures; qualified isolation/verification; use maintained protective devices.
3. A fuse interrupts by melting its element; a circuit breaker is a switching protective device designed to open under specified fault/overcurrent conditions and can generally be reset after the cause is addressed.
4. Protective earth provides a fault-current path to help protective devices operate; it does not prove a circuit is de-energised or safe to touch.
5. $I=36/12=3$ A.
6. $V=IR=10$ V; $P=I^2R=5$ W.
7. $I_x=8-3-1.5=3.5$ A.
8. $R=12\ \Omega$, $I=2$ A; drops are 8 V, 4 V and 12 V.
9. $R_{eq}=8(12)/(8+12)=4.8\ \Omega$.
10. $10\parallel15=6\ \Omega$; total $=11\ \Omega$.
11. Current $=30/15=2$ A; drops $=10$ V and 20 V.
12. $I_{3\Omega}=4$ A; $I_{6\Omega}=2$ A.
13. Parallel conductances add, so total conductance is greater than each individual conductance.
14. $I=0.5$ A; $P=2.5$ W.
15. Equations depend on chosen current directions and loop traversal; KCL sums signed node currents to zero and KVL sums signed rises/drops to zero.
16. $I_N=15/3=5$ A in parallel with 3 $\Omega$.
17. $V_{th}=2.5(8)=20$ V in series with 8 $\Omega$.
18. The source and resistance must have the stated series/parallel arrangement and the same terminal voltage-current behaviour; polarity/arrow must be consistent.
19. In a linear circuit, total branch voltage/current is the algebraic sum of the responses due to independent sources acting individually.
20. $I=10/3-4/3=2$ A in the direction of the 10 V source contribution.
21. Power depends quadratically on total voltage/current; cross terms mean source-wise powers do not add to total power.
22. Keep the selected source active; short all other independent ideal voltage sources and open all other independent ideal current sources. Keep dependent sources active.
23. Equivalent ideal voltage source $V_{th}=V_{OC}$ in series with $R_{th}$.
24. Equivalent ideal current source $I_N=I_{SC}$ in parallel with $R_N$; $R_N=R_{th}$ and $V_{th}=I_NR_{th}$.
25. $I_L=24/(4+8)=2$ A.
26. $R_L=5\ \Omega$; $P_{max}=20^2/[4(5)]=20$ W.
27. $R_{th}=V_{OC}/I_{SC}=10/2=5\ \Omega$.
28. Do not deactivate dependent sources; retain them and use a test source at the terminals to determine $R_{th}=V_{test}/I_{test}$.
29. $I_L=12/(3+6)=4/3$ A; $V_L=8$ V; $P_L=V_L^2/6=10.67$ W (approximately).
30. Thevenin uses a voltage source in series with resistance; Norton uses a current source in parallel with resistance. They are terminal-equivalent and can be transformed into each other.

## 7. 50-mark mock examination

**Time:** 90 minutes. **All questions are original practice.** Show circuit diagrams, reference directions, KCL/KVL equations, substitutions and units. This is a practice format, not a claim about the official examination pattern.

### Section A — short answer (5 × 2 = 10)
1. State KCL and identify the conservation principle behind it.
2. State KVL and identify the conservation principle behind it.
3. Give the source-transformation relationship between $V_s$, $I_s$ and $R_s$.
4. State the condition for maximum power transfer in a resistive DC circuit.
5. Why is superposition not applied directly to power?

### Section B — numerical and theorem questions (4 × 5 = 20)
6. A 36 V source is connected to 4 $\Omega$ in series with a parallel pair of 6 $\Omega$ and 3 $\Omega$. Find total current and both parallel-branch currents.
7. A 12 V source and 6 V source oppose one another across a 3 $\Omega$ resistor. Use superposition to find the current.
8. A Thevenin equivalent has $V_{th}=30$ V and $R_{th}=5\ \Omega$. Find load current, load voltage and load power for $R_L=10\ \Omega$.
9. Convert a 3 A Norton source in parallel with 4 $\Omega$ to Thevenin form. Then find the load current when a 2 $\Omega$ load is connected.

### Section C — long answer (2 × 10 = 20)
10. A 24 V source supplies a 4 $\Omega$ resistor in series with a parallel combination of 8 $\Omega$ and 8 $\Omega$. Use circuit reduction, voltage division and KCL to find the source current, voltage across the parallel section and current in each branch. Verify the power supplied equals total resistor power.
11. A linear two-terminal network has open-circuit voltage 18 V and short-circuit current 3 A. Determine its Thevenin and Norton equivalents, the load for maximum power transfer, and maximum load power. Then find load current and load voltage when $R_L=3\ \Omega$.

### Mock answer outline
6. $6\parallel3=2\ \Omega$; total $R=6\ \Omega$; source current $=6$ A; parallel voltage $=12$ V; branch currents $=2$ A and 4 A.
7. $I_1=12/3=4$ A; $I_2=-6/3=-2$ A; total $=2$ A.
8. $I_L=30/15=2$ A; $V_L=20$ V; $P_L=40$ W.
9. $V_{th}=3(4)=12$ V, $R_{th}=4\ \Omega$; $I_L=12/(4+2)=2$ A.
10. Parallel equivalent $=4\ \Omega$; total $=8\ \Omega$; source current $=3$ A; parallel voltage $=12$ V; each branch current $=1.5$ A. Source power $=24(3)=72$ W. Resistor power: series $=3^2(4)=36$ W; two parallel branches each $=12^2/8=18$ W; total $=72$ W.
11. $R_{th}=V_{OC}/I_{SC}=6\ \Omega$; Thevenin: 18 V in series with 6 $\Omega$; Norton: 3 A in parallel with 6 $\Omega$; maximum-power load $=6\ \Omega$; $P_{max}=18^2/(4\cdot6)=13.5$ W. For $R_L=3\ \Omega$: $I_L=18/(6+3)=2$ A; $V_L=6$ V.

## 8. Common mistakes

1. Mixing up node current directions or changing signs midway through KCL.
2. Traversing a loop inconsistently when applying KVL.
3. Combining resistors that are not connected to the same two nodes.
4. Using the voltage-divider rule for branches that are not in series.
5. Forgetting that current division is inversely proportional to branch resistance.
6. Reversing the Norton current arrow relative to Thevenin polarity.
7. Leaving another independent source active during superposition.
8. Deactivating a dependent source when finding equivalent resistance.
9. Adding individual-source power contributions in superposition.
10. Confusing open-circuit voltage with short-circuit current.
11. Applying $R_L=R_{th}$ to a non-resistive AC maximum-power problem without considering complex conjugate matching.
12. Treating protective earthing as permission to touch equipment or as a replacement for safe isolation.

## 9. Readiness tracker

- [ ] I can explain safety concepts and basic electrical quantities.
- [ ] I can write KCL and KVL equations with a clear sign convention.
- [ ] I can reduce mixed series-parallel networks.
- [ ] I can apply voltage and current division correctly.
- [ ] I can transform practical sources without reversing polarity/arrow.
- [ ] I can solve a linear circuit by superposition.
- [ ] I can find Thevenin and Norton equivalents, including the dependent-source caveat.
- [ ] I can calculate maximum load power and check units.
- [ ] I can complete the mock in 90 minutes and verify power balance.

**Source alignment:** This bank follows EE11002 Unit I and subject Lessons 01–05. Use instructor-provided material and prescribed textbooks for course-specific emphasis. No exact textbook exercise numbers or PYQ claims are invented.
