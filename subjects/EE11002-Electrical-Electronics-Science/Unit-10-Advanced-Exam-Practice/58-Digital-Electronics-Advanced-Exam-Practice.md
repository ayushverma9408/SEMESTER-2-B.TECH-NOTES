# Lesson 58 — Digital Electronics: Advanced Exam Practice

**Level:** Challenging · **Focus:** Boolean minimisation, K-maps, MUX implementation and adders

## 1. K-map reminders

- Use Gray-code ordering: \(00,01,11,10\).
- Groups contain \(1,2,4,8,\ldots\) adjacent cells.
- Groups may wrap around edges; diagonal cells are not adjacent.
- For SOP, group 1s; for POS, group 0s.
- Use don't-cares only when they help simplify the expression.

## 2. Worked problem A — Four-variable K-map result (5 marks)

Simplify:

\[
F(A,B,C,D)=\Sigma m(0,2,8,10,12,14)
\]

Minterms 0, 2, 8 and 10 form a group of four where \(B=0,D=0\), giving \(B'D'\). Minterms 8, 10, 12 and 14 form a group of four where \(A=1,D=0\), giving \(AD'\).

Therefore:

\[
\boxed{F=B'D'+AD'=D'(A+B')}
\]

**Verification:** The expression is 1 exactly for the listed minterms: when \(D=0\), either \(A=1\) or \(B=0\).

## 3. Worked problem B — Implement a function using a 4:1 MUX (5 marks)

Implement \(F(A,B,C)=\Sigma m(1,2,6,7)\) using \(A,B\) as select lines. For each select combination, inspect the two minterms corresponding to \(C=0,1\).

| \(AB\) | \(F\) at \(C=0\) | \(F\) at \(C=1\) | MUX input |
|---|---:|---:|---|
| 00 | 0 | 1 | \(I_0=C\) |
| 01 | 1 | 0 | \(I_1=C'\) |
| 10 | 0 | 0 | \(I_2=0\) |
| 11 | 1 | 1 | \(I_3=1\) |

Thus connect \(I_0=C\), \(I_1=C'\), \(I_2=0\), \(I_3=1\). This table method avoids guessing the data inputs.

## 4. Worked problem C — Full-adder carry (5 marks)

A full adder has inputs \(A,B,C_{in}\).

\[
S=A\oplus B\oplus C_{in}
\]

\[
C_{out}=AB+AC_{in}+BC_{in}
\]

For \(A=1,B=0,C_{in}=1\):

\[
S=1\oplus0\oplus1=0,\quad C_{out}=1
\]

The binary sum is \(10_2\), which equals decimal 2.

## 5. Exam practice

**Q1 (2 marks).** Simplify \(AB+AB'\).  
**Answer:** \(A(B+B')=A\).

**Q2 (5 marks).** A 2:1 MUX has \(I_0=0\), \(I_1=1\), and select \(S=A\). Find output.  
**Answer:** \(Y=A'I_0+AI_1=A\).

**Q3 (5 marks).** Explain why Gray-code order is used in K-maps.  
**Answer:** Adjacent cells must differ in exactly one variable so that grouping eliminates that variable.

## Common traps

- Treating diagonal K-map cells as adjacent.
- Writing binary order 00,01,10,11 instead of Gray order.
- Reversing MUX select-bit significance.
- Confusing sum and carry outputs of a full adder.
