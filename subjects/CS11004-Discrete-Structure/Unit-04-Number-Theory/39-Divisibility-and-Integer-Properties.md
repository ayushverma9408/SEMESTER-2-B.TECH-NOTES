# Lesson 39 — Divisibility and Integer Properties

## 1. What does divisibility mean?

For integers $a$ and $b$, with $a\neq0$, we say **$a$ divides $b$** if there is an integer $k$ such that

$$b=ak.$$

We write $a\mid b$ and read it as “$a$ divides $b$”.

Example: $4\mid20$ because $20=4\times5$. But $4\nmid 22$, because there is no integer $k$ for which $22=4k$.

- $a$ is a divisor or factor of $b$.
- $b$ is a multiple of $a$.
- The integer $k$ is the quotient in the divisibility equation.

**Important:** Divisibility is defined for integers. The quotient must be an integer.

## 2. Basic properties of divisibility

For suitable integers:

1. **Reflexive:** $a\mid a$ when $a\neq0$, because $a=a\cdot1$.
2. **Divides zero:** Every non-zero integer divides 0, because $0=a\cdot0$.
3. **One divides every integer:** $1\mid a$.
4. **Transitive:** If $a\mid b$ and $b\mid c$, then $a\mid c$.
5. **Linear combination:** If $a\mid b$ and $a\mid c$, then $a\mid (mb+nc)$ for any integers $m,n$.

### Why is transitivity true?

If $a\mid b$, then $b=ak$ for some integer $k$. If $b\mid c$, then $c=b\ell$ for some integer $\ell$. Substituting,

$$c=(ak)\ell=a(k\ell).$$

Since $k\ell$ is an integer, $a\mid c$.

## 3. Divisibility and negative integers

The sign does not change whether divisibility holds:

$$a\mid b\iff (-a)\mid b\iff a\mid(-b).$$

For example, $5\mid -20$ because $-20=5(-4)$.

## 4. Quotient and remainder

For any integer $a$ and positive integer $d$, there exist unique integers $q$ and $r$ such that

$$a=dq+r,\qquad 0\leq r<d.$$

This is the **division algorithm**.

- $a$: dividend;
- $d$: positive divisor;
- $q$: quotient;
- $r$: remainder.

Example: Divide 23 by 5.

$$23=5(4)+3.$$

So quotient $q=4$ and remainder $r=3$.

For a negative dividend, the remainder is still chosen between 0 and $d-1$. For example,

$$-7=5(-2)+3.$$

The quotient is $-2$ and the remainder is 3.

## 5. Greatest common divisor (preview)

A common divisor of two integers divides both. The **greatest common divisor**, written $\gcd(a,b)$, is the greatest positive integer that divides both, provided they are not both zero.

Example: Divisors common to 18 and 30 include 1, 2, 3 and 6. Therefore,

$$\gcd(18,30)=6.$$

The Euclidean algorithm for finding the GCD is covered in a later lesson.

## 6. Worked examples

**Example 1:** Is 7 a divisor of 84?

Since $84=7\times12$ and 12 is an integer, yes: $7\mid84$.

**Example 2:** Show that if $3\mid a$ and $3\mid b$, then $3\mid(2a+5b)$.

Write $a=3m$ and $b=3n$ for integers $m,n$. Then

$$2a+5b=2(3m)+5(3n)=3(2m+5n).$$

Since $2m+5n$ is an integer, the expression is divisible by 3.

**Example 3:** Find quotient and remainder when 41 is divided by 6.

$$41=6(6)+5.$$

Thus $q=6$ and $r=5$.

## 7. Common mistakes

- Treating $a\mid b$ as ordinary division that may produce a fraction.
- Forgetting that the multiplier in $b=ak$ must be an integer.
- Allowing a negative remainder in the division algorithm.
- Assuming $a\mid b$ means $b\mid a$.
- Confusing a common divisor with the greatest common divisor.

## 8. Quick revision

- $a\mid b$ means $b=ak$ for some integer $k$.
- If $a\mid b$ and $b\mid c$, then $a\mid c$.
- If $a\mid b$ and $a\mid c$, then $a$ divides every integer linear combination of $b$ and $c$.
- Division algorithm: $a=dq+r$, where $0\leq r<d$ and $d>0$.

## 9. Practice

1. Does $6\mid 54$?
2. Does $6\mid 50$?
3. Express $-19$ in the form $7q+r$, where $0\leq r<7$.
4. If $4\mid a$ and $4\mid b$, prove that $4\mid(3a-b)$.
5. Find $\gcd(12,20)$.

### Answer check

1. Yes, because $54=6(9)$.
2. No; $50/6$ is not an integer.
3. $-19=7(-3)+2$, so $q=-3,r=2$.
4. Put $a=4m,b=4n$. Then $3a-b=4(3m-n)$.
5. 4.

## 10. Exam-style questions

1. Define divisibility and prove its transitive property.
2. State the division algorithm and explain the roles of quotient and remainder.
3. Prove that if $d\mid a$ and $d\mid b$, then $d\mid(ma+nb)$ for all integers $m,n$.
4. Find quotient and remainder when $-31$ is divided by 8.

**Checkpoint:** For every divisibility proof, begin by writing the required integer-multiple equation.