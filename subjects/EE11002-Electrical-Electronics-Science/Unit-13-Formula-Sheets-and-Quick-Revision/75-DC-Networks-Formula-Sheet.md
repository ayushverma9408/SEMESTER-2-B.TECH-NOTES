# Lesson 75 — DC Networks — Formula Sheet and Concept Checks

**Subject:** EE11002 — Electrical and Electronics Science  
**Use:** Last-minute revision and formula verification. Formulae are accompanied by assumptions and conceptual checks; they are not a substitute for the derivations in earlier lessons.

## Core quantities

- Current: $I=Q/t$ for constant current; unit ampere (A).
- Ohm's law: $V=IR$ for an ohmic element under fixed physical conditions.
- Power: $P=VI=I^2R=V^2/R$ for a resistor.
- Energy: $W=Pt$; electrical energy is commonly billed in kWh.

## Series and parallel networks

- Series resistance: $R_{eq}=R_1+R_2+\cdots+R_n$.
- Parallel resistance: $1/R_{eq}=1/R_1+1/R_2+\cdots+1/R_n$.
- Two parallel resistors: $R_{eq}=R_1R_2/(R_1+R_2)$.
- Voltage divider: $V_k=V_s R_k/(\sum R_i)$ for series resistors.
- Current divider for two parallel branches: $I_1=I_T R_2/(R_1+R_2)$.

## Network theorems

- KCL: algebraic sum of currents at a node is zero.
- KVL: algebraic sum of voltages around a closed loop is zero.
- Superposition: calculate each independent source's contribution separately, then algebraically add the responses. Deactivate other independent voltage sources by shorting and independent current sources by opening. Do not superpose power directly.
- Thevenin: replace a linear two-terminal network by $V_{th}$ in series with $R_{th}$; $V_{th}$ is open-circuit voltage.
- Norton: $I_N=V_{th}/R_{th}$ and $R_N=R_{th}$.
- Maximum power transfer for a DC resistive network: $R_L=R_{th}$ and $P_{L,max}=V_{th}^2/(4R_{th})$.

## Concept checks

1. If a resistor doubles at fixed voltage, what happens to power? It halves because $P=V^2/R$.
2. Why is an ideal ammeter placed in series? Its very low resistance minimises disturbance to branch current.
3. Why is an ideal voltmeter placed in parallel? Its very high resistance draws negligible current.
4. Can superposition be applied directly to $I^2R$ power? No; find the total voltage or current first, then calculate power.
5. With dependent sources present, should they be deactivated while finding $R_{th}$? No; keep dependent sources active and use a suitable test source if needed.

## Exam traps

- State a consistent current/voltage sign convention before writing KCL/KVL.
- Do not confuse open-circuit voltage with short-circuit current.
- Check whether the load is included or removed when finding $V_{th}$.
- Maximum power transfer is not maximum efficiency; ideal matched resistive transfer has 50% efficiency.

## Revision routine

- [ ] Rewrite the formulae from memory and define every symbol.
- [ ] State the assumptions under which each formula is valid.
- [ ] Solve one numerical problem without looking at the worked examples.
- [ ] Explain the concept checks aloud and correct any uncertain answer.
