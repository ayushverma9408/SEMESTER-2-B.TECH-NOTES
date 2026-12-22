# Lesson 22 — Rings

> **Unit II: Set Theory, Functions and Algebraic Structures**  
> **Prerequisite:** Lessons 19–21 — Binary Operations, Monoids and Groups  
> **Learning goal:** Understand rings through their two operations, their axioms and standard examples.

---

## 1. Why do we need rings?

Groups study one operation at a time. But familiar number systems such as integers have two important operations:
- Addition
- Multiplication

A **ring** is an algebraic structure that combines two operations and specifies how they interact.

The integers $\mathbb Z$ under ordinary addition and multiplication are the standard example.

## 2. Formal definition of a ring

A non-empty set $R$ with two operations, usually written $+$ and $\cdot$, is a **ring** if:

### Addition forms an abelian group

The set $R$ under addition must satisfy:
1. Closure under addition.
2. Associativity of addition.
3. An additive identity, usually denoted 0.
4. An additive inverse $-a$ for every $a\in R$.
5. Commutativity of addition.

Thus $(R,+)$ is an abelian group.

### Multiplication is associative

For all $a,b,c\in R$:

$$
(ab)c=a(bc)
$$

Multiplication must also be closed on $R$.

### Distributive laws

Multiplication distributes over addition from both sides:

$$
\boxed{a(b+c)=ab+ac}
$$

$$
\boxed{(a+b)c=ac+bc}
$$

A ring does not necessarily require multiplication to be commutative or to have a multiplicative identity. Some textbooks use the term *ring with unity* when a multiplicative identity is explicitly required.

## 3. The ring of integers

Consider $(\mathbb Z,+,\times)$.

- Integers are closed under addition and multiplication.
- Addition is associative and commutative.
- Additive identity is 0.
- Additive inverse of $a$ is $-a$.
- Multiplication is associative.
- Multiplication distributes over addition.

Therefore $\mathbb Z$ is a ring.

It is also:
- commutative, because $ab=ba$;
- a ring with unity, because 1 is the multiplicative identity.

## 4. Commutative ring

A ring is **commutative** if:

$$
ab=ba
$$

for all $a,b\in R$.

Examples:
- $\mathbb Z$ is a commutative ring.
- The polynomial ring $\mathbb R[x]$ is a commutative ring.

A ring can be non-commutative. Square matrices of a fixed size over the real numbers form a standard example under matrix addition and multiplication.

## 5. Ring with unity

A ring has **unity** if there exists an element $1_R$ such that:

$$
1_Ra=a1_R=a
$$

for every $a\in R$.

For the integers, this element is 1.

Do not confuse:
- Additive identity: 0, where $a+0=a$.
- Multiplicative identity: 1, where $a\cdot1=a$.

## 6. Zero divisors

A non-zero element $a$ is a **zero divisor** if there is a non-zero element $b$ such that:

$$
ab=0\quad\text{or}\quad ba=0
$$

depending on the ring convention.

In the integers, there are no non-zero zero divisors: if $ab=0$, then at least one of $a,b$ is zero.

In the ring of integers modulo 6:

$$
2\cdot3=6\equiv0\pmod6
$$

Both 2 and 3 are non-zero modulo 6, so they are zero divisors.

## 7. Integral domain

An **integral domain** is a commutative ring with unity, with $0\ne1$, and with no zero divisors.

Examples:
- $\mathbb Z$ is an integral domain.
- $\mathbb Z_6$ is not an integral domain because $2\cdot3\equiv0\pmod6$ with both factors non-zero.

The no-zero-divisor property gives the cancellation property for multiplication by a non-zero element.

## 8. Units

In a ring with unity, a **unit** is an element that has a multiplicative inverse within the ring.

For example, the units in $\mathbb Z$ are 1 and $-1$ only.

Why? The only integers whose reciprocals are integers are 1 and -1.

In the rational numbers $\mathbb Q$, every non-zero element is a unit.

## 9. Worked example: Integers modulo 6

Consider $\mathbb Z_6=\{0,1,2,3,4,5\}$ with addition and multiplication modulo 6.

For addition, results are reduced to their remainders modulo 6.

For multiplication:

$$
2\cdot3=6\equiv0\pmod6
$$

This shows that 2 and 3 are zero divisors.

The structure is a commutative ring with unity 1, but it is not an integral domain.

## 10. Worked comparison: $\mathbb Z$ and $\mathbb Q$

| Property | $\mathbb Z$ | $\mathbb Q$ |
|---|---|---|
| Commutative ring | Yes | Yes |
| Multiplicative identity | 1 | 1 |
| Integral domain | Yes | Yes |
| Every non-zero element has a multiplicative inverse in the set | No | Yes |
| Field | No | Yes |

This comparison leads to the next topic: fields.

## 11. Common mistakes

1. **Thinking a ring needs multiplicative inverses for every non-zero element:** That is a field condition, not a general ring condition.
2. **Confusing additive and multiplicative identities:** They are usually 0 and 1.
3. **Assuming multiplication must be commutative:** Non-commutative rings exist.
4. **Forgetting distributivity:** It connects the two operations and is essential.
5. **Calling $\mathbb Z_6$ an integral domain:** It contains non-zero zero divisors.
6. **Confusing a unit with a non-zero element:** Not every non-zero element of a ring is a unit.

## 12. Quick revision sheet

| Concept | Meaning |
|---|---|
| Ring | Addition is an abelian group; multiplication is associative and distributes over addition |
| Commutative ring | $ab=ba$ |
| Ring with unity | Has multiplicative identity |
| Zero divisor | Non-zero element whose product with another non-zero element is zero |
| Integral domain | Commutative ring with unity and no zero divisors |
| Unit | Element with a multiplicative inverse in the ring |

## 13. Practice questions

1. State the main requirements of a ring.
2. Why is $(\mathbb Z,+,\times)$ a ring?
3. What is a commutative ring?
4. Distinguish additive identity and multiplicative identity.
5. Define a zero divisor.
6. Show that 2 and 3 are zero divisors in $\mathbb Z_6$.
7. Is $\mathbb Z_6$ an integral domain? Explain.
8. What are the units in $\mathbb Z$?
9. Why is $\mathbb Q$ a field but $\mathbb Z$ is not?
10. Does every ring require a multiplicative identity under all textbook conventions?

<details>
<summary><strong>Answer check</strong></summary>

1. Addition forms an abelian group; multiplication is closed and associative; multiplication distributes over addition.
2. It satisfies all ring axioms under ordinary addition and multiplication.
3. A ring in which multiplication is commutative.
4. Additive identity 0 leaves an element unchanged under addition; multiplicative identity 1 leaves it unchanged under multiplication.
5. A non-zero element whose product with some non-zero element is zero.
6. $2\cdot3=6\equiv0\pmod6$.
7. No; it has non-zero zero divisors.
8. 1 and -1.
9. Every non-zero rational has a rational reciprocal, but most non-zero integers do not have integer reciprocals.
10. Conventions differ; some definitions do not require unity, while others explicitly include it.

</details>

## 14. Exam-style questions

**2 marks**
- Define a ring.
- Define a commutative ring and a ring with unity.
- What is a zero divisor?

**3–4 marks**
- Verify that integers form a ring under ordinary operations.
- Identify zero divisors in a small modular ring.
- Distinguish rings, integral domains and fields.

**5 marks**
- Explain ring axioms with the integer system as an example.
- Show why $\mathbb Z_6$ is not an integral domain.
- Compare $\mathbb Z$ and $\mathbb Q$ using ring properties.

---

## Before moving on

You should now understand why rings use two operations and how integral domains and units fit into the picture.

**Next lesson:** Fields and Vector Spaces.