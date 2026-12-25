# Lesson 107 — DC Networks: Multi-Step Numerical Masterclass

## Problem 1 — Two-source loop using KVL

A single loop contains a 12 V source, a 6 V source opposing it, and series resistors of 2 Ω and 3 Ω. Find the current and resistor voltage drops.

Taking the direction of the stronger source as positive:

\[
I=\frac{12-6}{2+3}=\frac65=1.2\text{ A}
\]

Voltage drops:

\[
V_{2\Omega}=1.2(2)=2.4\text{ V}
\]
\[
V_{3\Omega}=1.2(3)=3.6\text{ V}
\]

KVL check: \(2.4+3.6+6=12\text{ V}\). The opposing source contributes a 6 V rise when traversing the loop in the chosen direction.

## Problem 2 — Nodal analysis with two branches

A node \(V\) is connected to a 10 V node through 2 kΩ, to ground through 3 kΩ, and receives 1 mA from an independent current source directed into the node.

KCL (currents leaving through resistors equal current entering):

\[
\frac{V-10}{2\,000}+\frac{V}{3\,000}=0.001
\]

Multiply by 6000:

\[
3(V-10)+2V=6
\]
\[
5V=36\quad\Rightarrow\quad V=7.2\text{ V}
\]

Branch currents: from 10 V node, \((10-7.2)/2k=1.4\) mA; to ground, \(7.2/3k=2.4\) mA. Together they balance the 1 mA source entering the node: \(1.4+1=2.4\) mA.

## Problem 3 — Maximum power transfer

A network has Thevenin equivalent \(V_{th}=18\) V and \(R_{th}=6\,\Omega\). Determine the load for maximum power and the maximum power.

For a DC resistive network:

\[
R_L=R_{th}=6\,\Omega
\]
\[
P_{max}=\frac{V_{th}^2}{4R_{th}}=\frac{18^2}{24}=13.5\text{ W}
\]

At this condition, load voltage is 9 V and current is 1.5 A; \(P_L=9(1.5)=13.5\) W.

## Problem-solving checks

- Choose current directions before writing KCL/KVL. A negative answer means the true direction is opposite.
- Keep kΩ and mA together: \(1\text{ V}/1\text{ k}\Omega=1\text{ mA}\).
- In nodal analysis, include current-source direction with a sign.
- For maximum power transfer, use the Thevenin resistance seen from the load terminals.

## Practice

A Thevenin source is 24 V in series with 8 Ω. Find the load for maximum power, maximum power and load current at that condition.

**Answer:** \(R_L=8\,\Omega\), \(P_{max}=24^2/(4\cdot8)=18\text{ W}\), \(I_L=24/(8+8)=1.5\text{ A}\).