# Lesson 04 — Source Transformation and Superposition Theorem

> **Unit I · Electrical Safety and DC Networks**

## 1. Linear circuits and why these methods work

A linear resistive circuit is one in which voltage and current satisfy linear relationships. For such circuits, responses scale with the applied independent sources and can be added algebraically.

Two useful analysis methods are:

1. **Source transformation:** replace a practical voltage-source form by an equivalent practical current-source form, or vice versa.
2. **Superposition:** find the contribution of each independent source separately, then add the contributions.

These methods do not remove the need for KCL, KVL and Ohm's law. They organise circuit analysis.

## 2. Practical voltage-source form

A practical voltage source consists of:
- an ideal voltage source $V_s$;
- a series resistance $R_s$.

The terminal voltage under load current $I$ is

$$V=V_s-IR_s$$

when current is delivered from the positive source terminal into the load.

## 3. Practical current-source form

A practical current source consists of:
- an ideal current source $I_s$;
- a parallel resistance $R_s$.

The equivalent source transformation is

$$\boxed{I_s=\frac{V_s}{R_s}}$$

and the resistance remains the same:

$$\boxed{R_{\text{parallel}}=R_{\text{series}}=R_s.}$$

The current-source arrow points from the negative terminal toward the positive terminal of the equivalent open-circuit voltage source. Equivalently, the open-circuit terminal voltage is $V_s=I_sR_s$ with the indicated polarity.

**Important:** the equivalence is viewed from the two external terminals. It does not mean the internal source elements are physically identical.

### Worked example 1 — Voltage source to current source

A 12 V ideal source in series with 4 $\Omega$ is transformed into its equivalent current-source form.

$$I_s=\frac{12}{4}=\boxed{3\text{ A}}.$$

The transformed circuit is a 3 A ideal current source in parallel with 4 $\Omega$.

### Worked example 2 — Current source to voltage source

A 2 A ideal current source in parallel with 5 $\Omega$ is transformed into its equivalent voltage-source form.

$$V_s=I_sR_s=2(5)=\boxed{10\text{ V}}.$$

The equivalent is a 10 V ideal voltage source in series with 5 $\Omega$, with polarity consistent with the current-source arrow.

## 4. Superposition theorem

**Statement:** In a linear circuit containing multiple independent sources, the voltage or current in any element equals the algebraic sum of the contributions produced by each independent source acting alone.

When considering one independent source:
- Replace every other **ideal independent voltage source** by a short circuit (zero voltage).
- Replace every other **ideal independent current source** by an open circuit (zero current).
- Keep dependent sources active, if present.
- Keep all resistances and other passive elements unchanged.

The theorem applies to voltage and current responses. It does **not** allow direct superposition of power, because power is nonlinear in voltage and current.

### Step-by-step method

1. Identify the branch voltage or current required.
2. Keep one independent source active.
3. Deactivate the other independent sources using the rules above.
4. Calculate the required response due to the active source.
5. Repeat for each independent source.
6. Add all signed contributions using the same reference direction or polarity.

## 5. Worked example 3 — Two voltage sources

A single loop contains a 6 $\Omega$ resistor and two ideal voltage sources opposing each other, of 18 V and 6 V. Find the loop current, taking the direction driven by the 18 V source as positive.

**Direct KVL check:**

$$18-6-6I=0$$

$$\boxed{I=2\text{ A}}.$$

**Using superposition:**

Contribution from the 18 V source alone: replace the 6 V source by a short circuit.

$$I_{18}=\frac{18}{6}=3\text{ A}.$$

Contribution from the 6 V source alone: replace the 18 V source by a short circuit. The 6 V source drives current opposite to the selected reference direction.

$$I_6=-\frac{6}{6}=-1\text{ A}.$$

Add signed contributions:

$$I=I_{18}+I_6=3-1=\boxed{2\text{ A}}.$$

Both methods agree.

## 6. Worked example 4 — Parallel branches with two sources

A node is connected to ground through a 4 $\Omega$ resistor and also through a 2 $\Omega$ resistor in series with an ideal 6 V source. The 6 V source has its positive terminal at the node-side end of the source. Find the node voltage.

Let the node voltage be $V$ relative to ground. KCL gives

$$\frac{V}{4}+\frac{V-6}{2}=0.$$

Multiply by 4:

$$V+2V-12=0.$$

$$\boxed{V=4\text{ V}}.$$

**Superposition check:**

- With the 6 V source active, there is no other independent source in this example, so the contribution is 4 V.
- Thus the total node voltage is 4 V.

This example also shows how KCL can be used directly with a chosen reference node.

## 7. Limitations and cautions

- Superposition requires a linear circuit model.
- Do not deactivate dependent sources; their values depend on circuit variables and they remain part of the model.
- An ideal voltage source set to zero volts becomes a short circuit.
- An ideal current source set to zero amperes becomes an open circuit.
- Calculate power only after finding the total voltage or current. For example, first find $V_{\text{total}}$, then use $P=V_{\text{total}}^2/R$.
- Source transformation preserves terminal behaviour, not internal construction.

## 8. Practice problems

1. Transform a 20 V source in series with 10 $\Omega$ into an equivalent current source.
2. Transform a 1.5 A source in parallel with 8 $\Omega$ into an equivalent voltage source.
3. A 10 $\Omega$ resistor is in a loop with two opposing sources of 30 V and 10 V. Find the current using superposition.
4. State how an ideal independent voltage source and an ideal independent current source are deactivated in superposition.
5. Can power contributions be added directly using superposition? Explain.

### Answers

1. $I_s=20/10=\boxed{2\text{ A}}$ in parallel with 10 $\Omega$.
2. $V_s=1.5(8)=\boxed{12\text{ V}}$ in series with 8 $\Omega$.
3. $I_{30}=30/10=3$ A; $I_{10}=-10/10=-1$ A; total $\boxed{2\text{ A}}$.
4. Independent voltage source: short circuit. Independent current source: open circuit.
5. No. Power is nonlinear. Find total voltage/current first, then calculate power.

## 9. Quick revision

$$\boxed{I_s=\frac{V_s}{R_s}}$$

$$\boxed{V_s=I_sR_s}$$

- Source transformation: same resistance, with equivalent terminal behaviour.
- Superposition: calculate each independent-source contribution separately.
- Zero ideal voltage source → short circuit.
- Zero ideal current source → open circuit.
- Add signed voltages or currents, not powers.

## 10. Next lesson

Next: Thevenin's theorem, Norton’s theorem and maximum power transfer—three central network theorems in this unit.
