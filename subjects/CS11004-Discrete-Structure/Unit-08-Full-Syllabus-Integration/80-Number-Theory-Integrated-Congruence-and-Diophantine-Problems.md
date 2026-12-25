# Lesson 80 — Number Theory: Integrated Congruence and Diophantine Problems

## 1. The GCD controls solvability

The linear congruence:
\[
ax\equiv b\pmod m
\]
has a solution exactly when \(d=\gcd(a,m)\) divides b. If it is solvable, there are exactly d incongruent solutions modulo m.

Example:
\[
6x\equiv8\pmod{14}.
\]
Here d=2 and 2 divides 8. Divide the congruence by 2:
\[
3x\equiv4\pmod7.
\]
The inverse of 3 modulo 7 is 5, so \(x\equiv20\equiv6\pmod7\). Modulo 14 the two solutions are 6 and 13.

## 2. Modular inverse

An inverse of a modulo m exists exactly when \(\gcd(a,m)=1\).

Example: Find inverse of 11 modulo 26.

Euclidean algorithm:
\[
26=2(11)+4,\quad 11=2(4)+3,\quad4=1(3)+1.
\]
Back-substitute:
\[
1=3(4)-11=3(26-2(11))-11=3(26)-7(11).
\]
Thus \(-7\equiv19\pmod{26}\) is the inverse. Check \(11(19)=209\equiv1\pmod{26}\).

## 3. Chinese Remainder Theorem

For pairwise coprime moduli, there is a unique solution modulo their product.

Solve:
\[
x\equiv2\pmod3,\quad x\equiv3\pmod5,\quad x\equiv2\pmod7.
\]
Numbers congruent to 2 mod 3 are 2,5,8,11,14,17,20,23,26,29,32,... Among these, 8 is 3 mod 5 and 1 mod 7; 23 is 3 mod 5 and 2 mod 7. Therefore:
\[
x\equiv23\pmod{105}.
\]
Check: 23 mod 3 = 2; mod 5 = 3; mod 7 = 2.

## 4. Non-coprime CRT compatibility

The pair:
\[
x\equiv a\pmod m,\quad x\equiv b\pmod n
\]
is solvable exactly when \(\gcd(m,n)\mid(a-b)\).

Example \(x\equiv1\pmod4\), \(x\equiv3\pmod6\): gcd is 2 and 2 divides −2, so compatible. Testing residues gives \(x\equiv9\pmod{12}\).

But \(x\equiv1\pmod4\), \(x\equiv2\pmod6\) is impossible: 2 does not divide \(1-2\).

## 5. Linear Diophantine equations

The equation:
\[
ax+by=c
\]
has integer solutions iff \(\gcd(a,b)\mid c\).

Example: \(15x+21y=6\). gcd is 3, which divides 6. Divide by 3:
\[
5x+7y=2.
\]
One solution is \(x=-1,y=1\), since −5+7=2. General solutions:
\[
x=-1+7t,\quad y=1-5t,\quad t\in\mathbb Z.
\]

## 6. Fermat's Little Theorem

If p is prime and p does not divide a:
\[
a^{p-1}\equiv1\pmod p.
\]
Example: \(3^{100}\pmod7\). Since \(3^6\equiv1\pmod7\), and \(100=6(16)+4\):
\[
3^{100}\equiv3^4=81\equiv4\pmod7.
\]

## 7. Practice problems

1. Solve \(8x\equiv12\pmod{20}\).
2. Find the inverse of 7 modulo 26.
3. Solve \(x\equiv1\pmod3,\ x\equiv2\pmod5\).
4. Decide whether \(12x+18y=7\) has integer solutions.
5. Find \(2^{50}\pmod{13}\).

### Answers

1. gcd(8,20)=4 divides 12. Reduce: \(2x\equiv3\pmod5\), so \(x\equiv4\pmod5\); modulo 20: 4, 9, 14, 19.
2. 15, since \(7(15)=105\equiv1\pmod{26}\).
3. \(x\equiv7\pmod{15}\).
4. No; gcd(12,18)=6 does not divide 7.
5. \(2^{12}\equiv1\pmod{13}\); 50 = 4(12)+2, so result \(2^2=4\).

## Quick revision

- \(ax\equiv b\pmod m\): solvable iff gcd(a,m) divides b.
- Inverse exists iff gcd(a,m)=1.
- CRT: check coprimality or compatibility first.
- \(ax+by=c\): integer solution iff gcd(a,b) divides c.
- Reduce exponents before computing modular powers.
