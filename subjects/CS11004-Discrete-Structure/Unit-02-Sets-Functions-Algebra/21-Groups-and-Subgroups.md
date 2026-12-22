# Lesson 21 — Groups and Subgroups

> **Unit II: Set Theory, Functions and Algebraic Structures**  
> **Prerequisite:** Lessons 19–20 — Binary Operations, Semigroups and Monoids  
> **Learning goal:** Understand groups, abelian groups, common examples and the basic idea of subgroups.

---

## 1. What is a group?

A group is a set with a binary operation in which:
- combining elements stays inside the set;
- grouping three elements does not matter;
- there is an identity element;
- every element has an inverse.

A group is therefore a monoid in which every element has an inverse.

## 2. Formal definition

A non-empty set $G$ with a binary operation $*$ is a **group** if the following four axioms hold.

### Axiom 1: Closure

$$
a,b\in G\implies a*b\in G
$$

### Axiom 2: Associativity

$$
(a*b)*c=a*(b*c)
$$

for all $a,b,c\in G$.

### Axiom 3: Identity

There exists $e\in G$ such that:

$$
a*e=e*a=a
$$

for every $a\in G$.

### Axiom 4: Inverse

For every $a\in G$, there exists $a^{-1}\in G$ such that:

$$
a*a^{-1}=a^{-1}*a=e
$$

Commutativity is **not** part of the basic group definition.

## 3. Abelian (commutative) group

A group is called **abelian** if its operation is commutative:

$$
\boxed{a*b=b*a}
$$

Examples:
- $(\mathbb Z,+)$ is an abelian group.
- $(\mathbb Q\setminus\{0\},\times)$ is an abelian group.
- Invertible square matrices under multiplication form a group, but generally not an abelian group.

## 4. Example: Integers under addition

Consider $(\mathbb Z,+)$.

1. Closure: sum of integers is an integer.
2. Associativity: integer addition is associative.
3. Identity: 0, because $a+0=0+a=a$.
4. Inverse: the inverse of $a$ is $-a$, because $a+(-a)=0$.
5. Commutativity: $a+b=b+a$.

Therefore $(\mathbb Z,+)$ is an abelian group.

## 5. Example: Non-zero rational numbers under multiplication

Consider:

$$
G=\mathbb Q\setminus\{0\}
$$

under multiplication.

- Closure: product of non-zero rationals is a non-zero rational.
- Associativity: rational multiplication is associative.
- Identity: 1.
- Inverse: for every $a\ne0$, $1/a$ is a non-zero rational.
- Commutativity: rational multiplication is commutative.

Thus this is an abelian group.

Zero is excluded because it has no multiplicative inverse.

## 6. Example: Integers under multiplication are not a group

Consider $(\mathbb Z,\times)$.

It has closure, associativity and identity 1.

But most integers do not have multiplicative inverses in $\mathbb Z$. For example, the inverse of 2 would be $1/2$, which is not an integer.

Therefore $(\mathbb Z,\times)$ is a monoid, not a group.

## 7. A non-abelian group: Invertible matrices

The set of all invertible $n\times n$ matrices over the real numbers forms a group under matrix multiplication.

- Closure: product of invertible matrices is invertible.
- Associativity: matrix multiplication is associative.
- Identity: identity matrix $I_n$.
- Inverse: each matrix in the set has a matrix inverse.

For matrices in general:

$$
AB\ne BA
$$

So this group is generally non-abelian when $n\geq2$.

## 8. Order of a group and order of an element

The **order of a finite group** is the number of elements in it, written $|G|$.

The **order of an element** $a$ is the smallest positive integer $k$ such that:

$$
a^k=e
$$

when such a positive integer exists, using multiplicative-style notation.

For additive notation, the corresponding condition is $ka=0$.

Example: In integers modulo 4 under addition, the elements are $\{0,1,2,3\}$, so the group has order 4.

The element 1 has order 4 because:

$$
1,\quad 1+1=2,\quad 1+1+1=3,\quad 1+1+1+1=0\pmod4
$$

## 9. Subgroups

A subset $H$ of a group $G$ is a **subgroup** if it is itself a group under the same operation.

We write:

$$
H\leq G
$$

A subgroup must contain the identity of $G$ and be closed under the operation and inverses. Associativity is inherited from $G$.

### Example

The even integers form a subgroup of $(\mathbb Z,+)$:

$$
2\mathbb Z=\{\ldots,-4,-2,0,2,4,\ldots\}
$$

- It contains 0.
- Sum of even integers is even.
- Additive inverse of an even integer is even.

Therefore $2\mathbb Z\leq\mathbb Z$.

### Non-example

The positive integers are not a subgroup of $(\mathbb Z,+)$ because they do not contain 0 and do not contain additive inverses.

## 10. Basic subgroup test

A useful subgroup test says that a non-empty subset $H$ of a group $G$ is a subgroup if, for every $a,b\in H$:

$$
\boxed{ab^{-1}\in H}
$$

Here the notation uses the group operation multiplicatively. In additive notation, the corresponding test is:

$$
\boxed{a-b\in H}
$$

This compact test checks the closure and inverse requirements together.

For an introductory proof, you may also directly verify:
1. identity belongs to $H$;
2. closure under the operation;
3. closure under inverses.

## 11. Useful facts about groups

For any group:
- The identity is unique.
- Every element has a unique inverse.
- Cancellation laws hold.
- $(a^{-1})^{-1}=a$.
- The inverse of a product reverses order:

$$
\boxed{(ab)^{-1}=b^{-1}a^{-1}}
$$

In an abelian group, order reversal does not change the expression because elements commute.

## 12. Worked classification

Classify $(\mathbb R,+)$.

- Closure: yes.
- Associativity: yes.
- Identity: 0.
- Inverse of $a$: $-a$.
- Commutativity: yes.

So it is an abelian group.

Classify $(\mathbb N,+)$ where $\mathbb N=\{1,2,3,\ldots\}$.

- Closure: yes.
- Associativity: yes.
- Identity 0 is absent.
- Additive inverses are absent.

So it is not a group.

## 13. Common mistakes

1. **Assuming every group is abelian:** Commutativity is an extra condition.
2. **Including zero in non-zero rational multiplication:** Zero has no multiplicative inverse.
3. **Confusing monoid and group:** A group requires an inverse for every element.
4. **Forgetting the identity must belong to the set:** An external identity does not count.
5. **Checking only closure and associativity:** Both identity and inverses are also necessary.
6. **Using the same inverse formula for every operation:** Inverses depend on the operation.

## 14. Quick revision sheet

| Structure | Required properties |
|---|---|
| Semigroup | Closure, associativity |
| Monoid | Semigroup + identity |
| Group | Monoid + inverse for every element |
| Abelian group | Group + commutativity |
| Subgroup | Subset that is itself a group under the same operation |

## 15. Practice questions

1. State the four group axioms.
2. What additional property makes a group abelian?
3. Show that $(\mathbb Z,+)$ is an abelian group.
4. Why is $(\mathbb Z,\times)$ not a group?
5. Is $(\mathbb Q\setminus\{0\},\times)$ an abelian group?
6. Give an example of a non-abelian group.
7. Show that the even integers form a subgroup of $(\mathbb Z,+)$.
8. State the subgroup test in additive notation.
9. Find the order of the group $(\mathbb Z_5,+)$.
10. State the inverse-of-a-product formula.

<details>
<summary><strong>Answer check</strong></summary>

1. Closure, associativity, identity and inverse.
2. Commutativity.
3. Addition is closed and associative, 0 is identity, $-a$ is inverse, and addition is commutative.
4. Elements such as 2 have no multiplicative inverse in $\mathbb Z$.
5. Yes; identity is 1 and inverse of $a$ is $1/a$.
6. Invertible $2\times2$ real matrices under multiplication.
7. It contains 0, is closed under addition and additive inverses.
8. A non-empty $H$ is a subgroup if $a-b\in H$ for all $a,b\in H$.
9. 5.
10. $(ab)^{-1}=b^{-1}a^{-1}$.

</details>

## 16. Exam-style questions

**2 marks**
- Define a group and an abelian group.
- Give one example each of an abelian and non-abelian group.
- Define a subgroup.

**3–4 marks**
- Verify that a given set and operation form a group.
- Explain why a given algebraic system fails to be a group.
- Prove that a specified subset is a subgroup.

**5 marks**
- Compare semigroups, monoids and groups with examples.
- Prove the subgroup property for a given subset.
- Explain the group of invertible matrices and why it is generally non-abelian.

---

## Before moving on

You should now be able to verify group axioms, distinguish abelian and non-abelian groups, and test simple subgroups.

**Next lesson:** Rings.