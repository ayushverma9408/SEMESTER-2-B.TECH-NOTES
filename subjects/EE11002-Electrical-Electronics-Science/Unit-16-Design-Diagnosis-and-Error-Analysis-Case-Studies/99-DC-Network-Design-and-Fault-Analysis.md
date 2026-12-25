# Lesson 99 — DC Network Design and Fault Analysis

## 1. A reliable method for analysing a DC network

When a circuit looks complicated, do not immediately combine resistors. First identify:

1. The source voltage and its polarity.
2. The reference node (usually ground).
3. The load terminals and the quantity being asked.
4. Which elements are in series, parallel, or neither.
5. Whether the question asks for normal operation or a fault condition.

For a linear resistive network, Thevenin's theorem is especially useful when the load changes repeatedly.

## 2. Worked design case: choosing a load

A 18 V ideal source feeds a 2 kΩ resistor \(R_1\), followed by an output node. A 4 kΩ resistor \(R_2\) connects that node to ground. A load \(R_L=4\text{ k}\Omega\) is connected across the output.

**Step 1 — Find the open-circuit output voltage.**

Remove \(R_L\). The remaining 2 kΩ and 4 kΩ resistors form a divider:

\[
V_{th}=18\left(\frac{4}{2+4}\right)=12\text{ V}
\]

**Step 2 — Find Thevenin resistance.**

Deactivate the ideal voltage source by replacing it with a short circuit:

\[
R_{th}=R_1\parallel R_2
=\frac{2\times4}{2+4}
=1.333\text{ k}\Omega
\]

**Step 3 — Reconnect the load.**

\[
I_L=\frac{V_{th}}{R_{th}+R_L}
=\frac{12}{1.333+4}\text{ mA}
=2.25\text{ mA}
\]

\[
V_L=I_LR_L=2.25\times4=9\text{ V}
\]

The load receives 9 V, not 12 V, because it draws current and causes a voltage drop across \(R_{th}\).

## 3. Fault-analysis case

Suppose the load voltage is measured as 0 V.

- **Possible shorted load:** the output is pulled close to ground; source current may rise.
- **Open series resistor \(R_1\):** the source is disconnected from the output; with the load connected, the output is approximately 0 V.
- **Open load:** the load current is zero, but the unloaded output can still be 12 V.
- **Incorrect ground/reference:** measurements may appear inconsistent even when the circuit itself is intact.

A measurement should be interpreted alongside the circuit topology. A single voltage reading rarely identifies a unique fault.

## 4. Common reasoning errors

| Incorrect approach | Correct approach |
|---|---|
| Treating \(R_1\) and \(R_2\) as series after attaching \(R_L\) | \(R_2\) and \(R_L\) are parallel; use the Thevenin equivalent when convenient |
| Finding \(R_{th}\) while leaving an ideal voltage source active | Deactivate independent sources correctly |
| Assuming an open load means zero output voltage | Open load means zero load current; output voltage may remain non-zero |
| Confusing mA and A | Convert units before substituting |

## 5. Practice

A 20 V source feeds a 5 kΩ series resistor and a 5 kΩ shunt resistor. A 5 kΩ load is connected across the shunt resistor. Find \(V_{th}\), \(R_{th}\), load current and load voltage.

**Answer:** \(V_{th}=10\text{ V}\), \(R_{th}=2.5\text{ k}\Omega\), \(I_L=1.333\text{ mA}\), \(V_L=6.667\text{ V}\).

## 6. Safety and simulation note

Treat fault cases as paper analysis or low-voltage circuit simulation. Do not troubleshoot live mains equipment; practical electrical fault-finding requires isolation, suitable instruments and qualified supervision.

**Exam takeaway:** Draw the equivalent circuit first, state the source-deactivation rule, show units, and verify the final result using KCL or a voltage-divider check.