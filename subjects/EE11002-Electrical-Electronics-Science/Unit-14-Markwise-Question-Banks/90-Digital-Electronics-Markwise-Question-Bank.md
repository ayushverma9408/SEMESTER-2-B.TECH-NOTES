# Lesson 90 — Digital Electronics — Markwise Question Bank

**Subject:** EE11002 — Electrical and Electronics Science  
**Purpose:** Practice questions arranged by typical mark allocation. Mark values are practice guidance, not a prediction of the actual examination paper.

## Question bank with model answers

### 1. [1 mark] Name the universal logic gates.

NAND and NOR.

### 2. [1 mark] How many select lines are required for an 8:1 MUX?

Three, because 2³=8.

### 3. [2 marks] State De Morgan's theorems.

(A+B)'=A'B' and (AB)'=A'+B'.

### 4. [2 marks] Differentiate minterm and maxterm.

A minterm is an AND/product term that is 1 for one input combination. A maxterm is an OR/sum term that is 0 for one input combination.

### 5. [5 marks] Explain K-map grouping rules.

Arrange cells in Gray-code order; group adjacent 1s for SOP or 0s for POS in powers of two; make groups as large as possible; edge wrapping is allowed but diagonal adjacency is not; use don't-cares only when they simplify.

### 6. [5 marks] Explain a full adder with equations.

A full adder adds A, B and carry-in. Sum S=A⊕B⊕Cin. Carry-out Cout=AB+ACin+BCin. It can be built from two half adders and an OR gate.

### 7. [10 marks] Simplify F(A,B,C)=Σm(1,3,5,7).

Minterms 1,3,5,7 are 001,011,101,111 in ABC order. In every listed minterm C=1, while A and B vary. Therefore F=C.

### 8. [10 marks] Implement F(A,B,C)=Σm(0,2,5,7) using a 4:1 MUX with A and B as select lines (A is the MSB). Determine I0 to I3 as functions of C.

For AB=00, minterms 0 and 1 give outputs 1,0 as C changes, so I0=C'. For AB=01, minterms 2 and 3 give 1,0, so I1=C'. For AB=10, minterms 4 and 5 give 0,1, so I2=C. For AB=11, minterms 6 and 7 give 0,1, so I3=C. Thus I0=C', I1=C', I2=C, I3=C.

## Exam-writing checklist

- [ ] For 1-mark questions, give the exact definition, unit or formula.
- [ ] For 2-mark questions, make two distinct, relevant points.
- [ ] For 5-mark questions, include a labelled diagram or derivation when appropriate.
- [ ] For 10-mark numericals, write given data, formula, substitution, units and a final reasonableness check.
- [ ] State assumptions such as ideal components, balanced load, RMS values or active-region operation.

## Independent attempt

Cover the model answers and solve each question on paper first. Award marks for correct method and reasoning, not only the final number.
