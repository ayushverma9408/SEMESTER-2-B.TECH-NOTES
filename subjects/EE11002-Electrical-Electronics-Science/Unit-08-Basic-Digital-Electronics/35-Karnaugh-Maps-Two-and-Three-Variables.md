# Lesson 35 — Karnaugh Maps: Two and Three Variables

## 1. Why K-maps?

A Karnaugh map (K-map) is a visual method for simplifying Boolean expressions. Instead of repeatedly applying Boolean identities, we place truth-table outputs in cells and group adjacent 1s. Each group removes variables that change within it.

**Objective:** obtain a simpler expression with fewer literals and often fewer logic gates.

## 2. Minterms and cell order

For variables \(A,B\), the minterms are \(m_0=\bar A\bar B\), \(m_1=\bar AB\), \(m_2=A\bar B\), and \(m_3=AB\). A function written as \(F(A,B)=\Sigma m(1,2)\) is 1 at minterms 1 and 2.

K-map columns/rows use Gray-code order: adjacent cells differ in exactly one bit. For two variables, use rows \(A=0,1\) and columns \(B=0,1\).

For three variables, a common layout has \(A\) on rows and \(BC\) on columns ordered **00, 01, 11, 10**. Do not use ordinary binary order 00, 01, 10, 11.

## 3. Grouping rules

- Make rectangular groups containing \(1,2,4,\) or \(8\) cells.
- Make each group as large as possible.
- Every 1 must be covered at least once; overlap is allowed when it simplifies the result.
- Opposite edges wrap around and are adjacent.
- Diagonal cells are not adjacent.
- A group of \(2^k\) cells eliminates \(k\) changing variables.

## 4. Worked example

Simplify \(F(A,B)=\Sigma m(1,2,3)\).

The 1s occupy cells 01, 10 and 11.

- Pair cells 01 and 11: \(B\) stays 1, while \(A\) changes. This gives \(B\).
- Pair cells 10 and 11: \(A\) stays 1, while \(B\) changes. This gives \(A\).

Therefore,

\[
\boxed{F=A+B}
\]

The result is an OR gate.

## 5. Three-variable example

Let \(F(A,B,C)=\Sigma m(1,3,5,7)\). These minterms are 001, 011, 101 and 111. All four have \(C=1\), while \(A\) and \(B\) vary.

A group of four therefore gives

\[
\boxed{F=C}
\]

This illustrates why large groups are powerful: two variables disappear.

## 6. Quick revision

- Gray-code order ensures adjacent cells differ in one variable.
- Group sizes must be powers of two.
- Larger valid groups produce simpler terms.
- Edges wrap; corners can be adjacent through both boundaries.

## 7. Practice

1. Simplify \(F(A,B)=\Sigma m(0,1)\). **Answer:** \(\bar A\).
2. Simplify \(F(A,B)=\Sigma m(1,3)\). **Answer:** \(B\).
3. Simplify \(F(A,B,C)=\Sigma m(0,2,4,6)\). **Answer:** \(\bar C\).
4. Can diagonal cells form a group? **Answer:** No.
5. Can a cell belong to two groups? **Answer:** Yes, if overlap helps simplify the function.

## 8. Exam approach

First write the variable order and Gray-code labels. Place every minterm carefully, circle the largest possible groups, write the constant variables for each group, and finally combine the terms with OR.