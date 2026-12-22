# Lesson 23 — Fields

> **Unit II: Set Theory, Functions and Algebraic Structures**  
> **Prerequisite:** Lesson 22 — Rings  
> **Learning goal:** Understand fields, identify their defining properties and distinguish fields from rings and integral domains.

---

## 1. Why do we need fields?

In ordinary arithmetic, we can add, subtract, multiply and divide by any non-zero number.

But this is not true in every number system.

For example:
- In the integers, $2$ has no multiplicative inverse that is also an integer.
- In the rational numbers, $2$ has the inverse $1/2$.

A **field** is an algebraic structure in which the familiar arithmetic of non-zero division works properly.

## 2. Formal definition

A field is a set $F$ with two operations, addition and multiplication, satisfying:

1. $(F,+)$ is an abelian group with additive identity $0$.
2. The non-zero elements $F\setminus\{0\}$ form an abelian group under multiplication.
3. Multiplication distributes over addition.
4. The additive and multiplicative identities are distinct: $0\ne1$.

In practical terms:
- Addition, subtraction and multiplication stay in the field.
- Every element has an additive inverse.
- Every non-zero element has a multiplicative inverse.
- Both operations are associative and commutative.
- Multiplication distributes over addition.

## 3. Standard examples of fields

### Rational numbers

$$
\mathbb Q=\left\{\frac ab:a,b\in\mathbb Z,\ b\ne0\right\}
$$

The rational numbers form a field. If $a/b\ne0$, its multiplicative inverse is $b/a$, which is also rational.

### Real numbers

The real numbers $\mathbb R$ form a field. Every non-zero real number has a real reciprocal.

### Complex numbers

The complex numbers $\mathbb C$ also form a field.

### Integers modulo a prime

For a prime number $p$, the set:

$$
\mathbb Z_p=\{0,1,\ldots,p-1\}
$$

with addition and multiplication modulo $p$ is a field.

For example, in $\mathbb Z_5$, the multiplicative inverse of 2 is 3 because:

$$
2\cdot3=6\equiv1\pmod5
$$

## 4. Examples that are not fields

### Integers

$\mathbb Z$ is not a field because 2 has no multiplicative inverse in $\mathbb Z$.

### Integers modulo 6

$\mathbb Z_6$ is not a field. For example:

$$
2\cdot3=6\equiv0\pmod6
$$

Two non-zero elements multiply to zero, so 2 and 3 cannot have multiplicative inverses.

### Why prime modulus matters

For a prime modulus, every non-zero residue has a multiplicative inverse. For a composite modulus, non-zero zero divisors occur.

For example:
- $\mathbb Z_5$ is a field.
- $\mathbb Z_6$ is not a field.

## 5. Field vs integral domain vs ring

These structures are related, but they are not identical.

| Structure | Main requirements |
|---|---|
| Ring | Additive abelian group, associative multiplication, distributivity |
| Integral domain | Commutative ring with unity and no zero divisors |
| Field | Commutative ring with unity where every non-zero element has a multiplicative inverse |

Every field is an integral domain, and every integral domain is a commutative ring with unity.

The reverse implications do not always hold.

Example:

$$
\mathbb Z\text{ is an integral domain but not a field.}
$$

## 6. Characteristic of a field

The **characteristic** of a field is the smallest positive integer $n$ such that:

$$
\underbrace{1+1+\cdots+1}_{n\text{ times}}=0
$$

if such an integer exists. If no such positive integer exists, the characteristic is 0.

Examples:
- $\mathbb Q,\mathbb R,\mathbb C$ have characteristic 0.
- $\mathbb Z_5$ has characteristic 5.

For a field, the characteristic is always 0 or a prime number.

## 7. Worked examples

### Example 1 — Is $\mathbb Q$ a field?

- Rational addition forms an abelian group with identity 0.
- Non-zero rationals form an abelian group under multiplication with identity 1.
- Multiplication distributes over addition.
- $0\ne1$.

Therefore $\mathbb Q$ is a field.

### Example 2 — Is $\mathbb Z_7$ a field?

Since 7 is prime, every non-zero residue modulo 7 has a multiplicative inverse.

For instance:

$$
2\cdot4=8\equiv1\pmod7
$$

So 4 is the inverse of 2. Hence $\mathbb Z_7$ is a field.

### Example 3 — Is $\mathbb Z_8$ a field?

No. Since:

$$
2\cdot4=8\equiv0\pmod8
$$

there are non-zero zero divisors. Therefore it is not a field.

## 8. Common mistakes

1. **Calling the integers a field:** Non-zero integers do not all have integer reciprocals.
2. **Thinking every non-zero element of a ring is invertible:** This is a field requirement, not a general ring requirement.
3. **Forgetting the zero element:** Multiplicative inverses are required only for non-zero elements.
4. **Assuming every modular system is a field:** $\mathbb Z_n$ is a field exactly when $n$ is prime.
5. **Confusing a field with an integral domain:** Fields have multiplicative inverses for all non-zero elements; integral domains need not.

## 9. Quick revision sheet

| Concept | Key point |
|---|---|
| Field | Non-zero elements form an abelian group under multiplication |
| Additive identity | $0$ |
| Multiplicative identity | $1$, with $0\ne1$ |
| Multiplicative inverse | Exists for every non-zero element |
| Examples | $\mathbb Q,\mathbb R,\mathbb C,\mathbb Z_p$ for prime $p$ |
| Non-example | $\mathbb Z,\mathbb Z_6$ |
| Characteristic | 0 or a prime number for a field |

## 10. Practice questions

1. Define a field.
2. Why is $\mathbb Z$ not a field?
3. Is $\mathbb Q$ a field? State why.
4. Is $\mathbb Z_5$ a field?
5. Find the multiplicative inverse of 3 in $\mathbb Z_7$.
6. Explain why $\mathbb Z_6$ is not a field.
7. State the relationship between fields and integral domains.
8. What is the characteristic of $\mathbb Z_5$?
9. What is the characteristic of $\mathbb R$?
10. Is every integral domain a field? Give a counterexample.

<details>
<summary><strong>Answer check</strong></summary>

1. A commutative ring with unity in which every non-zero element has a multiplicative inverse.
2. The reciprocal of 2, namely $1/2$, is not an integer.
3. Yes; every non-zero rational has a rational reciprocal.
4. Yes, because 5 is prime.
5. 5, because $3\cdot5=15\equiv1\pmod7$.
6. It has non-zero zero divisors: $2\cdot3\equiv0\pmod6$.
7. Every field is an integral domain, but not every integral domain is a field.
8. 5.
9. 0.
10. No; $\mathbb Z$ is an integral domain but not a field.

</details>

## 11. Exam-style questions

**2 marks**
- Define a field.
- Give two examples of fields.
- Why is every field an integral domain?

**3–4 marks**
- Show that $\mathbb Z_7$ is a field by discussing inverses of non-zero elements.
- Explain why $\mathbb Z_8$ is not a field.
- Compare a ring, an integral domain and a field.

**5 marks**
- State the field axioms and verify them for a familiar number system.
- Explain why $\mathbb Z_p$ is a field when $p$ is prime, and why a composite modulus fails.

---

## Before moving on

You should now be able to identify fields and distinguish them from rings and integral domains.

**Next lesson:** Vector Spaces.