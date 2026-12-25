# Lesson 78 — Recurrences, Generating Functions and Catalan Connections

## 1. A recurrence is a rule plus initial values

A recurrence does not determine a unique sequence unless enough initial values are supplied.

Example:
\[
a_n=3a_{n-1},\quad a_0=2
\]
gives \(a_n=2\cdot3^n\).

## 2. Linear homogeneous recurrences

For:
\[
a_n=c_1a_{n-1}+c_2a_{n-2},
\]
try \(a_n=r^n\). The characteristic equation is:
\[
r^2-c_1r-c_2=0.
\]

Distinct roots r1,r2:
\[
a_n=Ar_1^n+Br_2^n.
\]
Repeated root r:
\[
a_n=(A+Bn)r^n.
\]

Example: \(a_n=5a_{n-1}-6a_{n-2}\), \(a_0=2,a_1=5\).
Characteristic roots 2 and 3. So \(a_n=A2^n+B3^n\).
From A+B=2 and 2A+3B=5, obtain A=1, B=1. Thus \(a_n=2^n+3^n\).

## 3. Generating functions

For sequence \(a_0,a_1,\ldots\), its ordinary generating function is:
\[
A(x)=\sum_{n\ge0}a_nx^n.
\]
Useful identities:
\[
1+x+x^2+\cdots=\frac1{1-x},\quad |x|<1,
\]
\[
\sum_{n\ge0}x^n=\frac1{1-x}.
\]
As formal power series, these identities can be used algebraically without relying on numerical convergence.

If \(a_n=1\), then \(A(x)=1/(1-x)\). If \(a_n=n\), then \(A(x)=x/(1-x)^2\).

## 4. Deriving a generating function from a recurrence

Let \(a_0=1\) and \(a_n=2a_{n-1}\) for n≥1. Then:
\[
A(x)=1+\sum_{n\ge1}2a_{n-1}x^n
=1+2xA(x).
\]
Therefore:
\[
A(x)=\frac1{1-2x}.
\]
Its coefficients are \(a_n=2^n\).

## 5. Catalan numbers

Catalan numbers count many recursively structured objects:
\[
C_n=\frac1{n+1}\binom{2n}{n}.
\]
First values:
\[
C_0=1,\ C_1=1,\ C_2=2,\ C_3=5,\ C_4=14,\ C_5=42.
\]
They count, among other things, correctly matched n pairs of parentheses and the number of full binary-tree shapes with n internal nodes.

Example: For 3 pairs of parentheses, the five valid strings are:
\[
((())),\ (()()),\ (())(),\ ()(()),\ ()()().
\]
Each has three opening and three closing parentheses, and every prefix has at least as many opening as closing parentheses.

## 6. Fibonacci sequence

\[
F_0=0,\quad F_1=1,\quad F_n=F_{n-1}+F_{n-2}.
\]
The generating function is:
\[
F(x)=\frac{x}{1-x-x^2}.
\]
The characteristic equation \(r^2-r-1=0\) has roots \((1\pm\sqrt5)/2\), giving the closed form (Binet formula).

## 7. Worked problems

**A.** Solve \(a_n=4a_{n-1}\), \(a_0=3\). Answer: \(a_n=3\cdot4^n\).

**B.** Find the first four Catalan numbers \(C_0\) through \(C_3\): 1, 1, 2, 5.

**C.** If \(A(x)=1/(1-3x)\), identify the coefficient sequence. Since \(1/(1-3x)=\sum_{n\ge0}3^nx^n\), \(a_n=3^n\).

## 8. Practice

1. Solve \(a_n=7a_{n-1}\), \(a_0=4\).
2. Solve \(a_n=6a_{n-1}-9a_{n-2}\), \(a_0=1,a_1=3\).
3. Find \(C_4\).
4. Write the generating function for the constant sequence \(a_n=5\).
5. State the Fibonacci recurrence and its two initial values.

### Answers

1. \(a_n=4\cdot7^n\).
2. Repeated root 3: \(a_n=(1+0n)3^n=3^n\); it satisfies both initial values.
3. \(C_4=\frac15\binom84=14\).
4. \(5/(1-x)\).
5. \(F_n=F_{n-1}+F_{n-2}\), \(F_0=0,F_1=1\).

## Quick revision

- Recurrence + initial conditions define the sequence.
- Characteristic roots determine the closed-form shape.
- Generating functions encode sequence coefficients.
- Catalan numbers: \(\frac1{n+1}\binom{2n}{n}\).
- Fibonacci generating function: \(x/(1-x-x^2)\).
