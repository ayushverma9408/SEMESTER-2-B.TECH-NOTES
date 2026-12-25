# Lesson 114 — Digital Logic K-Map and MUX Design Masterclass

## Problem 1 — Simplify using Boolean algebra

\[
F=A'B+AB
\]

Factor \(B\):

\[
F=B(A'+A)=B
\]

The output depends only on \(B\).

## Problem 2 — Three-variable minterm simplification

\[
F(A,B,C)=\Sigma m(1,3,5,7)
\]

Using variable order \(ABC\), the minterms are 001, 011, 101 and 111. In every row \(C=1\), so:

\[
\boxed{F=C}
\]

This is also the result obtained by grouping all four corresponding adjacent cells in a three-variable K-map.

## Problem 3 — Implement with a 4:1 MUX

Implement \(F(A,B,C)=A\oplus B\) using a 4:1 MUX with \(A,B\) as select lines, where \(S_1=A\) and \(S_0=B\).

Evaluate the function for each select combination:

| \(AB\) | \(A\oplus B\) | MUX input |
|---|---:|---|
| 00 | 0 | \(I_0=0\) |
| 01 | 1 | \(I_1=1\) |
| 10 | 1 | \(I_2=1\) |
| 11 | 0 | \(I_3=0\) |

Therefore connect \(I_0=0\), \(I_1=1\), \(I_2=1\), \(I_3=0\). The MUX output is \(A\oplus B\).

## Problem 4 — Full-adder equations

For inputs \(A,B,C_{in}\):

\[
S=A\oplus B\oplus C_{in}
\]

\[
C_{out}=AB+AC_{in}+BC_{in}
\]

The carry is 1 whenever at least two of the three inputs are 1. This majority interpretation is a useful check on the carry truth table.

## Common K-map and MUX errors

- Gray-code order is 00, 01, 11, 10, not ordinary binary order.
- Edge cells of a K-map are adjacent through wraparound.
- A group must contain \(1,2,4,8,\ldots\) cells.
- Clearly label the MUX select-bit order before mapping data inputs.
- Distinguish sum output from carry output in a full adder.

## Practice

A function is \(F(A,B,C)=\Sigma m(0,2,4,6)\). Simplify and state its value for \(ABC=101\).

**Answer:** \(F=C'\); for 101, \(C=1\), so \(F=0\).