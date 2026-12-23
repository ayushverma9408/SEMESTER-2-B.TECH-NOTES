# Lesson 03 — Series and Parallel Networks; Voltage and Current Division

> **Unit I · Electrical Safety and DC Networks**

## 1. Why simplify a network?

A circuit may contain many resistors, but groups connected in series or parallel can often be replaced by one equivalent resistance. This makes current and voltage calculations easier.

An equivalent resistance must draw the same terminal current for the same applied terminal voltage as the original resistor network.

## 2. Resistors in series

Resistors are in series when the same current must pass through each of them. There must be no branching connection between the series elements.

For resistors $R_1,R_2,\ldots,R_n$,

$$\boxed{R_{\text{eq}}=R_1+R_2+\cdots+R_n.}$$

Why? By KVL,

$$V=V_1+V_2+\cdots+V_n.$$

Since the current $I$ is common and $V_k=IR_k$,

$$V=I(R_1+R_2+\cdots+R_n).$$

Therefore the equivalent resistance is the sum.

### Worked example 1

Find the equivalent resistance of 4 $\Omega$, 6 $\Omega$ and 10 $\Omega$ connected in series.

$$R_{\text{eq}}=4+6+10=\boxed{20\ \Omega}.$$

If connected to 40 V, the circuit current is

$$I=\frac{40}{20}=\boxed{2\text{ A}}.$$

## 3. Resistors in parallel

Resistors are in parallel when both ends of each resistor connect to the same two nodes. Therefore, each branch has the same voltage.

For two resistors,

$$\boxed{R_{\text{eq}}=\frac{R_1R_2}{R_1+R_2}.}$$

For $n$ resistors,

$$\boxed{\frac{1}{R_{\text{eq}}}=\sum_{k=1}^{n}\frac{1}{R_k}.}$$

Why? By KCL, total current is the sum of branch currents:

$$I=\frac{V}{R_1}+\frac{V}{R_2}+\cdots.$$

Factoring out $V$ gives the reciprocal-resistance formula.

### Worked example 2

Find the equivalent resistance of 6 $\Omega$ and 3 $\Omega$ in parallel.

$$R_{\text{eq}}=\frac{6(3)}{6+3}=\frac{18}{9}=\boxed{2\ \Omega}.$$

**Useful check:** the equivalent resistance of positive resistors in parallel must be smaller than the smallest branch resistance. Here, 2 $\Omega$ is smaller than 3 $\Omega$.

## 4. Mixed series-parallel networks

Reduce one clearly identifiable series or parallel group at a time. Redraw the circuit after each reduction. Do not combine elements merely because they look adjacent in a drawing; connectivity is determined by nodes.

### Worked example 3

A 4 $\Omega$ resistor is in series with a parallel combination of 6 $\Omega$ and 3 $\Omega$. The network is connected to 20 V. Find total current and the current through each parallel branch.

**Step 1: Reduce the parallel pair.**

$$R_p=\frac{6(3)}{6+3}=2\ \Omega.$$

**Step 2: Add the series resistance.**

$$R_{\text{eq}}=4+2=6\ \Omega.$$

**Step 3: Find total current.**

$$I=\frac{20}{6}=\boxed{\frac{10}{3}\text{ A}}.$$

**Step 4: Find voltage across the parallel pair.**

Voltage across the 4 $\Omega$ resistor:

$$V_4=IR= \frac{10}{3}(4)=\frac{40}{3}\text{ V}.$$

Therefore,

$$V_p=20-\frac{40}{3}=\frac{20}{3}\text{ V}.$$

**Step 5: Find branch currents.**

Through 6 $\Omega$:

$$I_6=\frac{20/3}{6}=\boxed{\frac{10}{9}\text{ A}}.$$

Through 3 $\Omega$:

$$I_3=\frac{20/3}{3}=\boxed{\frac{20}{9}\text{ A}}.$$

Check KCL:

$$I_6+I_3=\frac{10}{9}+\frac{20}{9}=\frac{10}{3}\text{ A}.$$

This equals the total current.

## 5. Voltage division rule

For series resistors carrying common current $I$, the voltage across $R_k$ is

$$V_k=IR_k.$$

Since total voltage is $V=I R_{\text{eq}}$,

$$\boxed{V_k=V\frac{R_k}{R_1+R_2+\cdots+R_n}.}$$

**Interpretation:** in a series network, the larger resistance receives the larger share of the total voltage.

### Worked example 4

A 12 V source is applied to 2 $\Omega$ and 4 $\Omega$ in series. Find the voltage across each resistor.

$$V_{2\Omega}=12\frac{2}{2+4}=\boxed{4\text{ V}}$$

$$V_{4\Omega}=12\frac{4}{2+4}=\boxed{8\text{ V}}.$$

Check: $4+8=12$ V.

## 6. Current division rule

For parallel branches, the voltage is common. For two resistors $R_1$ and $R_2$ carrying total current $I$,

$$\boxed{I_1=I\frac{R_2}{R_1+R_2}}$$

$$\boxed{I_2=I\frac{R_1}{R_1+R_2}}.$$

Notice the opposite resistor appears in the numerator. This is because current divides inversely with resistance.

For multiple parallel branches, a convenient general form is

$$\boxed{I_k=I\frac{1/R_k}{\sum_j 1/R_j}.}$$

### Worked example 5

A total current of 6 A enters a parallel pair of 3 $\Omega$ and 6 $\Omega$. Find branch currents.

Current through 3 $\Omega$:

$$I_3=6\frac{6}{3+6}=\boxed{4\text{ A}}.$$

Current through 6 $\Omega$:

$$I_6=6\frac{3}{3+6}=\boxed{2\text{ A}}.$$

The lower-resistance branch carries the larger current. Check: $4+2=6$ A.

## 7. Common mistakes

- Series means same current; parallel means same voltage.
- In current division, use the *opposite* branch resistance in the numerator for a two-branch network.
- In voltage division, use the resistance across which the voltage is required.
- A shared-looking wire crossing is not necessarily a node connection unless the diagram indicates a junction.
- A resistor network cannot be reduced by visual proximity alone; trace the actual node connections.

## 8. Practice problems

1. Find the equivalent resistance of 5 $\Omega$, 7 $\Omega and 8 $\Omega in series.
2. Find the equivalent resistance of 4 $\Omega and 12 $\Omega in parallel.
3. A 30 V source is connected to 5 $\Omega$ in series with a parallel pair of 10 $\Omega$ and 15 $\Omega$. Find equivalent resistance and source current.
4. A 24 V source is connected to 4 $\Omega and 8 $\Omega in series. Find each voltage drop.
5. A 9 A current enters parallel branches of 2 $\Omega and 4 $\Omega. Find branch currents.

### Answers

1. $\boxed{20\ \Omega}$.
2. $\boxed{3\ \Omega}$.
3. $R_p=6\ \Omega$, $R_{\text{eq}}=11\ \Omega$, $I=30/11=\boxed{2.727\text{ A approximately}}$.
4. $\boxed{8\text{ V}}$ across 4 $\Omega and $\boxed{16\text{ V}}$ across 8 $\Omega.
5. 2 $\Omega branch: $\boxed{6\text{ A}}$; 4 $\Omega branch: $\boxed{3\text{ A}}$.

## 9. Quick revision

| Connection | Same quantity | Equivalent resistance |
|---|---|---|
| Series | Current | $R_{\text{eq}}=\sum R_k$ |
| Parallel | Voltage | $1/R_{\text{eq}}=\sum 1/R_k$ |

$$V_k=V\frac{R_k}{\sum R_j}\quad\text{(series voltage division)}$$

$$I_k=I\frac{1/R_k}{\sum_j1/R_j}\quad\text{(parallel current division)}$$

## 10. Next lesson

The next lesson introduces source transformation and the superposition theorem—two useful tools for analysing linear DC networks.
