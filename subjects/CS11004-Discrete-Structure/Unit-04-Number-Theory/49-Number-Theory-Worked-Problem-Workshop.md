# Lesson 49 — Number Theory: Worked-Problem Workshop

This is a **revision workshop**, not an additional official syllabus heading. It connects the ideas from Lessons 39–48 and demonstrates how to choose the right method.

## 1. First identify what the question asks

| Wording in a question | Likely tool |
|---|---|
| Greatest common divisor / common factor | Euclidean algorithm |
| Express GCD as $ax+by$ | Extended Euclid |
| Same remainder / divisible difference | Congruence |
| Solve $ax\\equiv b\\pmod n$ | GCD condition and inverse |
| Large power modulo a prime | Fermat's Little Theorem |
| Several remainder conditions | Chinese Remainder Theorem |
| Count or test prime factors | Prime factorisation / divisibility |

## 2. Worked problem A — GCD and Bézout coefficients

Find $\\gcd(119,34)$ and express it as a linear combination.

$$119=34(3)+17$$
$$34=17(2)+0$$

Thus the GCD is 17. Rearrange the first equation:

$$17=119-3(34).$$

So one valid expression is:

$$17=1(119)-3(34).$$

## 3. Worked problem B — Modular inverse

Find the inverse of 7 modulo 26.

Use Euclid:

$$26=7(3)+5$$
$$7=5(1)+2$$
$$5=2(2)+1.$$

Back-substitute:

$$1=5-2(2)$$
$$=5-2(7-5)$$
$$=3(5)-2(7)$$
$$=3(26)-11(7).$$

Therefore $-11$ is an inverse of 7 modulo 26. Reduce it to a standard non-negative residue:

$$-11\\equiv15\\pmod{26}.$$

Check: $7\\cdot15=105\\equiv1\\pmod{26}$.

## 4. Worked problem C — Linear congruence

Solve $8x\\equiv12\\pmod{20}$.

First:

$$d=\\gcd(8,20)=4.$$

Since 4 divides 12, solutions exist. Divide the coefficients and modulus by 4:

$$2x\\equiv3\\pmod5.$$

The inverse of 2 modulo 5 is 3, so:

$$x\\equiv9\\equiv4\\pmod5.$$

The four solutions modulo 20 are:

$$\\boxed{x\\equiv4,9,14,19\\pmod{20}}.$$

## 5. Worked problem D — Fermat's Little Theorem

Find $2^{100}$ modulo 13.

Since 13 is prime and does not divide 2:

$$2^{12}\\equiv1\\pmod{13}.$$

Write $100=12(8)+4$:

$$2^{100}\\equiv2^4=16\\equiv3\\pmod{13}.$$

## 6. Worked problem E — Chinese Remainder Theorem

Solve:

$$x\\equiv1\\pmod3,\\qquad x\\equiv2\\pmod5.$$

Numbers that leave remainder 1 modulo 3 are 1, 4, 7, 10, 13, ... The number 7 leaves remainder 2 modulo 5.

Therefore:

$$\\boxed{x\\equiv7\\pmod{15}}.$$

## 7. A method-selection checklist

Before calculating:

1. Identify the unknown and the modulus, if one is present.
2. Check whether the modulus is prime before using Fermat.
3. For a linear congruence, calculate the GCD first.
4. For a modular inverse, verify coprimality.
5. For CRT, check compatibility or pairwise coprimality.
6. Substitute the result back into the original conditions.

## 8. Practice set

1. Find $\\gcd(391,153)$.
2. Express $\\gcd(35,12)$ as a linear combination.
3. Solve $5x\\equiv3\\pmod{11}$.
4. Find $3^{40}\\bmod7$.
5. Solve $x\\equiv2\\pmod3$, $x\\equiv1\\pmod4$.

### Answer check

1. 17.
2. $1=3(12)-35$.
3. $x\\equiv5\\pmod{11}$.
4. $3^6\\equiv1\\pmod7$, so $3^{40}\\equiv3^4\\equiv4\\pmod7$.
5. $x\\equiv10\\pmod{12}$.

## 9. Exam-style mixed questions

**2 marks:** Define coprime integers and modular inverse.

**3 marks:** Solve $7x\\equiv4\\pmod{13}$.

**5 marks:** Use extended Euclid to find the inverse of 17 modulo 43.

**5 marks:** Solve a system of two congruences using CRT and verify the answer.

**Challenge:** Explain why the GCD condition is checked before solving a linear congruence.

## Quick revision

Choose the method from the structure of the question. Show intermediate steps, state the relevant condition, and verify the final answer.
