# Lesson 73 — Advanced Number Theory: Mixed Challenge Set

**Suggested time:** 70 minutes · **Marks:** 30

Attempt each problem before opening the worked solution. Write the gcd or theorem condition before applying a shortcut.

## Part A — Short problems (5 × 2 = 10)

1. Find \(\gcd(252,198)\).
2. Determine whether \(14x\equiv9\pmod{21}\) is solvable.
3. Find the inverse of 8 modulo 15.
4. Evaluate \(2^{30}\pmod7\).
5. State the compatibility condition for two congruences with possibly non-coprime moduli.

## Part B — Structured problems (2 × 5 = 10)

6. Solve \(18x\equiv12\pmod{30}\), listing all incongruent solutions modulo 30.

7. Solve the CRT system:
\[
x\equiv1\pmod4,\quad x\equiv2\pmod5,\quad x\equiv3\pmod7.
\]

## Part C — Challenge (1 × 10 = 10)

8. Solve \(24x+36y=12\) in all integers. Then explain how the gcd condition decides whether \(24x+36y=13\) has a solution.

## Worked answers

1. Euclidean algorithm: \(252=198+54\), \(198=3(54)+36\), \(54=36+18\), \(36=2(18)\). Hence gcd is 18.
2. \(\gcd(14,21)=7\), but 7 does not divide 9. No solution.
3. \(8\cdot2=16\equiv1\pmod{15}\), so inverse is 2.
4. \(2^3=8\equiv1\pmod7\), and 30 is divisible by 3. Answer: 1.
5. The residues must be congruent modulo the gcd of the two moduli.
6. Divide by 6: \(3x\equiv2\pmod5\). Inverse of 3 modulo 5 is 2, so \(x\equiv4\pmod5\). The six solutions modulo 30 are \(4,9,14,19,24,29\).
7. First combine \(x\equiv1\pmod4\) and \(x\equiv2\pmod5\), giving \(x\equiv17\pmod{20}\). Write \(x=17+20k\). Modulo 7, \(17+20k\equiv3+6k\equiv3\), so \(k\equiv0\pmod7\). Thus \(x\equiv17\pmod{140}\).
8. Divide by 12: \(2x+3y=1\). One solution is \(x=-1,y=1\), because \(-2+3=1\). All solutions:
\[
x=-1+3t,\qquad y=1-2t,\qquad t\in\mathbb Z.
\]
For right side 13, the gcd is 12, and \(12\nmid13\); therefore no integer solution.

## Error analysis

- In Question 6, the reduced modulus is \(30/6=5\), but the question asks for solutions modulo 30; there are six lifts.
- In Question 7, the combined modulus is \(4\cdot5\cdot7=140\), not 20.
- In Question 8, all solutions require a parameter; one example is not the complete answer.

## Self-check

A full-credit solution states the theorem condition, shows enough arithmetic to reproduce the result, and checks at least one final substitution.