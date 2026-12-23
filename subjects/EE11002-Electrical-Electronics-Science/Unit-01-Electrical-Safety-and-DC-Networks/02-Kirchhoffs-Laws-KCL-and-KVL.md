# Lesson 02 — Kirchhoff's Current Law (KCL) and Voltage Law (KVL)

> **Unit I · Electrical Safety and DC Networks**

## 1. Why do we need Kirchhoff's laws?

Ohm's law relates voltage, current and resistance for an element. In a network containing many connected elements, we also need rules that describe how currents meet at junctions and how voltages behave around loops.

Kirchhoff's laws come from two conservation principles:

- **KCL:** conservation of electric charge.
- **KVL:** conservation of energy.

## 2. Kirchhoff's Current Law (KCL)

**Statement:** The algebraic sum of currents at any node is zero.

Equivalently,

$$\sum I_{\text{entering}}=\sum I_{\text{leaving}}.$$

A node is a point or continuous conducting region where two or more circuit branches connect.

### Sign convention

Choose entering currents as positive and leaving currents as negative, or vice versa. Either convention works if used consistently.

For example, suppose 5 A and 2 A enter a node, while current $I$ leaves it.

$$5+2-I=0$$

$$\boxed{I=7\text{ A}}.$$

### Worked example 1 — Unknown branch current

At a node, 3 A and 1.5 A enter. Two currents leave: 2 A and $I_x$. Find $I_x$.

By KCL,

$$3+1.5=2+I_x$$

$$I_x=4.5-2$$

$$\boxed{I_x=2.5\text{ A}}.$$

### Physical meaning

In steady-state lumped circuit analysis, charge does not continuously accumulate at an ideal node. Therefore, the total current entering must equal the total current leaving.

## 3. Kirchhoff's Voltage Law (KVL)

**Statement:** The algebraic sum of all voltage rises and drops around any closed loop is zero.

$$\sum_{\text{loop}} V=0.$$

This follows from conservation of energy: after traversing a closed path and returning to the starting point, the net change in electric potential is zero.

### Reliable sign method

While traversing a circuit element:

- Crossing from its negative terminal to its positive terminal: voltage rise, $+V$.
- Crossing from its positive terminal to its negative terminal: voltage drop, $-V$.

For a resistor, if you traverse **in the direction of the reference current**, the change is a drop of $IR$. Traversing opposite to the current gives a rise of $IR$.

### Worked example 2 — One-loop circuit

An ideal 18 V source supplies two series resistors of 3 $\Omega$ and 6 $\Omega$. Find the loop current and the voltage across each resistor.

Assume clockwise current $I$.

Applying KVL clockwise,

$$+18-3I-6I=0.$$

$$9I=18\quad\Rightarrow\quad \boxed{I=2\text{ A}}.$$

Voltage across 3 $\Omega$:

$$V_1=3(2)=\boxed{6\text{ V}}.$$

Voltage across 6 $\Omega$:

$$V_2=6(2)=\boxed{12\text{ V}}.$$

Check:

$$6+12=18\text{ V}.$$

The source rise equals the sum of resistor drops.

## 4. Applying KCL and KVL together

For a complex network, use KCL at selected nodes and KVL around independent loops. Combine these equations with Ohm's law.

### Worked example 3 — Two parallel branches

A 12 V ideal source is connected across two parallel resistors, 6 $\Omega$ and 3 $\Omega$. Find each branch current and the source current.

Both branches have the same voltage, 12 V.

$$I_1=\frac{12}{6}=2\text{ A}$$

$$I_2=\frac{12}{3}=4\text{ A}$$

By KCL at the source node,

$$I_s=I_1+I_2=2+4.$$

$$\boxed{I_s=6\text{ A}}.$$

Check the equivalent resistance:

$$R_{\text{eq}}=\frac{6(3)}{6+3}=2\ \Omega,$$

so

$$I_s=\frac{12}{2}=6\text{ A}.$$

Both methods agree.

## 5. Common mistakes to avoid

1. **Changing sign conventions midway:** choose a convention before writing equations.
2. **Treating a junction as a loop:** KCL is applied at nodes; KVL is applied around closed paths.
3. **Forgetting resistor polarity:** the voltage drop follows the assumed current direction under the passive sign convention.
4. **Assuming a negative answer means failure:** a negative current means the actual current is opposite to the chosen reference direction.
5. **Adding parallel currents incorrectly:** first determine branch currents, then use KCL.

## 6. Practice problems

1. At a node, 8 A enters. Three currents leave: 2 A, 1.5 A and $I_x$. Find $I_x$.
2. A loop contains a 24 V source and series resistors of 4 $\Omega$ and 8 $\Omega$. Find current and individual voltage drops.
3. A 20 V source is connected across 5 $\Omega$ and 10 $\Omega$ resistors in parallel. Find branch currents and source current.
4. While traversing a loop, the signed voltage changes are $+15$ V, $-4$ V, $-6$ V and $V_x$. Find $V_x$.
5. A current reference is chosen into a node, but calculation gives $I=-1.2$ A. Explain the physical meaning.

### Answers

1. $8=2+1.5+I_x\Rightarrow\boxed{4.5\text{ A}}$.
2. $I=24/(4+8)=\boxed{2\text{ A}}$; drops are $\boxed{8\text{ V}}$ and $\boxed{16\text{ V}}$.
3. $I_1=20/5=4$ A; $I_2=20/10=2$ A; source current $\boxed{6\text{ A}}$.
4. $15-4-6+V_x=0\Rightarrow\boxed{V_x=-5\text{ V}}$.
5. Actual current is 1.2 A opposite to the assumed reference direction.

## 7. Quick revision

$$\boxed{\text{KCL: }\sum I=0}$$

$$\boxed{\text{KVL: }\sum V=0}$$

- KCL is based on conservation of charge.
- KVL is based on conservation of energy.
- Use Ohm's law, $V=IR$, to relate element voltage and current.
- Negative calculated values indicate a direction or polarity opposite to the chosen reference.

## 8. Next lesson

We will simplify resistor networks using series and parallel combinations, then apply voltage and current division.
