# Lesson 05 — Thevenin's Theorem, Norton's Theorem and Maximum Power Transfer

> **Unit I · Electrical Safety and DC Networks**

## 1. Why do we need network theorems?

Suppose a circuit has a complicated collection of sources and resistors, but the question asks only for the current through one load resistor. Solving the entire network repeatedly for different load values is inefficient.

Thevenin's and Norton's theorems replace a linear two-terminal network by a much simpler equivalent. Maximum power transfer tells us which load resistance receives the greatest possible power from that equivalent source.

The key idea: simplify the network **as seen from the load terminals**.

## 2. Thevenin's theorem

**Statement:** Any linear two-terminal network containing independent sources and resistances can be represented, at its terminals, by an equivalent ideal voltage source $V_{th}$ in series with an equivalent resistance $R_{th}$.

<text>

</text>

The equivalent circuit is:

- an ideal voltage source of value $V_{th}$;
- a series resistance $R_{th}$;
- the external load $R_L$ connected across the output terminals.

### 2.1 Finding Thevenin voltage, $V_{th}$

1. Identify the two terminals across the load.
2. Remove the load resistor, leaving the terminals open.
3. Calculate the open-circuit voltage across those terminals.

$$\boxed{V_{th}=V_{OC}}$$

Open circuit means no current flows through the removed load branch. Other parts of the circuit may still carry current.

### 2.2 Finding Thevenin resistance, $R_{th}$

For a network containing only independent sources and resistances:

1. Remove the load.
2. Deactivate all independent sources:
   - ideal voltage source → short circuit;
   - ideal current source → open circuit.
3. Find the equivalent resistance looking into the two load terminals.

$$\boxed{R_{th}=R_{\text{seen at the open load terminals}}}$$

**Important distinction:** Deactivating an ideal voltage source does not mean removing it and leaving a gap. Zero volts is a short circuit. Deactivating an ideal current source means zero current, which is an open circuit.

If dependent sources are present, keep them active. Apply a test voltage or test current at the output terminals and calculate

$$R_{th}=\frac{V_{\text{test}}}{I_{\text{test}}}.$$

This test-source method is needed because a dependent source cannot simply be switched off.

### 2.3 Connect the load again

Once $V_{th}$ and $R_{th}$ are known, reconnect $R_L$.

$$\boxed{I_L=\frac{V_{th}}{R_{th}+R_L}}$$

$$\boxed{V_L=I_LR_L=\frac{V_{th}R_L}{R_{th}+R_L}}$$

## 3. Norton's theorem

**Statement:** Any linear two-terminal network can be represented by an ideal current source $I_N$ in parallel with an equivalent resistance $R_N$.

### 3.1 Finding Norton current

Remove the load and determine the current that would flow if the output terminals were short-circuited.

$$\boxed{I_N=I_{SC}}$$

The short circuit is a calculation condition at the output terminals; do not create a physical short on a real supply or laboratory circuit.

### 3.2 Finding Norton resistance

For a linear network,

$$\boxed{R_N=R_{th}}$$

You can find it by the same resistance method used for Thevenin's theorem. With independent sources only, deactivate them and calculate the resistance seen from the output terminals.

## 4. Conversion between Thevenin and Norton forms

The two equivalents describe the same terminal behaviour.

$$\boxed{V_{th}=I_NR_N}$$

$$\boxed{I_N=\frac{V_{th}}{R_{th}}}$$

$$\boxed{R_N=R_{th}}$$

- Thevenin form: voltage source in series with resistance.
- Norton form: current source in parallel with the same resistance.

## 5. Worked example 1 — Find Thevenin and Norton equivalents

A 18 V ideal source feeds a 6 $\Omega$ resistor connected in series with the output path. A 3 $\Omega$ resistor connects the output node to the reference node. Find the Thevenin and Norton equivalents seen across the 3 $\Omega$ resistor's terminals, treating that 3 $\Omega$ resistor as the load.

**Step 1: Remove the 3 $\Omega$ load.**

The remaining circuit has an ideal 18 V source in series with 6 $\Omega$. Since the output is open, no current flows through the 6 $\Omega$ resistor, so there is no voltage drop across it.

$$\boxed{V_{th}=18\text{ V}}$$

**Step 2: Find Thevenin resistance.**

Deactivate the ideal 18 V source by replacing it with a short circuit. Looking into the load terminals, only the 6 $\Omega$ resistor remains.

$$\boxed{R_{th}=6\ \Omega}$$

**Step 3: Convert to Norton form.**

$$I_N=\frac{V_{th}}{R_{th}}=\frac{18}{6}$$

$$\boxed{I_N=3\text{ A},\quad R_N=6\ \Omega}$$

The equivalent forms are:
- Thevenin: 18 V source in series with 6 $\Omega$.
- Norton: 3 A source in parallel with 6 $\Omega$.

## 6. Worked example 2 — A network with a voltage divider

An ideal 18 V source is connected to a 6 $\Omega$ resistor in series with a 3 $\Omega$ resistor. The output terminals are across the 3 $\Omega$ resistor. Find the Thevenin and Norton equivalents seen by a load connected at those terminals.

**Step 1: Find open-circuit voltage.**

The load is not connected, but the 3 $\Omega$ resistor remains part of the original network. The two resistors form a voltage divider.

$$V_{th}=18\frac{3}{6+3}$$

$$\boxed{V_{th}=6\text{ V}}$$

**Step 2: Find Thevenin resistance.**

Deactivate the ideal 18 V source by shorting it. From the output terminals, the 6 $\Omega$ and 3 $\Omega$ resistors are now in parallel.

$$R_{th}=\frac{6(3)}{6+3}$$

$$\boxed{R_{th}=2\ \Omega}$$

**Step 3: Find Norton current.**

$$I_N=\frac{V_{th}}{R_{th}}=\frac{6}{2}$$

$$\boxed{I_N=3\text{ A}}$$

Therefore, the Norton resistance is also 2 $\Omega$.

**A common error:** When finding $R_{th}$, the original 3 $\Omega$ resistor is not removed in this example. It is part of the source network; only the external load is removed.

## 7. Maximum power transfer theorem

**Statement:** A resistive load receives maximum power from a linear DC network when its resistance equals the Thevenin resistance of the network as seen from the load terminals.

$$\boxed{R_L=R_{th}}$$

### 7.1 Derivation

The Thevenin equivalent is a source $V_{th}$ in series with $R_{th}$ and load $R_L$.

Load current:

$$I_L=\frac{V_{th}}{R_{th}+R_L}.$$

Power delivered to the load:

$$P_L=I_L^2R_L.$$

Substitute the current:

$$P_L=\frac{V_{th}^2R_L}{(R_{th}+R_L)^2}.$$

For fixed $V_{th}$ and $R_{th}$, this expression is maximum when

$$\boxed{R_L=R_{th}.}$$

At this condition,

$$I_L=\frac{V_{th}}{2R_{th}}$$

and the maximum load power is

$$\boxed{P_{\max}=\frac{V_{th}^2}{4R_{th}}.}$$

The load voltage is half of the Thevenin voltage:

$$V_L=\frac{V_{th}}{2}.$$

### 7.2 Efficiency at maximum power

At maximum power, $R_L=R_{th}$. Equal current flows through the internal resistance and load, so equal power is dissipated in each.

Thus, the fraction of source power delivered to the load is 50% in this ideal resistive model. Maximum power transfer is not the same as maximum efficiency.

## 8. Worked example 3 — Load for maximum power

A network has Thevenin equivalent $V_{th}=12$ V and $R_{th}=4\ \Omega$. Find the load resistance for maximum power and the maximum power delivered.

For maximum power,

$$R_L=R_{th}=\boxed{4\ \Omega}.$$

Maximum power:

$$P_{\max}=\frac{12^2}{4(4)}=\frac{144}{16}.$$

$$\boxed{P_{\max}=9\text{ W}}$$

Check using load current:

$$I_L=\frac{12}{4+4}=1.5\text{ A}.$$

$$P_L=I_L^2R_L=(1.5)^2(4)=9\text{ W}.$$

Both methods agree.

## 9. Worked example 4 — Power for a non-matched load

A Thevenin equivalent has $V_{th}=10$ V and $R_{th}=2\ \Omega$. A 3 $\Omega$ load is connected. Find load current, load voltage and load power. Also compare with maximum possible load power.

**Load current:**

$$I_L=\frac{10}{2+3}=\boxed{2\text{ A}}.$$

**Load voltage:**

$$V_L=I_LR_L=2(3)=\boxed{6\text{ V}}.$$

**Load power:**

$$P_L=I_L^2R_L=2^2(3)=\boxed{12\text{ W}}.$$

**Maximum possible power:**

$$P_{\max}=\frac{10^2}{4(2)}=\boxed{12.5\text{ W}}.$$

The load does not receive maximum power because $R_L=3\ \Omega$ is not equal to $R_{th}=2\ \Omega$.

## 10. Thevenin vs Norton — Comparison

| Feature | Thevenin | Norton |
|---|---|---|
| Equivalent source | Voltage source | Current source |
| Resistance connection | Series | Parallel |
| Source value | $V_{th}=V_{OC}$ | $I_N=I_{SC}$ |
| Equivalent resistance | $R_{th}$ | $R_N$ |
| Relation | $V_{th}=I_NR_N$ | $I_N=V_{th}/R_{th}$ |

## 11. Common mistakes and exam checks

1. **Removing the wrong resistor:** remove only the external load when finding $V_{th}$ or $I_N$.
2. **Forgetting internal network resistors:** retain all resistors belonging to the original source network when finding $R_{th}$.
3. **Deactivating sources incorrectly:** ideal voltage source becomes a short; ideal current source becomes an open.
4. **Switching off dependent sources:** never do this. Use a test source if dependent sources are present.
5. **Confusing open-circuit and short-circuit values:** $V_{th}$ is an open-circuit voltage; $I_N$ is a short-circuit current.
6. **Using the wrong maximum-power condition:** for a DC resistive network, $R_L=R_{th}$.
7. **Assuming maximum power means maximum efficiency:** at the matched resistive condition, the ideal model delivers 50% of generated power to the load.

## 12. Practice problems

Try each problem independently before checking the answers.

1. A network has open-circuit terminal voltage 15 V and Thevenin resistance 5 $\Omega$. Find its Norton equivalent.
2. A Norton equivalent has $I_N=4$ A and $R_N=3\ \Omega$. Find its Thevenin equivalent.
3. A Thevenin source is 20 V with series resistance 5 $\Omega$. Find the load current and load voltage when $R_L=5\ \Omega$.
4. A network has $V_{th}=24$ V and $R_{th}=6\ \Omega$. Find the load resistance for maximum power and the maximum load power.
5. A network has $V_{th}=12$ V and $R_{th}=3\ \Omega$. Find load power for $R_L=6\ \Omega$.
6. When finding Thevenin resistance, explain what happens to an ideal 10 V source and an ideal 2 A source.
7. A circuit contains a dependent source. Should it be deactivated when calculating $R_{th}$? State the appropriate method.

### Answers

1. $I_N=15/5=\boxed{3\text{ A}}$; $R_N=\boxed{5\ \Omega}$.
2. $V_{th}=4(3)=\boxed{12\text{ V}}$; $R_{th}=\boxed{3\ \Omega}$.
3. $I_L=20/(5+5)=\boxed{2\text{ A}}$; $V_L=2(5)=\boxed{10\text{ V}}$.
4. $R_L=\boxed{6\ \Omega}$; $P_{\max}=24^2/[4(6)]=\boxed{24\text{ W}}$.
5. $I_L=12/(3+6)=4/3$ A; $P_L=I_L^2R_L=\boxed{32/3\text{ W}\approx10.67\text{ W}}$.
6. Replace the ideal voltage source by a short circuit and the ideal current source by an open circuit.
7. No. Keep the dependent source active and use a test voltage or test current at the output terminals; calculate $R_{th}=V_{\text{test}}/I_{\text{test}}$.

## 13. Quick revision sheet

$$\boxed{V_{th}=V_{OC}}$$

$$\boxed{I_N=I_{SC}}$$

$$\boxed{R_{th}=R_N}$$

$$\boxed{V_{th}=I_NR_{th}}$$

$$\boxed{I_L=\frac{V_{th}}{R_{th}+R_L}}$$

$$\boxed{R_L=R_{th}\quad\text{for maximum DC resistive load power}}$$

$$\boxed{P_{\max}=\frac{V_{th}^2}{4R_{th}}}$$

## 14. Unit I checkpoint

You should now be able to:

- Explain electrical safety, earthing and protective devices.
- Use Ohm's law, KCL and KVL.
- Reduce series-parallel networks.
- Apply voltage and current division.
- Transform practical voltage and current sources.
- Apply superposition to linear circuits.
- Find Thevenin and Norton equivalents.
- Calculate the load for maximum power transfer.

**Unit I is now covered at the introductory theory-and-numerical level.** The next unit begins AC fundamentals: sinusoidal quantities, cycle, frequency, time period, phase and RMS values.
