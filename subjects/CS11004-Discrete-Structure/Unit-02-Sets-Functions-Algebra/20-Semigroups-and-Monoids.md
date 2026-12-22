# Lesson 20 — Semigroups and Monoids

> **Unit II: Set Theory, Functions and Algebraic Structures**  
> **Prerequisite:** Lesson 19 — Binary Operations and Their Properties  
> **Learning goal:** Understand how closure, associativity and identity combine to form semigroups and monoids.

---

## 1. From operations to algebraic structures

A set together with an operation can have useful algebraic properties.

Recall:
- A binary operation is closed on its set.
- Associativity means grouping does not matter.
- An identity element leaves every element unchanged.

A **semigroup** requires closure and associativity. A **monoid** requires those properties plus an identity element.

## 2. Semigroup

A non-empty set $S$ with a binary operation $*$ is a **semigroup** if:

1. Closure: $a*b\in S$ for all $a,b\in S$.
2. Associativity: $(a*b)*c=a*(b*c)$ for all $a,b,c\in S$.

Commutativity is not required.

### Example 1: Positive integers under addition

Let $S=\{1,2,3,\ldots\}$.

- Sum of positive integers is positive: closure.
- Addition is associative.

Therefore $(S,+)$ is a semigroup.

### Example 2: Strings under concatenation

Let $\Sigma^+$ be the set of all non-empty strings over an alphabet $\Sigma$.

Concatenating two non-empty strings gives a non-empty string, and concatenation is associative.

Therefore $(\Sigma^+,\text{concatenation})$ is a semigroup.

Concatenation is generally not commutative: the string "ab" differs from "ba".

## 3. Commutative semigroup

A semigroup is **commutative** if:

$$
a*b=b*a
$$

for all $a,b\in S$.

Example: positive integers under addition form a commutative semigroup.

Strings under concatenation form a semigroup but generally not a commutative one.

## 4. Monoid

A **monoid** is a semigroup that has an identity element.

Thus a monoid satisfies:

1. Closure.
2. Associativity.
3. Existence of a two-sided identity $e$ such that $a*e=e*a=a$.

### Example 1: Non-negative integers under addition

Let:

$$
S=\{0,1,2,3,\ldots\}
$$

Addition is closed and associative, and 0 is its identity.

Therefore $(S,+)$ is a monoid.

### Example 2: Strings including the empty string

Let $\Sigma^*$ contain every finite string over alphabet $\Sigma$, including the empty string $\varepsilon$.

- Concatenation is closed.
- Concatenation is associative.
- $\varepsilon$ is an identity because $\varepsilon w=w\varepsilon=w$.

Therefore $(\Sigma^*,\text{concatenation})$ is a monoid.

### Example 3: Square matrices

The set of all $n\times n$ matrices over the real numbers forms a monoid under matrix multiplication:
- Product of two such matrices is another $n\times n$ matrix.
- Matrix multiplication is associative.
- The identity matrix $I_n$ is the identity.

Matrix multiplication is not generally commutative.

## 5. Difference between semigroup and monoid

| Feature | Semigroup | Monoid |
|---|---|---|
| Binary operation / closure | Required | Required |
| Associativity | Required | Required |
| Identity | Not required | Required |
| Commutativity | Optional | Optional |

Every monoid is a semigroup, but every semigroup need not be a monoid.

## 6. Identity is unique

A monoid has exactly one identity element.

Suppose $e$ and $d$ are both identities. Then:

$$
e=e*d=d
$$

Therefore $e=d$.

## 7. Submonoid: introductory idea

A subset $T$ of a monoid $S$ is a submonoid under the same operation if:
- $T$ is non-empty;
- it is closed under the operation;
- it contains the identity of $S$.

Associativity is inherited from the larger monoid.

Example: The even non-negative integers $\{0,2,4,\ldots\}$ form a submonoid of the non-negative integers under addition.

## 8. Worked classification examples

### Example 1: $(\mathbb Z,+)$

- Closed: sum of integers is an integer.
- Associative: integer addition is associative.
- Identity: 0.

It is a monoid (and a commutative monoid).

### Example 2: $(\mathbb Z_{>0},+)$

- Closed: yes.
- Associative: yes.
- Identity: no, because 0 is not in the set.

It is a semigroup, not a monoid.

### Example 3: $(\mathbb Z,\times)$

- Closed: yes.
- Associative: yes.
- Identity: 1.

It is a monoid. It is not a group because most integers do not have multiplicative inverses in $\mathbb Z$.

### Example 4: Non-empty strings under concatenation

It is a semigroup. The empty string would be the identity, but it is not included in the set.

## 9. Why monoids matter in computer science

Monoids appear in many computing tasks.

- **String processing:** concatenation with the empty string as identity.
- **Summation:** addition with 0 as identity.
- **Product aggregation:** multiplication with 1 as identity.
- **Parallel computation:** associativity allows data to be grouped and combined in different orders.
- **Segment trees:** associative operations are central to range queries; identity values can simplify handling empty ranges.

The important idea is that an associative operation can combine partial results without changing the final answer when the grouping changes.

## 10. Common mistakes

1. **Requiring commutativity:** Neither semigroups nor monoids require it.
2. **Calling every semigroup a monoid:** A monoid needs an identity inside the set.
3. **Ignoring the underlying set:** A potential identity outside the set does not count.
4. **Assuming a monoid is a group:** A group additionally requires inverses for every element.
5. **Forgetting associativity:** Closure and identity alone are not enough.

## 11. Quick revision sheet

| Structure | Required properties |
|---|---|
| Semigroup | Closure + associativity |
| Commutative semigroup | Semigroup + commutativity |
| Monoid | Semigroup + identity |
| Commutative monoid | Monoid + commutativity |
| Group | Monoid + inverse for every element |

## 12. Practice questions

1. Define a semigroup.
2. Define a monoid.
3. Is $(\mathbb Z,+)$ a monoid? Identify its identity.
4. Is $(\mathbb Z_{>0},+)$ a monoid? Explain.
5. Do strings under concatenation form a semigroup?
6. What additional element makes all finite strings under concatenation a monoid?
7. Give an example of a non-commutative monoid.
8. Is every monoid a semigroup? Is every semigroup a monoid?

<details>
<summary><strong>Answer check</strong></summary>

1. A non-empty set with a closed associative binary operation.
2. A semigroup with an identity element.
3. Yes; identity is 0.
4. No; the additive identity 0 is absent.
5. Non-empty strings form a semigroup under concatenation.
6. The empty string $\varepsilon$.
7. Square matrices under multiplication, or strings including the empty string under concatenation.
8. Every monoid is a semigroup; not every semigroup is a monoid.

</details>

## 13. Exam-style questions

**2 marks**
- Define semigroup and monoid.
- State one difference between them.
- Give an example of a monoid.

**3–4 marks**
- Determine whether a given set and operation form a semigroup or monoid.
- Explain why strings under concatenation form a monoid when the empty string is included.
- Give an example of a non-commutative monoid.

**5 marks**
- Classify several algebraic systems and justify each property.
- Explain the relationship among semigroups, monoids and groups.

---

## Before moving on

You should now be able to identify semigroups and monoids and explain their difference.

**Next lesson:** Groups and Subgroups.