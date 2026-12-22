# Lesson 40 — Modular Arithmetic

## 1. The idea of a remainder

Modular arithmetic studies integers according to their remainders after division by a fixed positive integer.

For example, when divided by 5:

- 12 leaves remainder 2;
- 17 leaves remainder 2;
- 22 leaves remainder 2.

These numbers are connected because they all leave the same remainder.

## 2. Congruence modulo n

Let $n$ be a positive integer. We say $a$ is **congruent to** $b$ modulo $n$ if $n$ divides their difference:

$$a\equiv b\pmod n
\quad\Longleftrightarrow\quad
n\mid(a-b).$$

Read $a\equiv b\pmod n$ as “$a$ is congruent to $b$ modulo $n$”.

Example:

$$17\equiv2\pmod5,$$

because $17-2=15$ and $5\mid15$.

But $17\not\equiv3\pmod5$, because $17-3=14$ is not divisible by 5.

## 3. Connection with remainders

Two integers are congruent modulo $n$ exactly when they have the same remainder after division by $n$.

For example,

$$29=6(4)+5,\qquad 14=6(2)+2.$$

Their remainders modulo 6 are 5 and 2, so $29\not\equiv14\pmod6$.

But $29\equiv5\pmod6$.

## 4. Properties of congruence

For a fixed positive integer $n$:

- **Reflexive:** $a\equiv a\pmod n$.
- **Symmetric:** If $a\equiv b\pmod n$, then $b\equiv a\pmod n$.
- **Transitive:** If $a\equiv b\pmod n$ and $b\equiv c\pmod n$, then $a\equiv c\pmod n$.

Thus congruence modulo $n$ is an equivalence relation on the integers.

## 5. Addition, subtraction and multiplication

If

$$a\equiv b\pmod n,\qquad c\equiv d\pmod n,$$

then

$$a+c\equiv b+d\pmod n,$$

$$a-c\equiv b-d\pmod n,$$

and

$$ac\equiv bd\pmod n.$$

This lets us replace large numbers by simpler congruent numbers before calculating.

### Worked example: Addition

Find the remainder when $137+248$ is divided by 7.

Since $137\equiv4\pmod7$ and $248\equiv3\pmod7$,

$$137+248\equiv4+3=7\equiv0\pmod7.$$

The remainder is 0.

### Worked example: Multiplication

Find the remainder when $23\times18$ is divided by 5.

$$23\equiv3\pmod5,\qquad18\equiv3\pmod5.$$

Therefore,

$$23\times18\equiv3\times3=9\equiv4\pmod5.$$

The remainder is 4.

## 6. Powers and large calculations

If $a\equiv b\pmod n$, then $a^k\equiv b^k\pmod n$ for every non-negative integer $k$.

Example: Find the remainder of $3^4$ modulo 5.

$$3^2=9\equiv4\pmod5,$$

so

$$3^4\equiv4^2=16\equiv1\pmod5.$$

## 7. A caution about division

You may add, subtract and multiply congruences. You **cannot always divide or cancel** a common factor.

For example,

$$2\times1\equiv2\times4\pmod6,$$

because $2\equiv8\pmod6$. But $1\not\equiv4\pmod6$.

A useful cancellation rule is: if $ac\equiv bc\pmod n$ and $\gcd(c,n)=1$, then $a\equiv b\pmod n$. The condition matters.

## 8. Clock arithmetic

A 12-hour clock is a familiar example of modular arithmetic. After 12 comes 1 again.

If it is 10 o'clock now, then 5 hours later it will be

$$10+5=15\equiv3\pmod{12}.$$

So the clock reads 3.

## 9. Common mistakes

- Writing congruence without specifying the modulus.
- Confusing equality with congruence.
- Forgetting that the difference must be divisible by the modulus.
- Dividing both sides without checking the cancellation condition.
- Reporting a remainder outside $0,1,\ldots,n-1$.

## 10. Quick revision

$$a\equiv b\pmod n\iff n\mid(a-b).$$

Congruences preserve addition, subtraction, multiplication and non-negative integer powers. Division/cancellation requires extra care.

## 11. Practice

1. Is $31\equiv3\pmod7$?
2. Find the remainder when $56+83$ is divided by 9.
3. Find the remainder when $17\times24$ is divided by 5.
4. Find the remainder when $2^5$ is divided by 7.
5. What time will a 12-hour clock show 8 hours after 9 o'clock?

### Answer check

1. Yes, because $31-3=28$ is divisible by 7.
2. $56\equiv2$ and $83\equiv2$, so remainder 4.
3. $17\equiv2$ and $24\equiv4$, so remainder 3.
4. $2^5=32$, so remainder 4.
5. $9+8=17\equiv5\pmod{12}$, so 5 o'clock.

## 12. Exam-style questions

1. Define congruence modulo $n$ and prove it is an equivalence relation.
2. State the compatibility properties of congruences under addition and multiplication.
3. Find the remainder when $12345$ is divided by 11.
4. Explain why cancellation is not always valid in modular arithmetic.

**Checkpoint:** Reduce numbers to small remainders before carrying out a large calculation.