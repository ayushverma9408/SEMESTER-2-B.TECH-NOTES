# Lesson 43 — DC Networks: Solved Numericals

## Problem-solving routine

1. Redraw the circuit and label reference directions.
2. Reduce obvious series/parallel groups.
3. For multi-loop circuits, assign mesh currents or node voltages.
4. Apply KCL at nodes and KVL around loops.
5. Check units, signs and power balance.

## Example 1 — Series circuit

A 12 V source is connected to 2 Ω and 4 Ω resistors in series.

\[
R_{eq}=2+4=6\ \Omega,\qquad I=\frac{12}{6}=2\ A
\]

Voltage drops are \(V_1=2(2)=4\ V\) and \(V_2=2(4)=8\ V\). Their sum is 12 V, satisfying KVL.

## Example 2 — Parallel circuit

A 12 V source is across 6 Ω and 3 Ω resistors.

\[
I_1=\frac{12}{6}=2\ A,\quad I_2=\frac{12}{3}=4\ A
\]

Total current \(I=6\ A\), and \(R_{eq}=V/I=2\ \Omega\). This agrees with \(1/R_{eq}=1/6+1/3\).

## Example 3 — Thevenin equivalent

A 12 V ideal source feeds a 4 Ω series resistor. The output is across an open-circuit 8 Ω branch connected from the output node to ground.

Open-circuit output voltage is the divider voltage:

\[
V_{th}=12\frac{8}{4+8}=8\ V
\]

Deactivate the ideal voltage source (replace it by a short). Looking into the output terminals, \(R_{th}=4\parallel8=32/12=8/3\ \Omega\).

For a  load \(R_L=4\ \Omega\):

\[
I_L=\frac{V_{th}}{R_{th}+R_L}
=\frac{8}{8/3+4}=1.2\ A
\]

## Example 4 — Maximum power transfer

If \(R_{th}=5\ \Omega\), maximum power occurs at \(R_L=5\ \Omega\). For \(V_{th}=10\ V\),

\[
P_{max}=\frac{V_{th}^2}{4R_{th}}=\frac{100}{20}=5\ W
\]

## Practice set

1. A 20 V source feeds 5 Ω. Find current. **Answer:** 4 A.
2. 4 Ω and 12 Ω are parallel. Find equivalent resistance. **Answer:** 3 Ω.
3. A 10 V source is across 2 Ω and 3 Ω in series. Find the 3 Ω drop. **Answer:** 6 V.
4. State the deactivation rule for an ideal independent voltage source. **Answer:** Replace it with a short circuit.
5. If \(V_{th}=12\ V\), \(R_{th}=3\ \Omega\), find maximum load power. **Answer:** 12 W.

## Exam traps

Do not deactivate dependent sources when finding equivalent resistance. Do not remove a resistor that remains part of the original network. State the load terminals before calculating Thevenin resistance.