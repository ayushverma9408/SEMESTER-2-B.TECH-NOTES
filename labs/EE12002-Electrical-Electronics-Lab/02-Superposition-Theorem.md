# Experiment 2 — Verification of the Superposition Theorem

## Aim
To verify that, in a linear DC network containing multiple independent sources, the current or voltage in a branch equals the algebraic sum of the contributions produced by each independent source acting alone.

## Apparatus
DC supplies, resistors, breadboard/trainer board, digital multimeter, leads and switch.

## Theory
For a linear network, the response \(x\) (a branch voltage or current) is
\[
x=x_1+x_2+\cdots+x_n,
\]
where \(x_k\) is the response due to source \(k\) acting alone, with all other independent sources deactivated.

- Ideal independent voltage source deactivated: replace by a short circuit.
- Ideal independent current source deactivated: replace by an open circuit.
- Dependent sources, if any, remain active.
- Superposition applies to voltages and currents, not directly to power, because power is nonlinear in voltage/current.

For a chosen reference direction, contributions can be positive or negative. Add them algebraically, not merely by adding magnitudes. Keep the selected response type and units fixed throughout the experiment.

## Circuit concept
Use the instructor-provided linear resistive network with at least two independent DC sources and one selected branch as the response branch. Mark a reference direction for the branch current before taking readings.

## Procedure
1. With supply OFF, assemble the circuit and verify every connection against the lab diagram.
2. Energize all sources and measure the selected branch current (or voltage), recording its sign relative to the marked reference.
3. Switch OFF. Keep source 1 active and deactivate every other independent source using the correct equivalent (short for ideal voltage source, open for ideal current source).
4. Energize source 1 alone and record the signed branch response \(x_1\).
5. Switch OFF and repeat for each remaining independent source to obtain \(x_2,\ldots,x_n\).
6. Add the individual responses algebraically and compare the sum with the all-sources response.
7. Restore the original circuit and leave the equipment in the prescribed safe state.

## Observation table

Select either the **voltage** table or the **current** table for the same response branch. Do not combine the two quantities in one algebraic sum.

**Option A — branch voltage response**

| Condition | Signed branch voltage (V) |
|---|---:|
| All independent sources active, measured | |
| Source 1 alone: \(V_1\) | |
| Source 2 alone: \(V_2\) | |
| Source 3 alone: \(V_3\), if present | |
| Predicted sum: \(\sum V_k\) | |
| Difference: measured − predicted | |

**Option B — branch current response**

| Condition | Signed branch current (mA) |
|---|---:|
| All independent sources active, measured | |
| Source 1 alone: \(I_1\) | |
| Source 2 alone: \(I_2\) | |
| Source 3 alone: \(I_3\), if present | |
| Predicted sum: \(\sum I_k\) | |
| Difference: measured − predicted | |

## Calculations
For \(n\) independent sources, choose **one response quantity** (either a branch current or a branch voltage) and keep the same reference direction/polarity in every trial:
\[
x_{predicted}=\sum_{k=1}^{n}x_k.
\]
For three sources, for example:
\[
x_{predicted}=x_1+x_2+x_3.
\]
Here \(x_k\) is the signed contribution from source \(k\) acting alone. Do not add a voltage contribution to a current contribution. Compare the predicted sum with the measured response when all sources are active:
\[
\Delta x=x_{all,measured}-x_{predicted}.
\]
If a percentage difference is required, calculate it only when the predicted value is safely non-zero:
\[
\%\text{ difference}=\frac{|\Delta x|}{|x_{predicted}|}\times100\%.
\]
When \(x_{predicted}=0\) or is close to zero, report the absolute difference \(|\Delta x|\) instead.

**Numerical consistency check (illustrative only):** suppose the signed contributions to one selected branch current are \(x_1=+20\,mA\), \(x_2=-5\,mA\), and \(x_3=+3\,mA\). Then
\[
x_{predicted}=20-5+3=18\,mA.
\]
If the measured all-source current is \(+17.8\,mA\), the absolute difference is \(|17.8-18|=0.2\,mA\), and the percentage difference is
\[
\frac{0.2}{18}\times100\%\approx1.11\%.
\]
The negative sign is essential: adding magnitudes would incorrectly give \(28\,mA\). These are example numbers, not expected lab readings.

## Expected verification
The algebraic sum of individual source contributions should be close to the response measured with all sources active. The comparison is valid only when every contribution refers to the same branch quantity, reference direction and unit.

## Precautions and common errors
- Switch OFF before reconfiguring the network.
- Do not replace a deactivated ideal voltage source with an open circuit.
- Do not replace a deactivated ideal current source with a short circuit.
- Maintain the same reference direction for every reading.
- Do not apply superposition directly to power; calculate power only after obtaining the total voltage/current.

## Viva questions
1. State the superposition theorem.
2. Why does superposition require a linear network?
3. How is an ideal current source deactivated?
4. Why are dependent sources not deactivated?
5. Can power be superposed? Explain.
6. Why can one contribution have a negative sign?
7. Name one other theorem used to simplify linear DC networks.

## Result
The superposition theorem was [verified/not verified]. Attach signed observations and compare the algebraic sum with the all-source response.

## Circuit diagram — source-by-source method

A generic two-source, common-reference network is shown below. Each ideal voltage source feeds the load node through its own series resistance; the source negative terminals share the reference node. It illustrates source deactivation, not a prescribed lab wiring layout.

```text
       R1
 +V1 ─/\/\/──┐
  0V ────────┤
             ├────● v ───[ R_L ]─── 0V
       R2    │
 +V2 ─/\/\/──┘
  0V ────────┘
```

When considering **V1 alone**, replace the ideal independent V2 voltage source with a short circuit. When considering **V2 alone**, short the ideal independent V1 voltage source. Keep all resistors and the selected response reference direction unchanged. The sketch is a conceptual topology; use your instructor's exact network for wiring.

## Visual check — algebraic addition

```text
Response due to V1:       x1  ───────►
Response due to V2:       x2  ◄────
Algebraic total:        x1 + x2 ───►
```

The arrows illustrate signed contributions only. They are not measured waveform plots. If a contribution opposes the chosen reference direction, enter it as negative before summing.
