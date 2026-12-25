# Lesson 63 — Rings, Integral Domains and Fields

## 1. Why more than one operation?

A group studies one operation. Rings and fields study two operations, usually called addition and multiplication.

A **ring** \(R\) has:
- an abelian group \((R,+)\);
- an associative multiplication;
- distributive laws:
\[
a(b+c)=ab+ac,\qquad (a+b)c=ac+bc.
\]

Many courses define rings with a multiplicative identity \(1\); check the convention used in your class. When the multiplication is commutative, it is a commutative ring.

## 2. Familiar examples

- \(\mathbb Z\): commutative ring with identity.
- \(\mathbb Q,\mathbb R,\mathbb C\): fields.
- Integers modulo \(n\), written \(\mathbb Z_n\): a commutative ring.

## 3. Zero divisors

A nonzero element \(a\) is a zero divisor if there is a nonzero \(b\) such that \(ab=0\).

In \(\mathbb Z_6\),
\[
2\cdot3=6\equiv0\pmod6.
\]
Both 2 and 3 are nonzero modulo 6, so they are zero divisors.

This shows why cancellation can fail in modular arithmetic.

## 4. Integral domains

An integral domain is a commutative ring with identity \(1\ne0\) and no zero divisors.

For a positive integer \(n\), \(\mathbb Z_n\) is an integral domain exactly when \(n\) is prime.

Examples:
- \(\mathbb Z_5\): integral domain.
- \(\mathbb Z_8\): not an integral domain, since \(2\cdot4\equiv0\pmod8\).

## 5. Fields

A field is a commutative ring with identity in which every nonzero element has a multiplicative inverse.

Thus every field is an integral domain, but not every integral domain is a field. The integers form an integral domain but \(2\) has no multiplicative inverse in \(\mathbb Z\).

For prime \(p\), \(\mathbb Z_p\) is a field. For example, in \(\mathbb Z_7\), the inverse of 3 is 5 because \(3\cdot5=15\equiv1\pmod7\).

## 6. Worked classification

Classify \(\mathbb Z_8\):
- It is a commutative ring with identity 1.
- It has zero divisors because \(2\cdot4\equiv0\pmod8\).
- Therefore it is not an integral domain and cannot be a field.

## Practice

1. Find two nonzero zero divisors in \(\mathbb Z_{10}\).
2. Is \(\mathbb Z_{11}\) a field?
3. Why is every field an integral domain?
4. Does \(\mathbb Z\) form a field?

### Answers

1. 2 and 5, since \(2\cdot5\equiv0\pmod{10}\).
2. Yes, because 11 is prime.
3. If \(ab=0\) and \(a\ne0\), multiply by \(a^{-1}\) to obtain \(b=0\); hence no zero divisors.
4. No. For example, 2 has no multiplicative inverse that is an integer.