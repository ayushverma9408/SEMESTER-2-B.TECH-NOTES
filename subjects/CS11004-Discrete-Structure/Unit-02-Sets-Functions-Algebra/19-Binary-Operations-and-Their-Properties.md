# Lesson 19 — Binary Operations and Their Properties

> **Unit II: Set Theory, Functions and Algebraic Structures**  
> **Prerequisite:** Sets and functions  
> **Learning goal:** Understand binary operations and test closure, commutativity, associativity, identity and inverses.

---

## 1. What is an operation?

We already know ordinary arithmetic operations such as addition and multiplication. Discrete mathematics studies operations on general sets, not only numbers.

A **binary operation** on a set combines two elements of that set and produces one element of the same set.

Formally, a binary operation on a non-empty set $S$ is a function:

$$
\boxed{*:S\times S\to S}
$$

For every $a,b\in S$, the result $a*b$ must also belong to $S$.

The word *binary* means that the operation takes two inputs.

Examples:
- Addition on integers: $a*b=a+b$.
- Multiplication on real numbers: $a*b=ab$.
- Subtraction on integers: $a*b=a-b$.
- Maximum on integers: $a*b=\max(a,b)$.

## 2. Closure: the first test

An operation $*$ on $S$ is **closed** on $S$ if:

$$
a,b\in S\implies a*b\in S
$$

Closure is required for a binary operation on $S$.

### Example 1: Addition on integers

If $a,b\in\mathbb Z$, then $a+b\in\mathbb Z$.

So addition is closed on $\mathbb Z$.

### Example 2: Subtraction on natural numbers

If $\mathbb N=\{1,2,3,\ldots\}$, then $2-5=-3\notin\mathbb N$.

So subtraction is not closed on this version of the natural numbers.

### Example 3: Division on integers

For integers, $1/2\notin\mathbb Z$. Division is therefore not a binary operation on $\mathbb Z$.

**Exam tip:** Always test closure before checking the other properties.

## 3. Commutative property

An operation is **commutative** if changing the order of the two inputs does not change the result.

$$
\boxed{a*b=b*a}
$$

for all $a,b\in S$.

Examples:
- Integer addition is commutative: $a+b=b+a$.
- Integer multiplication is commutative: $ab=ba$.
- Subtraction is not commutative: generally $a-b\ne b-a$.

For a custom operation, use its definition rather than assuming familiar arithmetic rules.

## 4. Associative property

An operation is **associative** if changing the grouping of three elements does not change the result.

$$
\boxed{(a*b)*c=a*(b*c)}
$$

for all $a,b,c\in S$.

Examples:
- Addition is associative: $(a+b)+c=a+(b+c)$.
- Multiplication is associative.
- Subtraction is not associative in general.

For example:

$$
(8-3)-2=3
$$

but:

$$
8-(3-2)=7
$$

The results differ.

## 5. Identity element

An element $e\in S$ is an **identity element** if it leaves every element unchanged under the operation.

A two-sided identity satisfies:

$$
\boxed{a*e=e*a=a}
$$

for every $a\in S$.

Examples:
- Identity for addition is 0 because $a+0=0+a=a$.
- Identity for multiplication is 1 because $a\cdot1=1\cdot a=a$.
- For the operation $a*b=a+b-2$, the identity is 2 because $a*2=a+2-2=a$ and $2*a=2+a-2=a$.

### Is the identity unique?

If a two-sided identity exists, it is unique.

Suppose $e$ and $d$ are both identities. Then:

$$
e=e*d=d
$$

So they must be equal.

## 6. Inverse element

Suppose an identity $e$ exists. An element $b\in S$ is an inverse of $a\in S$ if:

$$
\boxed{a*b=b*a=e}
$$

Examples:
- Under addition on integers, the inverse of $a$ is $-a$, because $a+(-a)=0$.
- Under multiplication on non-zero real numbers, the inverse of $a$ is $1/a$.
- Under multiplication on all integers, most elements do not have an integer inverse. For example, 2 has no integer multiplicative inverse.

The inverse depends on both the operation and the set.

## 7. Idempotent property

An operation is idempotent if every element satisfies:

$$
\boxed{a*a=a}
$$

Examples:
- Maximum is idempotent: $\max(a,a)=a$.
- Minimum is idempotent.
- Ordinary addition is not idempotent on general non-zero sets because $a+a$ is not always $a$.

## 8. Distributive property

An operation $*$ is distributive over another operation $\circ$ if, for example:

$$
a*(b\circ c)=(a*b)\circ(a*c)
$$

There may also be a right-distributive identity:

$$
(b\circ c)*a=(b*a)\circ(c*a)
$$

Ordinary multiplication distributes over addition:

$$
a(b+c)=ab+ac
$$

Distributivity is a relationship between two operations, not a property of a single operation in isolation.

## 9. Worked example: A custom operation

On $\mathbb Z$, define:

$$
a*b=a+b+1
$$

### Closure

For integers $a,b$, $a+b+1$ is an integer. Closed.

### Commutativity

$$
a*b=a+b+1=b+a+1=b*a
$$

Commutative.

### Associativity

$$
(a*b)*c=(a+b+1)+c+1=a+b+c+2
$$

and:

$$
a*(b*c)=a+(b+c+1)+1=a+b+c+2
$$

Associative.

### Identity

Let $e$ be the identity. Then:

$$
a*e=a\implies a+e+1=a\implies e=-1
$$

Check the other side:

$$
e*a=-1+a+1=a
$$

So the identity is $-1$.

### Inverse

The inverse of $a$ is $b$ satisfying:

$$
a*b=-1
$$

$$
a+b+1=-1\implies b=-a-2
$$

This is an integer for every integer $a$. Thus every element has an inverse.

## 10. How to test an operation in an exam

For an operation defined by a formula:

1. **Closure:** Substitute arbitrary elements from the set and check the result stays in the set.
2. **Commutativity:** Compare $a*b$ and $b*a$.
3. **Associativity:** Expand $(a*b)*c$ and $a*(b*c)$.
4. **Identity:** Set $a*e=a$ and $e*a=a$; solve for $e$.
5. **Inverse:** Once identity $e$ is known, solve $a*b=e$ and check $b\in S$.
6. **Other properties:** Test the required identity directly.

A single counterexample is enough to disprove a universal property such as commutativity or associativity.

## 11. Common mistakes

1. **Forgetting closure:** If the result can leave $S$, the operation is not binary on $S$.
2. **Checking only one side of identity:** A two-sided identity must work on both sides.
3. **Finding an inverse before finding identity:** The inverse is defined relative to an identity.
4. **Assuming commutativity implies associativity:** They are different properties.
5. **Using examples as a universal proof:** A few successful values do not prove a property for all elements.
6. **Ignoring the underlying set:** The same formula may be closed on one set and not another.

## 12. Quick revision sheet

| Property | Condition |
|---|---|
| Binary operation | $*:S\times S\to S$ |
| Closure | $a*b\in S$ |
| Commutativity | $a*b=b*a$ |
| Associativity | $(a*b)*c=a*(b*c)$ |
| Identity | $a*e=e*a=a$ |
| Inverse | $a*b=b*a=e$ |
| Idempotence | $a*a=a$ |
| Distributivity | $a*(b\circ c)=(a*b)\circ(a*c)$ |

## 13. Practice questions

1. Define a binary operation on a set.
2. Is subtraction a binary operation on $\mathbb Z$?
3. Is division a binary operation on $\mathbb Z$?
4. Is maximum on integers commutative and associative?
5. Find the identity for $a*b=a+b-5$ on $\mathbb Z$.
6. Find the inverse of $a$ for $a*b=a+b+1$ on $\mathbb Z$.
7. Give a counterexample showing subtraction is not associative.
8. Explain why the identity element, if it exists, is unique.

<details>
<summary><strong>Answer check</strong></summary>

1. A function $*:S\times S\to S$.
2. Yes; the difference of two integers is an integer.
3. No; division by zero is undefined and $1/2$ is not an integer.
4. Yes, both.
5. Identity is 5.
6. $-a-2$.
7. $(8-3)-2=3$ but $8-(3-2)=7$.
8. If $e,d$ are identities, $e=e*d=d$.

</details>

## 14. Exam-style questions

**2 marks**
- Define a binary operation.
- State closure, commutativity and associativity.
- Define identity and inverse elements.

**3–4 marks**
- Test whether a given operation is closed, commutative or associative.
- Find the identity element of a custom operation.
- Find the inverse of a given element.

**5 marks**
- For a specified operation on a set, test closure, associativity, commutativity, identity and inverses with proofs.
- Explain the difference between identity and inverse with examples.

---

## Before moving on

You should now be able to test the basic algebraic properties of an operation. These properties are the building blocks of semigroups, monoids and groups.

**Next lesson:** Semigroups and Monoids.