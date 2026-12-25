# Lesson 68 — Modular Inverses and Extended Euclid Applications

## 1. Modular inverse

An integer \(a^{-1}\) is the inverse of \(a\) modulo \(m\) if
\[
aa^{-1}\equiv1\pmod m.
\]

It exists exactly when
\[
\gcd(a,m)=1.
\]

For example, the inverse of 7 modulo 26 is 15 because \(7\cdot15=105=4(26)+1\).

## 2. Finding an inverse using Extended Euclid

The extended Euclidean algorithm finds integers \(u,v\) satisfying
\[
au+mv=\gcd(a,m).
\]
If the gcd is 1, then \(au+mv=1\), so \(u\) is an inverse of \(a\) modulo \(m\).

### Worked example: inverse of 17 modulo 43

Euclidean algorithm:
\[
43=2(17)+9,\quad17=1(9)+8,\quad9=1(8)+1.
\]
Back-substitute:
\[
1=9-8=9-(17-9)=2(9)-17
\]
\[
=2(43-2(17))-17=2(43)-5(17).
\]
Thus \(-5\) is an inverse modulo 43. Its least nonnegative residue is
\[
\boxed{38}.
\]
Check: \(17\cdot38=646=15(43)+1\).

## 3. Solving an equation using the inverse

Solve \(17x\equiv8\pmod{43}\).

Multiply both sides by 38:
\[
x\equiv38\cdot8=304\equiv\boxed{4}\pmod{43}.
\]
Check: \(17\cdot4=68\equiv25\), not 8 — this indicates an arithmetic slip if the product is reduced incorrectly. Recalculate: \(38\cdot8=304\), and \(304-7(43)=3\). Therefore the correct solution is
\[
\boxed{x\equiv3\pmod{43}},
\]
and indeed \(17\cdot3=51\equiv8\pmod{43}\).

**Lesson:** Always substitute the final residue into the original congruence.

## 4. Inverse existence: quick examples

- Modulo 9, 2 has an inverse because \(\gcd(2,9)=1\); inverse is 5.
- Modulo 9, 6 has no inverse because \(\gcd(6,9)=3\).
- Modulo 11, 10 is its own inverse because \(10\cdot10=100\equiv1\pmod{11}\).

## 5. Practice

1. Find the inverse of 3 modulo 11.
2. Find the inverse of 11 modulo 26.
3. Solve \(7x\equiv5\pmod{12}\).
4. Explain why 6 has no inverse modulo 15.

### Answers

1. 4, since \(3\cdot4=12\equiv1\pmod{11}\).
2. 19, since \(11\cdot19=209=8(26)+1\).
3. Inverse of 7 modulo 12 is 7; \(x\equiv35\equiv11\pmod{12}\).
4. \(\gcd(6,15)=3\ne1\).

## Exam checklist

State the gcd condition, show the Bézout identity, reduce the inverse to the required residue, and verify the result.