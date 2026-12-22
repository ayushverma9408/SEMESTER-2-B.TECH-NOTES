# Lesson 14 — Partial Orders, Posets and Hasse Diagrams

> **Unit II: Set Theory, Functions and Algebraic Structures**  
> **Prerequisite:** Lesson 12 — Properties of Relations  
> **Learning goal:** Understand partial-order relations, partially ordered sets, comparable elements, Hasse diagrams and well-ordered sets.

---

## 1. What is an ordering relation?

In everyday life, we arrange objects by height, age or priority. Mathematics describes such arrangements using relations.

A familiar example is $\leq$ on integers.

A partial order is useful when some pairs can be compared while other pairs may be incomparable.

## 2. Partial-order relation

A relation $R$ on a set $A$ is a **partial order** if it is:

1. Reflexive
2. Antisymmetric
3. Transitive

These three properties are the complete definition.

Notice that symmetry is not required.

### Example: Less than or equal to

On integers, define $aRb$ iff $a\leq b$.

- Reflexive: $a\leq a$.
- Antisymmetric: if $a\leq b$ and $b\leq a$, then $a=b$.
- Transitive: if $a\leq b$ and $b\leq c$, then $a\leq c$.

Hence $\leq$ is a partial order.

## 3. Poset

A set together with a partial-order relation is called a **partially ordered set**, or **poset**.

It is written:

$$
\boxed{(A,\preceq)}
$$

Here $A$ is the set and $\preceq$ is the partial order.

### Example: Divisibility

Let:

$$
A=\{1,2,3,6\}
$$

Define $a\preceq b$ if $a$ divides $b$.

The relation includes:

$$
R=\{(1,1),(1,2),(1,3),(1,6),
(2,2),(2,6),(3,3),(3,6),(6,6)\}
$$

Divisibility is reflexive, antisymmetric and transitive, so $(A,\mid)$ is a poset.

## 4. Comparable and incomparable elements

Two elements $a$ and $b$ in a poset are **comparable** if:

$$
a\preceq b\quad\text{or}\quad b\preceq a
$$

Otherwise, they are **incomparable**.

In the divisibility poset above:
- 1 and 2 are comparable because $1\mid2$.
- 2 and 6 are comparable because $2\mid6$.
- 2 and 3 are incomparable because neither divides the other.

A **total order** is a partial order in which every pair of elements is comparable.

Thus:
- $\leq$ on integers is a total order.
- Divisibility on $\{1,2,3,6\}$ is a partial order but not a total order.

## 5. Hasse diagrams

A **Hasse diagram** is a simplified drawing of a finite poset.

It removes:
1. All self-loops, because reflexivity is understood.
2. All edges that follow from transitivity.
3. Arrowheads; the convention is that larger elements are placed higher.

### Example: Divisibility on $\{1,2,3,6\}$

The cover relationships are:

- 1 is directly below 2.
- 1 is directly below 3.
- 2 is directly below 6.
- 3 is directly below 6.

A text representation is:

$$
\begin{array}{c}
6\\
/\quad\backslash\\
2\qquad3\\
\backslash\quad/\\
1
\end{array}
$$

The relation $1\mid6$ is not drawn as a direct edge because it follows by transitivity through 2 or 3.

### How to draw a Hasse diagram

1. Write all elements of the poset.
2. Place minimal elements at the bottom.
3. Place elements above those they cover.
4. Draw a line between $a$ and $b$ when $a\prec b$ and no element lies strictly between them.
5. Do not draw loops or transitive edges.

Here $a\prec b$ means $a\preceq b$ and $a\ne b$.

## 6. Minimal, maximal, least and greatest elements

These terms are related but not identical.

### Least element

An element $l$ is **least** if it is below every element:

$$
l\preceq x\quad\text{for every }x\in A
$$

A least element, if it exists, is unique.

### Greatest element

An element $g$ is **greatest** if every element is below it:

$$
x\preceq g\quad\text{for every }x\in A
$$

A greatest element, if it exists, is unique.

### Minimal element

An element $m$ is minimal if there is no distinct element strictly below it.

### Maximal element

An element $M$ is maximal if there is no distinct element strictly above it.

A poset can have several minimal or maximal elements. A least or greatest element, when it exists, is unique.

### Example

In the divisibility poset $\{1,2,3,6\}$:
- 1 is the least and the only minimal element.
- 6 is the greatest and the only maximal element.

In a poset where two elements are incomparable and both have nothing below them, both may be minimal.

## 7. Upper bounds, lower bounds, supremum and infimum

For a subset $S$ of a poset:

- An **upper bound** is an element $u$ such that $s\preceq u$ for every $s\in S$.
- A **lower bound** is an element $l$ such that $l\preceq s$ for every $s\in S$.
- The **least upper bound** (lub or supremum) is the smallest among all upper bounds, if it exists.
- The **greatest lower bound** (glb or infimum) is the greatest among all lower bounds, if it exists.

For divisibility, “upper” means a common multiple and “lower” means a common divisor, relative to the poset.

These ideas are useful when studying lattices later in the algebraic-structures portion of the unit.

## 8. Well-ordered sets

A **well-order** is a total order in which every nonempty subset has a least element.

Example: The positive integers with their usual order form a well-ordered set.

Every nonempty subset of $\mathbb N=\{1,2,3,\ldots\}$ has a smallest member.

The integers $\mathbb Z$ with the usual order are not well-ordered. For example, the subset:

$$
S=\{\ldots,-3,-2,-1\}
$$

has no least element.

**Important:** Every well-order is a total order, but not every total order is a well-order.

## 9. Worked examples

### Example 1 — Is divisibility a partial order?

On positive integers, define $aRb$ iff $a\mid b$.

- Reflexive: $a=1\cdot a$, so $a\mid a$.
- Antisymmetric: if $a\mid b$ and $b\mid a$ for positive integers, then $a=b$.
- Transitive: if $b=ka$ and $c=lb$ for integers $k,l$, then $c=(lk)a$, so $a\mid c$.

Therefore divisibility is a partial order on positive integers.

### Example 2 — Is this poset a total order?

Consider divisibility on $\{1,2,3,6\}$.

The elements 2 and 3 are incomparable because:
- 2 does not divide 3.
- 3 does not divide 2.

So the poset is not a total order.

### Example 3 — Least vs minimal

In a finite poset with two unrelated bottom elements, both may be minimal. But there is no least element because neither one is below the other.

This is why “minimal” and “least” must not be used interchangeably.

## 10. Common mistakes

1. **Using symmetry instead of antisymmetry:** A partial order requires antisymmetry.
2. **Assuming all pairs are comparable:** That is required only for a total order.
3. **Drawing every relation edge in a Hasse diagram:** Remove loops and transitive edges.
4. **Confusing least with minimal:** Least is below every element; minimal has no strictly smaller element.
5. **Confusing greatest with maximal:** Greatest is above every element; maximal has no strictly larger element.
6. **Assuming a total order is automatically a well-order:** Every nonempty subset must also have a least element for well-ordering.

## 11. Quick revision sheet

| Term | Meaning |
|---|---|
| Partial order | Reflexive + antisymmetric + transitive |
| Poset | Set together with a partial order |
| Comparable | $a\preceq b$ or $b\preceq a$ |
| Total order | Every pair is comparable |
| Hasse diagram | Simplified diagram of a finite poset |
| Least element | Below every element |
| Greatest element | Above every element |
| Minimal element | No distinct element below it |
| Maximal element | No distinct element above it |
| Well-order | Total order where every nonempty subset has a least element |

## 12. Practice questions

1. State the three properties of a partial order.
2. Is $\leq$ on integers a partial order?
3. Under divisibility on $\{1,2,3,6\}$, are 2 and 3 comparable?
4. Is divisibility on $\{1,2,3,6\}$ a total order?
5. What information is removed when drawing a Hasse diagram?
6. Distinguish least and minimal elements.
7. Is every well-order a total order?
8. Why is $\mathbb Z$ with its usual order not well-ordered?
9. In the divisibility poset $\{1,2,3,6\}$, identify the least and greatest elements.
10. Give an example of a partial order that is not a total order.

<details>
<summary><strong>Answer check</strong></summary>

1. Reflexive, antisymmetric and transitive.
2. Yes.
3. No; neither 2 divides 3 nor 3 divides 2.
4. No.
5. Self-loops and edges implied by transitivity; arrowheads are also omitted by convention.
6. Least is below every element; minimal has no distinct element below it.
7. Yes.
8. The subset of negative integers has no least element.
9. Least is 1; greatest is 6.
10. Divisibility on $\{1,2,3,6\}$.

</details>

## 13. Exam-style questions

**2 marks**
- Define a poset.
- Define a total order and a well-order.
- Distinguish minimal and least elements.

**3–4 marks**
- Show that divisibility is a partial order on a specified set.
- Identify comparable and incomparable pairs in a poset.
- Draw a Hasse diagram for a small finite poset.

**5 marks**
- Construct the Hasse diagram of divisibility on the positive divisors of a given integer.
- Explain least, greatest, minimal and maximal elements with examples.
- Distinguish partial orders, total orders and well-orders.

---

## Before moving on

You should now be able to:
- verify whether a relation is a partial order;
- identify a poset and its comparable elements;
- construct and interpret Hasse diagrams;
- distinguish least/greatest from minimal/maximal;
- explain well-ordering.

**Next lesson:** Mappings and Functions — domain, codomain, range, injective, surjective and bijective functions.