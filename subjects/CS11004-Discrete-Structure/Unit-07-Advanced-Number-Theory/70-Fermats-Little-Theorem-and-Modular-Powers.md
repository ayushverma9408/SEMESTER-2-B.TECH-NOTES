# Lesson 70 — Fermat's Little Theorem and Modular Powers

## 1. Fermat's Little Theorem (FLT)

If \(p\) is prime and \(p\nmid a\), then
\[
a^{p-1}\equiv1\pmod p.
\]
An equivalent form, valid for every integer \(a\), is \(a^p\equiv a\pmod p\).

FLT is useful for reducing large exponents modulo a prime.

## 2. Worked example: a large power

Find \(3^{100}\pmod7\).

Since 7 is prime and 7 does not divide 3:
\[
3^6\equiv1\pmod7.
\]
Write \(100=6(16)+4\). Then
\[
3^{100}\equiv(3^6)^{16}3^4\equiv3^4=81\equiv\boxed{4}\pmod7.
\]

## 3. Modular inverse using FLT

If \(p\) is prime and \(p\nmid a\), then
\[
a^{p-2}\equiv a^{-1}\pmod p.
\]

For example, the inverse of 3 modulo 7 is \(3^5\pmod7\). Since \(3^3=27\equiv6\), \(3^5\equiv3^3\cdot3^2\equiv6\cdot2=12\equiv5\). Thus the inverse is 5.

## 4. Repeated squaring

For large exponents, calculate powers by squaring:
\[
a^2,\ a^4,\ a^8,\ a^{16},\ldots
\]
Reduce modulo \(m\) after every multiplication to keep numbers small.

Example: find \(2^{13}\pmod7\).
- \(2^1\equiv2\)
- \(2^2\equiv4\)
- \(2^4\equiv16\equiv2\)
- \(2^8\equiv4\)
- \(2^{13}=2^8\cdot2^4\cdot2\equiv4\cdot2\cdot2=16\equiv2\pmod7\).

## 5. Conditions matter

Do not apply the exponent reduction \(a^{p-1}\equiv1\) when \(p\) is composite or when \(p\mid a\). For a composite modulus, other results may apply, but FLT in this form is not justified.

## Practice

1. Find \(2^{20}\pmod5\).
2. Find \(5^{30}\pmod{11}\).
3. Find the inverse of 4 modulo 7 using FLT.
4. State the prime and coprimality conditions for the standard FLT form.

### Answers

1. \(2^4\equiv1\pmod5\); \(20\) is a multiple of 4, so answer 1.
2. \(5^{10}\equiv1\pmod{11}\); \(5^{30}\equiv1\).
3. \(4^5\equiv2\pmod7\), so the inverse is 2.
4. The modulus \(p\) must be prime and \(p\nmid a\).

## Exam method

Check the conditions first, reduce the exponent using \(p-1\), and perform the final small modular power carefully.