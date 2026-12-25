# Lesson 83 — DC Networks — 1, 2, 5 and 10 Mark Question Bank

**Subject:** EE11002 — Electrical and Electronics Science  
**Purpose:** Practice questions arranged by typical mark allocation. Mark values are practice guidance, not a prediction of the actual examination paper.

## Question bank with model answers

### 1. [1 mark] Define node.

A node is a point or continuous conducting region at which two or more circuit elements are connected.

### 2. [1 mark] State Ohm's law.

For an ohmic conductor at constant physical conditions, voltage is proportional to current: V=IR.

### 3. [2 marks] Differentiate KCL and KVL.

KCL applies conservation of charge at a node: algebraic current sum is zero. KVL applies conservation of energy around a closed loop: algebraic voltage sum is zero.

### 4. [2 marks] Why is a voltmeter connected in parallel?

It measures the potential difference across an element. Its high resistance minimises the current it draws and hence minimises circuit disturbance.

### 5. [5 marks] Explain source transformation.

A voltage source V in series with R is externally equivalent to a current source I=V/R in parallel with the same R. The reverse transformation uses V=IR. Equivalence is valid at the external terminals; show the polarity/current direction and preserve the resistance.

### 6. [5 marks] Outline the steps for Thevenin equivalent.

Remove the load; calculate open-circuit terminal voltage Vth; deactivate independent sources and find resistance seen at the terminals (keep dependent sources active); replace the original network by Vth in series with Rth; reconnect the load and calculate the required quantity.

### 7. [10 marks] A 12 V ideal source feeds a 4 Ω resistor in series with a parallel combination of 6 Ω and 3 Ω. Find the total current, parallel-branch voltage, and current in each branch.

Parallel equivalent = (6×3)/(6+3)=2 Ω. Total resistance=4+2=6 Ω. Source current=12/6=2 A. Voltage across parallel pair=2×2=4 V. Current through 6 Ω=4/6=2/3 A; through 3 Ω=4/3 A. Check: 2/3+4/3=2 A.

### 8. [10 marks] A Thevenin source has Vth=18 V and Rth=6 Ω. A load RL is connected. Find RL for maximum power and the maximum load power. Also state the efficiency at this operating point in the ideal resistive model.

Maximum power occurs at RL=Rth=6 Ω. Pmax=Vth²/(4Rth)=18²/(24)=13.5 W. At matching, equal power is dissipated in Rth and RL, so efficiency from the Thevenin source resistance model is 50%.

## Exam-writing checklist

- [ ] For 1-mark questions, give the exact definition, unit or formula.
- [ ] For 2-mark questions, make two distinct, relevant points.
- [ ] For 5-mark questions, include a labelled diagram or derivation when appropriate.
- [ ] For 10-mark numericals, write given data, formula, substitution, units and a final reasonableness check.
- [ ] State assumptions such as ideal components, balanced load, RMS values or active-region operation.

## Independent attempt

Cover the model answers and solve each question on paper first. Award marks for correct method and reasoning, not only the final number.
