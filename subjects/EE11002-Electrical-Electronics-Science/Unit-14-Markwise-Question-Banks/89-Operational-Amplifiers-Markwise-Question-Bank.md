# Lesson 89 — Operational Amplifiers — Markwise Question Bank

**Subject:** EE11002 — Electrical and Electronics Science  
**Purpose:** Practice questions arranged by typical mark allocation. Mark values are practice guidance, not a prediction of the actual examination paper.

## Question bank with model answers

### 1. [1 mark] What is the ideal op-amp input resistance?

Infinite.

### 2. [1 mark] Write the inverting amplifier gain.

Av=−Rf/Rin.

### 3. [2 marks] Define virtual short.

With negative feedback and linear operation, the two input-terminal voltages are approximately equal, although no physical short circuit connects them.

### 4. [2 marks] Why does an op-amp saturate?

The output demanded by the circuit exceeds the available output voltage swing set by its supply and device limitations.

### 5. [5 marks] Derive the gain of a non-inverting amplifier.

For an ideal op-amp with negative feedback, V−≈V+=Vin and input current is zero. The feedback divider gives V−=Vo Rg/(Rf+Rg). Equating to Vin gives Vo/Vin=1+Rf/Rg.

### 6. [5 marks] Explain an op-amp integrator.

An inverting op-amp with input resistor R and feedback capacitor C gives Vo(t)=−(1/RC)∫Vi(t)dt, with an initial-condition term. Practical circuits add components to limit DC drift and low-frequency saturation.

### 7. [10 marks] An inverting amplifier has Rin=10 kΩ and Rf=47 kΩ. Find gain and output for input +0.2 V. State a condition for validity.

Av=−47/10=−4.7. Vo=−4.7×0.2=−0.94 V. This assumes linear operation with negative feedback and sufficient supply/output swing.

### 8. [10 marks] A non-inverting amplifier has Rf=90 kΩ and Rg=10 kΩ. Its input is 0.25 V. Find closed-loop gain and ideal output. What practical check is required?

Av=1+90/10=10. Vo=10×0.25=2.5 V. Verify that the supply rails and output swing allow 2.5 V without clipping, and that the op-amp operates within its input common-mode range.

## Exam-writing checklist

- [ ] For 1-mark questions, give the exact definition, unit or formula.
- [ ] For 2-mark questions, make two distinct, relevant points.
- [ ] For 5-mark questions, include a labelled diagram or derivation when appropriate.
- [ ] For 10-mark numericals, write given data, formula, substitution, units and a final reasonableness check.
- [ ] State assumptions such as ideal components, balanced load, RMS values or active-region operation.

## Independent attempt

Cover the model answers and solve each question on paper first. Award marks for correct method and reasoning, not only the final number.
