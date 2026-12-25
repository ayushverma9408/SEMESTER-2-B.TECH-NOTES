# Lesson 67 — Linear Congruences and Solution Conditions

## 1. What does a linear congruence mean?

A congruence
\[
ax\equiv b\pmod m
\]
asks for integers \(x\) whose value \(ax-b\) is divisible by \(m\).

For example, \(3x\equiv2\pmod7\) asks when \(3x\) leaves remainder 2 after division by 7.

## 2. The existence condition

Let \(d=\gcd(a,m)\). The congruence
\[
ax\equiv b\pmod m
\]
has a solution **if and only if** \(d\mid b\).

When solutions exist, there are exactly \(d\) incongruent solutions modulo \(m\).

This condition should be checked before trying to find an inverse. An inverse of \(a\) modulo \(m\) exists only when \(\gcd(a,m)=1\).

## 3. Worked example: a congruence with two solutions

Solve
\[
6x\equiv8\pmod{14}.
\]

First, \(d=\gcd(6,14)=2\), and \(2\mid8\), so solutions exist. Divide the entire congruence by 2:
\[
3x\equiv4\pmod7.
\]
The inverse of 3 modulo 7 is 5, because \(3\cdot5=15\equiv1\pmod7\). Hence
\[
x\equiv5\cdot4=20\equiv6\pmod7.
\]
Modulo 14, this gives two solutions:
\[
\boxed{x\equiv6,\ 13\pmod{14}}.
\]
Check: \(6(6)=36\equiv8\pmod{14}\), and \(6(13)=78\equiv8\pmod{14}\).

## 4. Worked example: no solution

Solve \(8x\equiv5\pmod{12}\).

Here \(\gcd(8,12)=4\), but 4 does not divide 5. Therefore there is **no solution**.

## 5. A practical solving algorithm

1. Compute \(d=\gcd(a,m)\).
2. If \(d\nmid b\), stop: no solution.
3. Divide \(a,b,m\) by \(d\).
4. Find the inverse of the reduced coefficient modulo the reduced modulus.
5. Obtain one residue modulo \(m/d\).
6. List its \(d\) distinct lifts modulo \(m\).

## Practice

1. Solve \(4x\equiv8\pmod{12}\).
2. Determine whether \(10x\equiv7\pmod{15}\) has a solution.
3. Solve \(5x\equiv3\pmod8\).
4. State the condition for \(ax\equiv b\pmod m\) to be solvable.

### Answers

1. Divide by 4: \(x\equiv2\pmod3\). Thus modulo 12, \(x\equiv2,5,8,11\).
2. \(\gcd(10,15)=5\), and \(5\nmid7\); no solution.
3. The inverse of 5 modulo 8 is 5, so \(x\equiv15\equiv7\pmod8\).
4. \(\gcd(a,m)\) must divide \(b\).

## Common mistakes

- Trying to invert a coefficient that is not coprime to the modulus.
- Dividing a congruence without dividing the modulus too.
- Reporting only one solution when \(d>1\).
- Forgetting that residues must be listed modulo the original modulus.