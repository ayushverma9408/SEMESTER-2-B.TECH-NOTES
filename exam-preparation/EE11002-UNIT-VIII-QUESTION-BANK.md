# EE11002 — Unit VIII Question Bank: Basic Digital Electronics

**Scope:** Logic gates, Boolean algebra, De Morgan's theorems, 2/3/4-variable K-maps, don't-care conditions, SOP/POS, half/full adders, multiplexers, demultiplexers and combinational logic design.

**Question provenance:** All questions in this bank are original practice questions based on the repository's Unit VIII Lessons 33–42. They are not represented as verified PYQs or exact textbook exercises.

## 1. Syllabus checklist

- [ ] Identify AND, OR, NOT, NAND, NOR, XOR and XNOR gates from expressions and truth tables.
- [ ] Apply Boolean identities, absorption, distributive laws and duality.
- [ ] Apply both De Morgan theorems, including nested expressions.
- [ ] Read minterms and Gray-code K-map layouts for 2, 3 and 4 variables.
- [ ] Minimize SOP and POS expressions; use edge wrap-around and don't-cares correctly.
- [ ] Derive half-adder and full-adder truth tables and equations.
- [ ] Explain MUX/DEMUX operation, selection, equations and applications.
- [ ] Implement a Boolean function using a MUX and verify a combinational design.

## 2. Formula and concept sheet

### Gate identities

| Gate | Boolean expression | Output condition |
|---|---|---|
| NOT | $Y=\bar A$ | Inverts input |
| AND | $Y=AB$ | Both inputs 1 |
| OR | $Y=A+B$ | At least one input 1 |
| NAND | $Y=\overline{AB}$ | Not both 1 |
| NOR | $Y=\overline{A+B}$ | Both inputs 0 |
| XOR | $Y=\bar AB+A\bar B$ | Inputs differ |
| XNOR | $Y=AB+\bar A\bar B$ | Inputs equal |

NAND and NOR are universal gates. For $n$ inputs, a truth table contains $2^n$ rows.

### Boolean laws

| Law | Identities |
|---|---|
| Identity | $A+0=A$; $A\cdot1=A$ |
| Domination | $A+1=1$; $A\cdot0=0$ |
| Idempotent | $A+A=A$; $AA=A$ |
| Complement | $A+\bar A=1$; $A\bar A=0$ |
| Involution | $\bar{\bar A}=A$ |
| Absorption | $A+AB=A$; $A(A+B)=A$ |
| Distributive | $A(B+C)=AB+AC$; $A+BC=(A+B)(A+C)$ |

De Morgan:
$$\overline{A+B}=\bar A\bar B,\qquad \overline{AB}=\bar A+\bar B.$$

### K-map rules

- Gray-code order: 00, 01, 11, 10.
- Valid group sizes: 1, 2, 4, 8, 16 (within the map size).
- SOP: group 1s. POS: group 0s.
- Opposite edges wrap; diagonal cells are not adjacent.
- A group of $2^k$ cells eliminates $k$ changing variables.
- Use a don't-care only when it improves simplification; it need not be included.

### Adders

Half adder:
$$S=A\oplus B,\qquad C=AB.$$

Full adder:
$$S=A\oplus B\oplus C_{in}$$
$$C_{out}=AB+AC_{in}+BC_{in}.$$

A full adder can be built using two half adders and one OR gate.

### MUX and DEMUX

- $2^n$-to-1 MUX: $2^n$ data inputs, $n$ select lines, one output.
- 1-to-$2^n$ DEMUX: one data input, $n$ select lines, $2^n$ outputs.

2-to-1 MUX:
$$Y=\bar S I_0+SI_1.$$

1-to-2 DEMUX:
$$Y_0=D\bar S,\qquad Y_1=DS.$$

## 3. Worked examples

### Example 1 — Gate truth table

Find the output of $Y=\overline{A+B}$ for all input pairs.

| A | B | A+B | Y |
|---:|---:|---:|---:|
| 0 | 0 | 0 | 1 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 |

This is a NOR gate.

### Example 2 — Boolean simplification

Simplify $F=AB+A\bar B$.

$$F=A(B+\bar B)=A(1)=\boxed A.$$

### Example 3 — Nested De Morgan

Find the complement of $A+BC$.

$$\overline{A+BC}=\bar A\,\overline{BC}=\boxed{\bar A(\bar B+\bar C)}.$$

### Example 4 — Three-variable K-map

Simplify $F(A,B,C)=\Sigma m(1,3,5,7)$.

The minterms are 001, 011, 101 and 111. In every cell $C=1$; $A$ and $B$ vary. One group of four gives:

$$\boxed{F=C}.$$

### Example 5 — Four-variable K-map

Simplify $F(A,B,C,D)=\Sigma m(0,1,2,3,8,9,10,11)$.

Every listed minterm has $B=0$. The eight cells form a valid wrap-around group, so:

$$\boxed{F=\bar B}.$$

### Example 6 — Full adder

For $A=1$, $B=0$, $C_{in}=1$:

$$S=1\oplus0\oplus1=0,$$
$$C_{out}=0+1+0=1.$$

The output pair is $S=0$, $C_{out}=1$.

### Example 7 — MUX selection

A 4-to-1 MUX has $I_0=0,I_1=1,I_2=1,I_3=0$. For $S_1S_0=10$, input $I_2$ is selected; hence $Y=1$.

### Example 8 — MUX implementation of XOR

For $F(A,B)=\bar AB+A\bar B$, choose $A$ as select. When $A=0$, $F=B$; when $A=1$, $F=\bar B$. Connect $S=A$, $I_0=B$, $I_1=\bar B$.

## 4. Original practice questions

### A. Short questions — 2 marks each

1. Define a logic gate and state the number of possible input combinations for three binary inputs.
2. Distinguish XOR and XNOR by their output conditions.
3. Why are NAND and NOR called universal gates?
4. State both De Morgan theorems.
5. Write the absorption identities.
6. State the Gray-code order used on a four-variable K-map axis.
7. What is the difference between SOP and POS minimization?
8. Define a don't-care condition.
9. State the half-adder sum and carry equations.
10. How many select lines are required by a 32-to-1 MUX?

### B. Concept and derivation — 3–4 marks each

11. Write the combined truth table of AND, OR, NAND, NOR, XOR and XNOR.
12. Simplify $F=A+\bar AB$ using Boolean algebra.
13. Find the complement of $AB+C$ using De Morgan's theorems.
14. Explain the duality principle and find the dual of $A+0=A$.
15. Explain the K-map grouping rules, including wrap-around adjacency.
16. Compare a half adder and a full adder with truth-table-based reasoning.
17. Explain the operation of a 4-to-1 MUX and write its output equation.
18. Explain the operation of a 1-to-4 DEMUX and write its four output equations.
19. Explain why a full adder can be constructed from two half adders and an OR gate.
20. Distinguish combinational and sequential circuits.

### C. Numerical and design questions — 5 marks each

21. Simplify $F(A,B)=\Sigma m(0,2,3)$ using a two-variable K-map.
22. Simplify $F(A,B,C)=\Sigma m(0,2,4,6)$ using a three-variable K-map.
23. Minimize $F(A,B,C)=\Sigma m(1,3,5,7)$ and show the group reasoning.
24. Minimize $F(A,B,C,D)=\Sigma m(0,1,4,5)$ using a four-variable K-map.
25. For $F(A,B,C)=\Sigma m(1,3,7)$ with don't-care $d=\Sigma m(5)$, find a minimal SOP expression.
26. A function is 0 at minterms 0 and 1 and 1 at minterms 2 and 3. Obtain its minimal POS expression.
27. Derive the full-adder sum and carry equations from its truth table.
28. A 4-to-1 MUX has $I_0=1,I_1=0,I_2=1,I_3=1$. Find output for select states 00, 01, 10 and 11.
29. A 1-to-4 DEMUX has $D=1$. Find all outputs for select states 00, 01, 10 and 11.
30. Implement $F(A,B)=A\oplus B$ using a 2-to-1 MUX, stating select and data inputs.

### D. Higher-order practice — 6–8 marks each

31. Construct the truth table and derive a Boolean expression for a circuit whose output is 1 when exactly one of three inputs is 1. State a suitable simplification approach.
32. Minimize $F(A,B,C,D)=\Sigma m(0,1,2,3,8,9,10,11)$ and justify the eight-cell group.
33. Explain SOP and POS K-map procedures and show how fixed-variable literals differ.
34. Design a two-bit ripple-carry addition arrangement using full-adder stages; explain carry propagation.
35. Explain the method for implementing a three-variable Boolean function using a 4-to-1 MUX, including how the remaining variable is connected to data inputs.

### E. Rapid answer checks

36. Evaluate $1\oplus1$ and $1\odot1$ (XNOR).
37. How many cells are present in a four-variable K-map?
38. Can diagonal K-map cells be grouped?
39. When is a full-adder carry output 1?
40. What is the direction of data flow in a DEMUX?

## 5. Answer key and solution outlines

### A. Short questions

1. A gate performs a Boolean operation; three inputs give $2^3=8$ combinations.
2. XOR is 1 for unequal inputs; XNOR is 1 for equal inputs.
3. Either gate alone can be used to construct NOT, AND and OR, and therefore any Boolean function.
4. $\overline{A+B}=\bar A\bar B$ and $\overline{AB}=\bar A+\bar B$.
5. $A+AB=A$ and $A(A+B)=A$.
6. 00, 01, 11, 10.
7. SOP groups 1s and ORs product terms; POS groups 0s and ANDs sum terms.
8. An input combination for which the output is unspecified or irrelevant; it may be used as 0 or 1 to simplify.
9. $S=A\oplus B$, $C=AB$.
10. Five, since $2^5=32$.

### B. Concept and derivation

11. Use rows 00, 01, 10, 11. Outputs (AND, OR, NAND, NOR, XOR, XNOR): (0,0,1,1,0,1), (0,1,1,0,1,0), (0,1,1,0,1,0), (1,1,0,0,0,1).
12. $F=A+\bar AB=(A+\bar A)(A+B)=A+B$.
13. $\overline{AB+C}=\overline{AB}\,\bar C=(\bar A+\bar B)\bar C$.
14. Swap + with · and 0 with 1. Dual: $A\cdot1=A$.
15. Groups contain powers of two, are rectangular, use largest possible groups, cover every required 1 (SOP) or 0 (POS), allow overlap and wrap-around; no diagonal adjacency.
16. Half adder: two inputs, no carry input; full adder: three inputs including $C_{in}$. Both produce sum and carry.
17. Two select lines choose one of four data inputs; $Y=\bar S_1\bar S_0I_0+\bar S_1S_0I_1+S_1\bar S_0I_2+S_1S_0I_3$.
18. One input is routed to one of four outputs: $Y_0=D\bar S_1\bar S_0$, $Y_1=D\bar S_1S_0$, $Y_2=DS_1\bar S_0$, $Y_3=DS_1S_0$.
19. First half adder adds $A,B$; second adds the first sum and $C_{in}$; OR combines the two carry outputs.
20. Combinational output depends only on present inputs; sequential circuits also depend on stored state/history.

### C. Numerical and design

21. $m_0,m_2$ pair gives $\bar B$; $m_2,m_3$ pair gives $A$. Thus $F=\bar B+A$.
22. Minterms 0,2,4,6 all have $C=0$; $F=\bar C$.
23. All four minterms have $C=1$; $F=C$.
24. The four minterms have $A=0,C=0$; $F=\bar A\bar C$.
25. Group 1,3,5,7 using the don't-care 5; all have $C=1$. Thus $F=C$.
26. The zero group has $A=0$, giving POS term $A$; function is $F=A$.
27. Sum is 1 for odd parity: $S=A\oplus B\oplus C_{in}$. Carry is 1 when at least two inputs are 1: $C_{out}=AB+AC_{in}+BC_{in}$.
28. 00 → 1; 01 → 0; 10 → 1; 11 → 1.
29. 00 → $(1,0,0,0)$; 01 → $(0,1,0,0)$; 10 → $(0,0,1,0)$; 11 → $(0,0,0,1)$, with outputs ordered $Y_0$ to $Y_3$.
30. Select $S=A$; $I_0=B$; $I_1=\bar B$.

### D. Higher-order outlines

31. Exactly one 1 occurs at minterms 1, 2 and 4, so $F=\bar A\bar B C+\bar A B\bar C+A\bar B\bar C$. A truth table has eight rows; a three-variable K-map can show whether further grouping is possible (these three isolated 1s cannot form a pair).
32. The eight listed minterms all have $B=0$; one wrap-around group of eight gives $F=\bar B$.
33. SOP groups 1s; fixed 0 gives complemented literal and fixed 1 gives uncomplemented literal. POS groups 0s; fixed 0 gives uncomplemented literal and fixed 1 gives complemented literal.
34. Connect each stage's $C_{out}$ to the next stage's $C_{in}$; the least significant stage receives the initial carry (usually 0). The carry propagates stage by stage, causing ripple-carry delay.
35. Use two variables as select lines, e.g. $A,B$. Evaluate $F$ for AB = 00, 01, 10, 11 with the remaining variable $C$ free. Connect each resulting expression (0, 1, $C$ or $\bar C$) to $I_0$ through $I_3$ respectively.

### E. Rapid checks

36. XOR = 0; XNOR = 1.
37. 16.
38. No.
39. When at least two of $A,B,C_{in}$ are 1.
40. One-to-many.

## 6. 50-mark mock examination

**Time suggestion:** 90 minutes. **Total:** 50 marks. Original mock, not a past paper.

### Section A — Answer all (5 × 2 = 10)

1. State the output condition of XOR. (2)
2. State one De Morgan theorem. (2)
3. How many cells are in a three-variable K-map? (2)
4. Write the half-adder carry equation. (2)
5. How many select lines does an 8-to-1 MUX require? (2)

### Section B — Answer any five (5 × 4 = 20)

6. Write the truth table of NAND and NOR. (4)
7. Simplify $A+\bar AB$. (4)
8. Explain SOP and POS K-map grouping. (4)
9. Explain the difference between half adder and full adder. (4)
10. Write the truth table and equation of a 2-to-1 MUX. (4)
11. Explain the operation of a 1-to-4 DEMUX. (4)

### Section C — Answer any two (2 × 10 = 20)

12. Minimize $F(A,B,C)=\Sigma m(0,2,4,6)$ using a K-map and show all group reasoning. (10)
13. Derive full-adder sum and carry equations, and explain its implementation using two half adders. (10)
14. Explain four-variable K-map layout and minimize $F(A,B,C,D)=\Sigma m(0,1,2,3,8,9,10,11)$. (10)
15. Implement $F(A,B)=A\oplus B$ using a 2-to-1 MUX and verify its truth table. (10)

### Mock answer outline

1. 1 when inputs differ.
2. Either $\overline{A+B}=\bar A\bar B$ or $\overline{AB}=\bar A+\bar B$.
3. 8.
4. $C=AB$.
5. 3.
6. NAND: 1,1,1,0; NOR: 1,0,0,0 for input rows 00,01,10,11.
7. $A+\bar AB=A+B$.
8. SOP groups 1s; POS groups 0s; use rectangular power-of-two groups and wrap-around.
9. Half adder has no carry input; full adder includes $C_{in}$.
10. $Y=\bar SI_0+SI_1$; S=0 selects $I_0$, S=1 selects $I_1$.
11. One input routed to exactly one of four outputs by two select lines; give four output equations.
12. All minterms have $C=0$; $F=\bar C$.
13. $S=A\oplus B\oplus C_{in}$; $C_{out}=AB+AC_{in}+BC_{in}$; two half adders plus OR.
14. Gray-code axes 00,01,11,10; eight cells share $B=0$, so $F=\bar B$.
15. Select $A$, set $I_0=B$, $I_1=\bar B$; outputs for AB=00,01,10,11 are 0,1,1,0.

## 7. Common mistakes to avoid

- Treating Boolean + as ordinary arithmetic addition.
- Swapping XOR and XNOR conditions.
- Writing K-map labels in ordinary binary order instead of Gray-code order.
- Grouping diagonal cells or groups with non-power-of-two sizes.
- Forgetting edge wrap-around.
- Using SOP literal rules for POS.
- Forcing every don't-care into a group.
- Confusing MUX (many-to-one) with DEMUX (one-to-many).
- Reversing select-line order.
- Omitting the carry input of a full adder or carry propagation in multi-bit addition.

## 8. Readiness tracker

- [ ] I can complete truth tables without notes.
- [ ] I can simplify Boolean expressions and apply De Morgan correctly.
- [ ] I can solve 2-, 3- and 4-variable K-maps, including don't-cares and POS.
- [ ] I can derive and use half/full-adder equations.
- [ ] I can solve MUX/DEMUX selection questions and write output equations.
- [ ] I can implement a small Boolean function using a MUX.
- [ ] I can complete the mock within the suggested time and explain every answer.

**Practical safety note:** This bank is for theory, truth tables and paper-based logic design. Any physical circuit work must use approved low-voltage training equipment under instructor supervision.
