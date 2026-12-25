# Lesson 101 — Three-Phase Load Analysis and Measurement Case Studies

## 1. Start by identifying the connection

For a balanced three-phase system:

| Quantity | Star (Y) | Delta (Δ) |
|---|---:|---:|
| Line voltage | \(\sqrt3V_{ph}\) | \(V_{ph}\) |
| Line current | \(I_{ph}\) | \(\sqrt3I_{ph}\) |

For either balanced connection:

\[
P=\sqrt3V_LI_L\cos\phi
\]

\[
Q=\sqrt3V_LI_L\sin\phi,\qquad S=\sqrt3V_LI_L
\]

Do not mix line quantities and phase quantities in the same formula without applying the connection relationships.

## 2. Worked case: balanced star load

A balanced star-connected load has per-phase impedance:

\[
Z_{ph}=8+j6\,\Omega
\]

It is connected to a 400 V line-to-line supply.

**Step 1 — Phase voltage**

\[
V_{ph}=\frac{400}{\sqrt3}=230.94\text{ V}
\]

**Step 2 — Impedance and phase current**

\[
|Z_{ph}|=\sqrt{8^2+6^2}=10\,\Omega
\]

\[
I_{ph}=\frac{230.94}{10}=23.094\text{ A}
\]

In star, \(I_L=I_{ph}=23.094\text{ A}\).

**Step 3 — Power factor**

\[
\cos\phi=\frac{8}{10}=0.8\text{ lagging}
\]

**Step 4 — Three-phase real power**

\[
P=\sqrt3(400)(23.094)(0.8)=12\,800\text{ W}
\]

Thus, \(P=12.8\text{ kW}\).

Check using per-phase power:

\[
P=3I_{ph}^2R=3(23.094)^2(8)\approx12\,800\text{ W}
\]

Both methods agree.

## 3. Measurement case: two-wattmeter method

For a balanced three-phase, three-wire load, the algebraic sum of the two wattmeter readings gives total real power:

\[
P=W_1+W_2
\]

For a balanced load, power factor angle can be found from:

\[
\tan\phi=\frac{\sqrt3(W_1-W_2)}{W_1+W_2}
\]

This expression assumes the conventional wattmeter polarity and ordering. If one wattmeter reads negative, retain its algebraic sign; do not add its magnitude blindly.

## 4. Troubleshooting a wrong answer

1. Check whether the given voltage is line or phase voltage.
2. Identify star or delta before calculating current.
3. Find impedance magnitude before using \(I=V/Z\).
4. Determine whether the load is inductive or capacitive.
5. Use the three-phase power equation only with consistent line quantities.

## 5. Practice

A balanced delta load has phase impedance \(20\,\Omega\) (purely resistive) and is supplied at 400 V line voltage. Find phase current, line current and total power.

**Solution:**

\[
V_{ph}=V_L=400\text{ V},\quad I_{ph}=400/20=20\text{ A}
\]

\[
I_L=\sqrt3(20)=34.64\text{ A}
\]

\[
P=3V_{ph}I_{ph}=3(400)(20)=24\,000\text{ W}
\]

**Answer:** \(I_{ph}=20\text{ A}\), \(I_L=34.64\text{ A}\), \(P=24\text{ kW}\).

**Exam takeaway:** A quick per-phase calculation is an excellent independent check on the total three-phase power.