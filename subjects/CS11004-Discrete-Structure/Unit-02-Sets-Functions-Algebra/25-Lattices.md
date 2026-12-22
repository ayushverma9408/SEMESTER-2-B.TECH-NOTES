# Lesson 25 — Lattices

> **Unit II: Set Theory, Functions and Algebraic Structures**  
> **Prerequisite:** Relations, partial orders and Hasse diagrams  
> **Learning goal:** Understand lattices as special partially ordered sets in which every pair has a greatest lower bound and least upper bound.

---

## 1. Recall: partially ordered sets

A **partially ordered set (poset)** is a set $P$ together with a relation $\leq$ that is:
1. Reflexive: $a\leq a$.
2. Antisymmetric: if $a\leq b$ and $b\leq a$, then $a=b$.
3. Transitive: if $a\leq b$ and $b\leq c$, then $a\leq c$.

A Hasse diagram is a convenient way to represent a finite poset.

A lattice is a special kind of poset.

## 2. Greatest lower bound and least upper bound

Take two elements $a,b$ in a poset.

A **lower bound** is an element below both $a$ and $b$.

The **greatest lower bound (GLB)** is the largest element among their common lower bounds. It is also called the **meet**:

$$
\boxed{a\wedge b}
$$

An **upper bound** is an element above both $a$ and $b$.

The **least upper bound (LUB)** is the smallest element among their common upper bounds. It is also called the **join**:

$$
\boxed{a\vee b}
$$

The symbols $\wedge$ and $\vee$ are read as meet and join.

## 3. Definition of a lattice

A poset $(L,\leq)$ is a **lattice** if every pair of elements $a,b\in L$ has:
- a unique greatest lower bound $a\wedge b$;
- a unique least upper bound $a\vee b$.

In short, every pair must have both a meet and a join.

The meet and join are unique because of antisymmetry.

## 4. Example: Divisors of 12

Consider:

$$
D=\{1,2,3,4,6,12\}
$$

ordered by divisibility.

For two elements:
- their meet is their greatest common divisor;
- their join is their least common multiple, provided it belongs to the set.

For example:

$$
4\wedge6=\gcd(4,6)=2
$$

$$
4\vee6=\operatorname{lcm}(4,6)=12
$$

Both are in $D$. The same is true for every pair of elements, so this poset is a lattice.

## 5. Example: Power set ordered by inclusion

Let:

$$
S=\{a,b\}
$$

Its power set is:

$$
\mathcal P(S)=\{\varnothing,\{a\},\{b\},\{a,b\}\}
$$

Order the subsets by inclusion.

For any two subsets $A,B$:

$$
A\wedge B=A\cap B
$$

$$
A\vee B=A\cup B
$$

Intersection is the greatest subset contained in both; union is the least subset containing both.

Therefore the power set under inclusion forms a lattice.

## 6. Meet and join: important properties

For all $a,b,c$ in a lattice:

### Commutative laws

$$
a\wedge b=b\wedge a
$$

$$
a\vee b=b\vee a
$$

### Associative laws

$$
(a\wedge b)\wedge c=a\wedge(b\wedge c)
$$

$$
(a\vee b)\vee c=a\vee(b\vee c)
$$

### Idempotent laws

$$
a\wedge a=a,\qquad a\vee a=a
$$

### Absorption laws

$$
a\wedge(a\vee b)=a
$$

$$
a\vee(a\wedge b)=a
$$

These laws are useful when simplifying lattice expressions.

## 7. Bounded lattices

A lattice is **bounded** if it has:
- a least element, denoted $0$;
- a greatest element, denoted $1$.

For the power set ordered by inclusion:
- least element is $\varnothing$;
- greatest element is $S$.

Thus:

$$
\varnothing\subseteq A\subseteq S
$$

for every subset $A$ of $S$.

## 8. Complemented lattices

In a bounded lattice, an element $b$ is a complement of $a$ if:

$$
a\wedge b=0
$$

and:

$$
a\vee b=1
$$

In the power-set lattice, the complement of a subset $A$ is its set complement $S\setminus A$.

A complemented lattice need not be distributive. Do not assume all complemented lattices are Boolean algebras.

## 9. Distributive lattices

A lattice is **distributive** if meet and join distribute over each other:

$$
a\wedge(b\vee c)
=(a\wedge b)\vee(a\wedge c)
$$

and:

$$
a\vee(b\wedge c)
=(a\vee b)\wedge(a\vee c)
$$

The power-set lattice is distributive because intersection distributes over union and union distributes over intersection.

## 10. Total order vs partial order

A total order is a partial order in which every pair of elements is comparable.

A total order forms a lattice:
- meet is the smaller of the two elements;
- join is the larger of the two elements.

A general lattice need not be totally ordered. For example, in the power set of $\{a,b\}$, the sets $\{a\}$ and $\{b\}$ are incomparable under inclusion, but they still have a meet and join.

## 11. Worked example

Let $A=\{1,2\}$ and $B=\{2,3\}$, ordered by inclusion in $\mathcal P(\{1,2,3\})$.

Their meet is:

$$
A\wedge B=A\cap B=\{2\}
$$

Their join is:

$$
A\vee B=A\cup B=\{1,2,3\}
$$

So the pair has both a greatest lower bound and least upper bound.

## 12. How to test a finite poset for being a lattice

For every pair of elements $a,b$:

1. List their common lower bounds.
2. Check whether there is a greatest one.
3. List their common upper bounds.
4. Check whether there is a least one.
5. Repeat for every pair.

If even one pair lacks a meet or a join, the poset is not a lattice.

In a Hasse diagram, do not assume the visually nearest common element is automatically the required bound; verify the order relations.

## 13. Common mistakes

1. **Confusing meet with join:** Meet is GLB; join is LUB.
2. **Thinking every poset is a lattice:** Some pairs may lack a GLB or LUB.
3. **Assuming a lattice must be a total order:** Incomparable elements are allowed.
4. **Confusing bounded and complemented:** Bounded means least and greatest elements exist; complemented adds a complement for every element.
5. **Assuming complemented implies distributive:** Both properties are needed for a Boolean algebra in the usual finite lattice characterization.

## 14. Quick revision sheet

| Concept | Meaning |
|---|---|
| Poset | Reflexive, antisymmetric and transitive order |
| Meet $a\wedge b$ | Greatest lower bound |
| Join $a\vee b$ | Least upper bound |
| Lattice | Every pair has a meet and join |
| Bounded lattice | Has least and greatest elements |
| Complement | Meet is 0 and join is 1 |
| Distributive lattice | Meet and join distribute over each other |

## 15. Practice questions

1. Define a lattice.
2. What is the meet of two elements?
3. What is the join of two elements?
4. In the divisibility order, find the meet and join of 4 and 6.
5. In a power-set lattice, what are meet and join?
6. Identify the least and greatest elements of $\mathcal P(S)$ under inclusion.
7. Does a lattice have to be totally ordered?
8. What additional properties make a lattice bounded?
9. State the two distributive laws.
10. Explain how to test a finite poset for being a lattice.

<details>
<summary><strong>Answer check</strong></summary>

1. A poset in which every pair has a unique GLB and LUB.
2. Greatest lower bound.
3. Least upper bound.
4. Meet is 2; join is 12.
5. Intersection and union, respectively.
6. $\varnothing$ and $S$.
7. No; incomparable elements are allowed.
8. It must have a least and a greatest element.
9. $a\wedge(b\vee c)=(a\wedge b)\vee(a\wedge c)$ and $a\vee(b\wedge c)=(a\vee b)\wedge(a\vee c)$.
10. Check every pair for existence of both a greatest lower bound and a least upper bound.

</details>

## 16. Exam-style questions

**2 marks**
- Define meet and join.
- Define a lattice and a bounded lattice.
- State the absorption laws.

**3–4 marks**
- Find meet and join in a divisibility poset.
- Show that a power set under inclusion forms a lattice.
- Test a given finite poset for the lattice property.

**5 marks**
- Explain bounded, complemented and distributive lattices with examples.
- Prove that the power set under inclusion forms a lattice.
- Use a Hasse diagram to find GLBs and LUBs for specified pairs.

---

## Before moving on

You should now be able to identify meet and join, recognize lattices and classify bounded, complemented and distributive lattices.

**Next lesson:** Boolean Algebra.