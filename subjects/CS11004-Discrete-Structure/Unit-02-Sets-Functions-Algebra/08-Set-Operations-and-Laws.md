# Lesson 08 — Set Operations and Laws

> **Unit II: Set Theory, Functions and Algebraic Structures**  
> **Prerequisite:** Lesson 07 — Set Theory Fundamentals  
> **Learning goal:** Learn how to combine sets, compare their elements, apply set identities and construct Cartesian products.

---

## 1. Why do we need set operations?

Suppose:
- \(A\) is the set of students who know C++.
- \(B\) is the set of students who know Python.

Questions such as “Who knows at least one language?”, “Who knows both?” and “Who knows C++ but not Python?” are answered using set operations.

We will use this example throughout:

\[
U=\{1,2,3,4,5,6,7,8\}
\]

\[
A=\{1,2,3,4\},\qquad B=\{3,4,5,6\}
\]

Here, \(U\) is the universal set for our example.

## 2. Union

The **union** of \(A\) and \(B\) contains every element that belongs to \(A\), or to \(B\), or to both.

Notation: \(A\cup B\).

\[
A\cup B=\{x\mid x\in A\text{ or }x\in B\}
\]

For our example:

\[
\boxed{A\cup B=\{1,2,3,4,5,6\}}
\]

**Memory tip:** Union means combine the elements. Do not list common elements twice.

## 3. Intersection

The **intersection** contains only the elements common to both sets.

Notation: \(A\cap B\).

\[
A\cap B=\{x\mid x\in A\text{ and }x\in B\}
\]

For our example:

\[
\boxed{A\cap B=\{3,4\}}
\]

### Disjoint sets

Two sets are **disjoint** if they have no common elements.

\[
A\cap B=\varnothing
\]

Example: \(\{1,3,5\}\) and \(\{2,4,6\}\) are disjoint.

## 4. Difference

The **difference** \(A-B\) (also written \(A\setminus B\)) contains elements that are in \(A\), but not in \(B\).

\[
A-B=\{x\mid x\in A\text{ and }x\notin B\}
\]

For our example:

\[
\boxed{A-B=\{1,2\}}
\]

Similarly,

\[
\boxed{B-A=\{5,6\}}
\]

**Important:** Difference is not commutative in general:

\[
A-B\ne B-A
\]

Also,

\[
A-A=\varnothing,\qquad A-\varnothing=A
\]

## 5. Complement

The **complement** of \(A\) contains all elements of the universal set \(U\) that are not in \(A\).

Notation: \(A^c\), \(A'\), or \(\overline A\), depending on the textbook.

\[
A^c=U-A
\]

For our example:

\[
\boxed{A^c=\{5,6,7,8\}}
\]

The complement depends on the chosen universal set. If \(U\) changes, the complement may change too.

## 6. Symmetric difference

The **symmetric difference** contains elements that belong to exactly one of the two sets, but not both.

Notation: \(A\triangle B\).

\[
A\triangle B=(A-B)\cup(B-A)
\]

Equivalently,

\[
A\triangle B=(A\cup B)-(A\cap B)
\]

For our example:

\[
\boxed{A\triangle B=\{1,2,5,6\}}
\]

The common elements 3 and 4 are excluded.

## 7. Cartesian product

The **Cartesian product** of sets \(A\) and \(B\), written \(A\times B\), is the set of all ordered pairs \((a,b)\) where \(a\in A\) and \(b\in B\).

\[
A\times B=\{(a,b)\mid a\in A,\ b\in B\}
\]

Example: Let \(P=\{1,2\}\) and \(Q=\{x,y\}\).

\[
P\times Q=\{(1,x),(1,y),(2,x),(2,y)\}
\]

But:

\[
Q\times P=\{(x,1),(x,2),(y,1),(y,2)\}
\]

Therefore, in general:

\[
\boxed{A\times B\ne B\times A}
\]

This is because ordered pairs care about position: \((a,b)\) is generally different from \((b,a)\).

### Cardinality of a Cartesian product

If \(A\) and \(B\) are finite sets, then:

\[
\boxed{|A\times B|=|A|\cdot|B|}
\]

For the example, \(|P|=2\) and \(|Q|=2\), so \(|P\times Q|=2\cdot2=4\).

If either set is empty, the Cartesian product is empty:

\[
A\times\varnothing=\varnothing
\]

## 8. Visualising operations with Venn diagrams

Imagine two overlapping circles labelled \(A\) and \(B\), inside a rectangle labelled \(U\).

- **Union \(A\cup B\):** shade both circles, including the overlap.
- **Intersection \(A\cap B\):** shade only the overlapping region.
- **Difference \(A-B\):** shade only the part of circle \(A\) outside circle \(B\).
- **Complement \(A^c\):** shade the region inside the rectangle but outside circle \(A\).
- **Symmetric difference:** shade the non-overlapping parts of both circles.

For exams, draw the universal set as a rectangle and each set as a circle. Shade only the required region.

## 9. Laws of set algebra

Let \(A,B,C\) be subsets of a universal set \(U\).

### 9.1 Identity laws

\[
A\cup\varnothing=A
\]

\[
A\cap U=A
\]

### 9.2 Domination laws

\[
A\cup U=U
\]

\[
A\cap\varnothing=\varnothing
\]

### 9.3 Idempotent laws

\[
A\cup A=A
\]

\[
A\cap A=A
\]

### 9.4 Complement laws

\[
A\cup A^c=U
\]

\[
A\cap A^c=\varnothing
\]

\[
(A^c)^c=A
\]

\[
\varnothing^c=U,\qquad U^c=\varnothing
\]

### 9.5 Commutative laws

\[
A\cup B=B\cup A
\]

\[
A\cap B=B\cap A
\]

### 9.6 Associative laws

\[
(A\cup B)\cup C=A\cup(B\cup C)
\]

\[
(A\cap B)\cap C=A\cap(B\cap C)
\]

### 9.7 Distributive laws

\[
A\cap(B\cup C)=(A\cap B)\cup(A\cap C)
\]

\[
A\cup(B\cap C)=(A\cup B)\cap(A\cup C)
\]

### 9.8 Absorption laws

\[
A\cup(A\cap B)=A
\]

\[
A\cap(A\cup B)=A
\]

### 9.9 De Morgan's laws

These are especially important:

\[
\boxed{(A\cup B)^c=A^c\cap B^c}
\]

\[
\boxed{(A\cap B)^c=A^c\cup B^c}
\]

**In words:**
- Complement of a union = intersection of complements.
- Complement of an intersection = union of complements.

These laws are analogous to De Morgan's laws in propositional logic.

## 10. Worked examples

### Example 1 — Find union, intersection and differences

Let:

\[
A=\{1,2,3,4\},\quad B=\{3,4,5,6\}
\]

**Solution:**

\[
A\cup B=\{1,2,3,4,5,6\}
\]

\[
A\cap B=\{3,4\}
\]

\[
A-B=\{1,2\},\quad B-A=\{5,6\}
\]

### Example 2 — Find complements

Let:

\[
U=\{1,2,3,4,5,6,7,8,9\}
\]

\[
A=\{2,4,6,8\}
\]

Then:

\[
A^c=U-A=\boxed{\{1,3,5,7,9\}}
\]

### Example 3 — Verify De Morgan's first law

Let:

\[
U=\{1,2,3,4,5,6\}
\]

\[
A=\{1,2,3\},\quad B=\{3,4\}
\]

Left-hand side:

\[
A\cup B=\{1,2,3,4\}
\]

\[
(A\cup B)^c=\{5,6\}
\]

Right-hand side:

\[
A^c=\{4,5,6\},\quad B^c=\{1,2,5,6\}
\]

\[
A^c\cap B^c=\{5,6\}
\]

Both sides are equal. Hence:

\[
(A\cup B)^c=A^c\cap B^c
\]

### Example 4 — Find a Cartesian product

Let \(A=\{a,b\}\) and \(B=\{1,2,3\}\).

\[
A\times B=
\{(a,1),(a,2),(a,3),(b,1),(b,2),(b,3)\}
\]

There are \(2\times3=6\) ordered pairs.

## 11. Useful counting formula: two-set inclusion-exclusion

For finite sets \(A\) and \(B\):

\[
\boxed{|A\cup B|=|A|+|B|-|A\cap B|}
\]

Why subtract the intersection? When adding \(|A|\) and \(|B|\), common elements are counted twice. Subtracting the intersection once makes each element count exactly once.

Example: 30 students know C++, 22 know Python, and 10 know both.

\[
|A\cup B|=30+22-10=\boxed{42}
\]

So 42 students know at least one of the two languages.

This formula will be developed further in the combinatorics unit.

## 12. Common mistakes

1. **Union vs intersection:** Union includes elements in either set; intersection includes only common elements.
2. **Difference order:** \(A-B\) and \(B-A\) are generally different.
3. **Complement without a universal set:** Always identify \(U\) before finding a complement.
4. **Cartesian product order:** \((a,b)\) and \((b,a)\) are generally different.
5. **Double-counting in union:** Subtract the intersection in the two-set counting formula.
6. **Misusing De Morgan's laws:** Complement changes union into intersection and intersection into union.

## 13. Quick revision sheet

| Operation | Meaning |
|---|---|
| \(A\cup B\) | In \(A\), or \(B\), or both |
| \(A\cap B\) | In both \(A\) and \(B\) |
| \(A-B\) | In \(A\), not in \(B\) |
| \(A^c\) | In \(U\), not in \(A\) |
| \(A\triangle B\) | In exactly one of \(A,B\) |
| \(A\times B\) | All ordered pairs \((a,b)\) |
| \(|A\times B|\) | \(|A||B|\), for finite sets |
| \(|A\cup B|\) | \(|A|+|B|-|A\cap B|\) |

## 14. Practice questions

Let:

\[
U=\{1,2,3,4,5,6,7,8,9,10\}
\]

\[
A=\{1,2,3,4,5\},\quad B=\{4,5,6,7\}
\]

1. Find \(A\cup B\).
2. Find \(A\cap B\).
3. Find \(A-B\) and \(B-A\).
4. Find \(A^c\).
5. Find \(A\triangle B\).
6. Are \(A\) and \(B\) disjoint?
7. If \(P=\{a,b\}\) and \(Q=\{0,1\}\), list \(P\times Q\).
8. State the two De Morgan's laws.
9. If \(|A|=18\), \(|B|=14\), and \(|A\cap B|=6\), find \(|A\cup B|\).
10. Simplify \(A\cup(A\cap B)\).

<details>
<summary><strong>Answer check</strong></summary>

1. \(\{1,2,3,4,5,6,7\}\)
2. \(\{4,5\}\)
3. \(A-B=\{1,2,3\}\), \(B-A=\{6,7\}\)
4. \(\{6,7,8,9,10\}\)
5. \(\{1,2,3,6,7\}\)
6. No, because \(A\cap B=\{4,5\}\ne\varnothing\).
7. \(\{(a,0),(a,1),(b,0),(b,1)\}\)
8. \((A\cup B)^c=A^c\cap B^c\) and \((A\cap B)^c=A^c\cup B^c\).
9. \(18+14-6=26\)
10. \(A\), by the absorption law.

</details>

## 15. Exam-style questions

**2 marks**
- Define union, intersection and difference of two sets.
- What are disjoint sets?
- Define the Cartesian product of two sets.

**3–4 marks**
- For given sets and a universal set, calculate union, intersection, difference and complement.
- Verify one of De Morgan's laws using actual sets.
- Find the Cartesian product and its cardinality.

**5 marks**
- State and prove De Morgan's laws using element-wise arguments.
- Prove the distributive laws of set algebra.
- In a class survey, use the inclusion-exclusion formula to find how many people belong to at least one group.

---

## Before moving on

You should now be able to:
- calculate the standard set operations;
- draw and interpret Venn diagrams;
- apply set identities and De Morgan's laws;
- construct Cartesian products;
- use the two-set inclusion-exclusion formula.

**Next lesson:** Cardinality and Countability — finite and infinite sets, comparing sizes of sets, countable sets and counting principles.
