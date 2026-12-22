# Lesson 45 — Congruences and Their Applications

## 1. Definition

For integers $a,b$ and a positive integer $n$,

$$a\equiv b\pmod n\iff n\mid(a-b).$$

In words, $a$ and $b$ are congruent modulo $n$ when their difference is divisible by $n$. Equivalently, they have the same remainder after division by $n$.

Example: $38\equiv3\pmod7$, because $38-3=35$.

## 2. Residue classes

Modulo $n$, every integer is congruent to exactly one of

$$0,1,2,\ldots,n-1.$$

These are the standard residues modulo $n$. For example, modulo 5, the integer 17 is represented by residue 2.

## 3. Arithmetic with congruences

If $a\equiv b\pmod n$ and $c\equiv d\pmod n$, then

$$a+c\equiv b+d\pmod n,$$
$$a-c\equiv b-d\pmod n,$$
$$ac\equiv bd\pmod n.$$

Non-negative integer powers also preserve congruence.

Example: Find the remainder when $7^{20}$ is divided by 5.

Since $7\equiv2\pmod5$, we have $7^{20}\equiv2^{20}\pmod5$. Powers of 2 modulo 5 repeat as $2,4,3,1$. Since 20 is divisible by 4, the remainder is 1.

## 4. Linear congruences

A linear congruence has the form

$$ax\equiv b\pmod n.$$

Let $d=\gcd(a,n)$. It has a solution if and only if $d\mid b$. If solutions exist, there are exactly $d$ incongruent solutions modulo $n$.

### Case 1: A unique solution

Solve $3x\equiv2\pmod7$.

Since $\gcd(3,7)=1$, the inverse of 3 modulo 7 is 5. Multiply both sides by 5:

$$x\equiv10\equiv3\pmod7.$$

Check: $3(3)=9\equiv2\pmod7$.

### Case 2: More than one solution

Solve $4x\equiv8\pmod{12}$.

Here $d=\gcd(4,12)=4$, and $4\mid8$, so there are four solutions modulo 12. Divide the congruence and modulus by 4:

$$x\equiv2\pmod3.$$

The four residues modulo 12 are

$$\boxed{x\equiv2,5,8,11\pmod{12}}.$$

### Case 3: No solution

Solve $6x\equiv5\pmod{15}$. Since $\gcd(6,15)=3$ but $3\nmid5$, there is no solution.

## 5. Modular inverse method

When $\gcd(a,n)=1$, the inverse $a^{-1}$ exists and

$$ax\equiv b\pmod n\quad\Rightarrow\quad x\equiv a^{-1}b\pmod n.$$

Use extended Euclid to find the inverse. Never divide by $a$ modulo $n$ unless the inverse exists.

## 6. Applications

- Clock arithmetic: hours repeat modulo 12 or 24.
- Calendars: days of the week repeat modulo 7.
- Checksums: modular remainders can help detect errors.
- Computer arithmetic: modular operations can keep intermediate values small.
- Cryptography: modular exponentiation is used in several public-key systems.

These are examples; practical systems may require additional rules beyond a simple remainder calculation.

## 7. Common mistakes

- Forgetting to state the modulus.
- Cancelling a factor without checking whether it is coprime to the modulus.
- Assuming every linear congruence has a solution.
- Giving only one solution when the GCD condition produces several.
- Reporting residues outside the standard range without explaining equivalence.

## 8. Quick revision

- $a\equiv b\pmod n$ means $n\mid(a-b)$.
- Reduce large values to convenient residues.
- $ax\equiv b\pmod n$ is solvable exactly when $\gcd(a,n)\mid b$.
- If $\gcd(a,n)=1$, use the modular inverse of $a$.
- If $d=\gcd(a,n)$ divides $b$, there are $d$ solutions modulo $n$.

## 9. Practice

1. Find the remainder of $5^{12}$ modulo 7.
2. Solve $2x\equiv3\pmod5$.
3. Does $8x\equiv6\pmod{14}$ have solutions?
4. Solve $6x\equiv9\pmod{15}$ and list all solutions modulo 15.
5. Explain why $4x\equiv3\pmod{10}$ has no solution.

### Answer check

1. Powers of 5 modulo 7 have period 6; $5^{12}\equiv1\pmod7$.
2. The inverse of 2 modulo 5 is 3; $x\equiv9\equiv4\pmod5$.
3. Yes; GCD is 2 and divides 6.
4. Divide by 3: $2x\equiv3\pmod5$, so $x\equiv4\pmod5$. Modulo 15: $x\equiv4,9,14$.
5. $\gcd(4,10)=2$ does not divide 3.

## 10. Exam-style questions

1. Define congruence modulo $n$ and state its arithmetic properties.
2. Solve $5x\equiv7\pmod{13}$.
3. Solve $9x\equiv6\pmod{15}$ and list all incongruent solutions.
4. State and apply the solvability condition for a linear congruence.

**Checkpoint:** For $ax\equiv b\pmod n$, calculate $\gcd(a,n)$ before trying to solve.