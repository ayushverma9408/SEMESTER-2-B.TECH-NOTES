# Lesson 51 — DC Networks: Advanced Exam Practice

**Level:** Challenging · **Focus:** KCL/KVL, source transformation, Thevenin equivalent, maximum power transfer

## 1. The solving sequence

1. Mark the reference node and label every node voltage.
2. Choose current directions before writing equations. A negative answer means the actual direction is opposite.
3. Use KCL for node equations or KVL for independent loops.
4. Deactivate independent sources only when finding equivalent resistance: ideal voltage source → short; ideal current source → open.
5. Check units and limiting behaviour.

## 2. Worked problem A — Nodal analysis with two sources (5 marks)

A node \(V\) is connected to a 12 V node through \(4\,\Omega\), to ground through \(6\,\Omega\), and to a 6 V node through \(3\,\Omega\). Find \(V\) and the current through the \(6\,\Omega\) branch.

KCL at \(V\), taking currents leaving the node:

\[
\frac{V-12}{4}+\frac{V}{6}+\frac{V-6}{3}=0
\]

Multiply by 12:

\[
3V-36+2V+4V-24=0
\]

\[
9V=60\quad\Rightarrow\quad V=6.667\text{ V}
\]

Current through \(6\,\Omega\):

\[
I_6=\frac{V}{6}=1.111\text{ A}
\]

**Check:** The 12 V branch supplies \((12-6.667)/4=1.333\) A; the 6 V branch receives \((6.667-6)/3=0.222\) A. The remaining 1.111 A goes to ground.

## 3. Worked problem B — Thevenin equivalent and load power (5 marks)

A 24 V ideal source feeds a \(4\,\Omega\) series resistor. The output node has an \(8\,\Omega\) resistor to ground. A load \(R_L\) is connected across the output terminals. Find the Thevenin equivalent and the load for maximum power.

Open-circuit voltage is the divider output:

\[
V_{th}=24\frac{8}{4+8}=16\text{ V}
\]

Deactivate the ideal source (replace it by a short). Looking into the output:

\[
R_{th}=4\parallel 8=\frac{4\times8}{4+8}=\frac{8}{3}\,\Omega
\]

Maximum power occurs at \(R_L=R_{th}=8/3\,\Omega\).

\[
P_{max}=\frac{V_{th}^{2}}{4R_{th}}
=\frac{16^2}{4(8/3)}=24\text{ W}
\]

## 4. Worked problem C — Superposition caution (5 marks)

In a linear circuit with two independent sources, calculate the required branch current twice: once with source 1 acting and source 2 deactivated, then once with source 2 acting and source 1 deactivated. Add the **signed** contributions.

- Replace an ideal voltage source by a short circuit.
- Replace an ideal current source by an open circuit.
- Do not deactivate dependent sources.
- Do not add powers directly; superposition applies to voltage and current in linear circuits.

## 5. Exam practice

**Q1 (2 marks).** A 10 V source is in series with \(5\,\Omega\). Find its Norton current and resistance.  
**Answer:** \(I_N=10/5=2\) A; \(R_N=5\,\Omega\).

**Q2 (5 marks).** A 20 V source with \(2\,\Omega\) series resistance feeds a \(6\,\Omega\) load. Find load current and power.  
**Answer:** \(I=20/(2+6)=2.5\) A; \(P_L=I^2R_L=37.5\) W.

**Q3 (5 marks).** State why an open-circuit voltage measurement gives \(V_{th}\), and why the load must be disconnected first.  
**Answer:** Thevenin voltage is defined at the terminals with no external load; a connected load changes the terminal voltage.

## 6. Common traps

- Keeping a load connected while calculating \(V_{th}\).
- Removing internal resistors that remain part of the network.
- Replacing a current source by a short instead of an open.
- Treating a negative current as an arithmetic mistake rather than a direction result.

## Quick revision

\[
V_{th}=V_{oc},\qquad R_{th}=\frac{V_{oc}}{I_{sc}}
\]

For a resistive DC network, \(R_L=R_{th}\) gives maximum load power.
