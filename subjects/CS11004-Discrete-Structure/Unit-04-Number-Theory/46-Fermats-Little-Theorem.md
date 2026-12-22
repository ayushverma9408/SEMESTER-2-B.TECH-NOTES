# Lesson 46 — Fermat's Little Theorem

## 1. The theorem

Let $p$ be prime and $a$ an integer.

**Fermat's Little Theorem (FLT)** states that if $p\nmid a$, then

$$\boxed{a^{p-1}\equiv1\pmod p}.$$

An equivalent form, valid for every integer $a$, is

$$\boxed{a^p\equiv a\pmod p}.$$

The condition that $p$ is prime is essential.

## 2. Why is it useful?

FLT turns a large exponent into a smaller modular calculation. When $p\nmid a$, powers can be reduced using $a^{p-1}\equiv1\pmod p$.

## 3. Worked example: Find $3^{100}$ modulo 7

Since 7 is prime and does not divide 3,

$$3^6\equiv1\pmod7.$$

Write $100=6(16)+4$. Then

$$3^{100}=(3^6)^{16}3^4
\equiv1^{16}\cdot81
\equiv4\pmod7.$$

The remainder is 4.

## 4. Worked example: Find $2^{50}$ modulo 13

Since 13 is prime and $13\nmid2$,

$$2^{12}\equiv1\pmod{13}.$$

Now $50=12(4)+2$, so

$$2^{50}\equiv2^2=4\pmod{13}.$$

## 5. When the base is divisible by p

The first form requires $p\nmid a$. If $p\mid a$, then $a^p\equiv a\equiv0\pmod p$, so the equivalent form still holds.

Example: $10^5\equiv0\equiv10\pmod5$.

Do not use $a^{p-1}\equiv1\pmod p$ when $p\mid a$.

## 6. Fermat's theorem and modular inverses

If $p$ is prime and $p\nmid a$, then

$$a^{p-1}\equiv1\pmod p.$$

Therefore,

$$\boxed{a^{-1}\equiv a^{p-2}\pmod p}.$$

This gives a way to calculate a modular inverse for a prime modulus.

Example: Find the inverse of 3 modulo 7.

$$3^{-1}\equiv3^5\pmod7.$$

Since $3^5=243\equiv5\pmod7$, the inverse is 5.

## 7. Proof idea

When $p$ is prime and $p\nmid a$, multiplication by $a$ rearranges the non-zero residues modulo $p$:

$$1,2,\ldots,p-1.$$

Thus the products before and after multiplication are congruent:

$$a^{p-1}(p-1)!\equiv(p-1)!\pmod p.$$

None of $1,2,\ldots,p-1$ is divisible by $p$, so the factorial has an inverse modulo $p$. Cancelling it gives

$$a^{p-1}\equiv1\pmod p.$$

## 8. Common mistakes

- Applying FLT when the modulus is composite.
- Using $a^{p-1}\equiv1$ when $p\mid a$.
- Reducing the exponent incorrectly.
- Confusing Fermat's Little Theorem with Fermat's Last Theorem.
- Assuming a Fermat-style congruence for one base proves a number is prime.

## 9. Quick revision

For prime $p$:

- If $p\nmid a$, then $a^{p-1}\equiv1\pmod p$.
- For every integer $a$, $a^p\equiv a\pmod p$.
- If $p\nmid a$, then $a^{-1}\equiv a^{p-2}\pmod p$.
- Reduce large exponents using division by $p-1$.

## 10. Practice

1. Find $2^{20}$ modulo 5.
2. Find $3^{50}$ modulo 11.
3. Does $4^6\equiv1\pmod7$ follow from FLT?
4. Find the inverse of 5 modulo 13 using FLT.
5. State the condition required for $a^{p-1}\equiv1\pmod p$.

### Answer check

1. $2^4\equiv1\pmod5$ and 20 is a multiple of 4; remainder 1.
2. $3^{10}\equiv1\pmod{11}$ and 50 is a multiple of 10; remainder 1.
3. Yes: 7 is prime and does not divide 4.
4. The inverse is 8, because $5(8)=40\equiv1\pmod{13}$.
5. $p$ must be prime and $p\nmid a$.

## 11. Exam-style questions

1. State both forms of Fermat's Little Theorem.
2. Use FLT to find $7^{100}$ modulo 13.
3. Use FLT to find the inverse of 6 modulo 17.
4. Explain why the theorem's prime and non-divisibility conditions matter.

**Checkpoint:** Before applying FLT, verify that the modulus is prime and check whether it divides the base.