# Lesson 36 — Four-Variable Karnaugh Maps

## 1. Layout

A four-variable K-map has 16 cells. Use \(AB\) for rows and \(CD\) for columns. Both axes follow Gray-code order:

\[
00,\;01,\;11,\;10
\]

The cell for minterm \(m_0\) is at row \(AB=00\), column \(CD=00\); \(m_{15}\) is at row 10, column 10.

## 2. Reading a group

For each group, identify variables that remain constant.

- 16 cells: no variable remains; term is 1.
- 8 cells: one variable remains.
- 4 cells: two variables remain.
- 2 cells: three variables remain.
- 1 cell: all four variables remain.

A variable fixed at 0 appears complemented; fixed at 1 appears uncomplemented. Variables that change are removed.

## 3. Worked example

Simplify

\[
F(A,B,C,D)=\Sigma m(0,1,2,3,8,9,10,11).
\]

All listed minterms have \(B=0\). The eight cells form one valid group (the first and last row are adjacent through wrap-around). \(A,C,D\) vary, so they disappear.

\[
\boxed{F=\bar B}
\]

## 4. Another example

\[
F(A,B,C,D)=\Sigma m(0,1,4,5).
\]

The four cells have \(A=0\) and \(C=0\); \(B,D\) vary. Hence

\[
\boxed{F=\bar A\bar C}
\]

## 5. Edge adjacency

The leftmost and rightmost columns are adjacent. The top and bottom rows are adjacent. Therefore, four corner cells can form one group of four. The map is conceptually wrapped around; do not treat its boundary as a wall.

## 6. Common errors

1. Writing columns in binary order rather than Gray-code order.
2. Grouping diagonally.
3. Making groups of 3, 5 or 6 cells.
4. Keeping a variable that changes inside a group.
5. Forgetting wrap-around adjacency.
6. Making many small groups when one larger group is possible.

## 7. Practice

1. \(\Sigma m(0,1,2,3,8,9,10,11)\). **Answer:** \(\bar B\).
2. \(\Sigma m(0,1,4,5)\). **Answer:** \(\bar A\bar C\).
3. What is the largest possible group? **Answer:** 16 cells.
4. How many literals remain after a group of eight? **Answer:** One.
5. Are cells at opposite corners adjacent? **Answer:** Yes, through wrap-around, when they are part of a valid rectangular wrap-around group.

## 8. Exam checklist

Draw the 4×4 grid, label both axes 00, 01, 11, 10, place minterms, identify edge groups, maximize group sizes, and show the constant-variable reasoning for every product term.