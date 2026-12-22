# Lesson 13 — Equivalence Relations and Partitions

> **Unit II: Set Theory, Functions and Algebraic Structures**  
> **Prerequisite:** Lesson 12 — Properties of Relations  
> **Learning goal:** Recognize equivalence relations, find equivalence classes and understand how they partition a set.

---

## 1. What is an equivalence relation?

An **equivalence relation** is a relation that is all three of the following:

1. Reflexive
2. Symmetric
3. Transitive

If $R$ is an equivalence relation on $A$, we write:

$$
\boxed{R\text{ is reflexive, symmetric and transitive}}
$$

Antisymmetry is not required.

### Familiar example: Equality

For any set, equality satisfies:
- $a=a$ (reflexive),
- if $a=b$, then $b=a$ (symmetric),
- if $a=b$ and $b=c$, then $a=c$ (transitive).

Therefore, equality is an equivalence relation.

## 2. Equivalence classes

If $R$ is an equivalence relation on $A$, the **equivalence class** of $a\in A$ is the set of all elements related to $a$.

Notation:

$$
[a]=\{x\in A\mid xRa\}
$$

Because the relation is symmetric, we can equivalently describe it using $aRx$.

### Example: Congruence modulo 3

Let $A=\mathbb Z$ and define:

$$
aRb\iff a\equiv b\pmod 3
$$

This means 3 divides $a-b$.

The equivalence classes are determined by the possible remainders after division by 3:

$$
[0]=\{\ldots,-6,-3,0,3,6,\ldots\}
$$

$$
[1]=\{\ldots,-5,-2,1,4,7,\ldots\}
$$

$$
[2]=\{\ldots,-4,-1,2,5,8,\ldots\}
$$

Every integer belongs to exactly one of these three classes.

## 3. Proving congruence modulo n is an equivalence relation

Define on integers:

$$
aRb\iff n\mid(a-b),\qquad n\geq1
$$

We check the three properties.

### Reflexive

For every integer $a$:

$$
a-a=0
$$

Since $n$ divides 0, $aRa$. Hence reflexive.

### Symmetric

Assume $aRb$. Then:

$$
a-b=kn
$$

for some integer $k$. Therefore:

$$
b-a=(-k)n
$$

Since $-k$ is an integer, $bRa$. Hence symmetric.

### Transitive

Assume $aRb$ and $bRc$. Then:

$$
a-b=kn,\qquad b-c=ln
$$

for integers $k,l$. Adding:

$$
a-c=(k+l)n
$$

Thus $n$ divides $a-c$, so $aRc$. Hence transitive.

Therefore, congruence modulo $n$ is an equivalence relation.

## 4. Partitions

A **partition** of a nonempty set $A$ is a collection of nonempty subsets of $A$ such that:

1. Every element of $A$ belongs to one of the subsets.
2. No element belongs to two different subsets.
3. Every subset in the collection is nonempty.

In other words, a partition divides a set into non-overlapping groups whose union is the whole set.

### Example

Let:

$$
A=\{1,2,3,4,5,6\}
$$

One partition is:

$$
P=\{\{1,3,5\},\{2,4,6\}\}
$$

The blocks are disjoint and their union is $A$.

This is not a partition:

$$
\{\{1,2,3\},\{3,4,5,6\}\}
$$

because the element 3 appears in both blocks.

It is also not a partition if an element is omitted from all blocks.

## 5. Equivalence relations and partitions are connected

A central theorem of discrete mathematics states:

**Every equivalence relation on a set determines a partition of that set, and every partition determines an equivalence relation.**

### From an equivalence relation to a partition

Take all distinct equivalence classes:

$$
A/R=\{[a]\mid a\in A\}
$$

These classes:
- are nonempty;
- cover all of $A$;
- are either equal or disjoint.

Therefore, they form a partition.

### Why are two equivalence classes either equal or disjoint?

Suppose $[a]$ and $[b]$ have at least one common element $x$.

Then $xRa$ and $xRb$ (or their symmetric forms). Using symmetry and transitivity, we can show $aRb$.

Once $aRb$, every element related to $a$ is related to $b$, and vice versa. Hence:

$$
[a]=[b]
$$

So two equivalence classes cannot partially overlap: they must be identical or disjoint.

### From a partition to an equivalence relation

Suppose a set is divided into blocks. Define:

$$
aRb\iff a\text{ and }b\text{ belong to the same block}
$$

Then:
- every element is in the same block as itself (reflexive);
- if $a$ and $b$ share a block, so do $b$ and $a$ (symmetric);
- if $a,b$ share a block and $b,c$ share a block, then $a,c$ share that block (transitive).

Thus this is an equivalence relation.

## 6. Worked example: Find classes and partition

Let:

$$
A=\{1,2,3,4,5,6\}
$$

Define $aRb$ if $a$ and $b$ have the same parity.

The even elements form one class:

$$
[2]=\{2,4,6\}
$$

The odd elements form another:

$$
[1]=\{1,3,5\}
$$

Thus the distinct equivalence classes are:

$$
\boxed{A/R=\{\{1,3,5\},\{2,4,6\}\}}
$$

These classes form a partition of $A$.

## 7. How to solve equivalence-relation questions in exams

For a relation given by a formula:

1. Write the underlying set clearly.
2. Check reflexivity using an arbitrary element.
3. Assume $aRb$ and prove $bRa$ for symmetry.
4. Assume $aRb$ and $bRc$ and prove $aRc$ for transitivity.
5. If all three hold, identify the equivalence classes.
6. Remove duplicate classes when writing the partition.

For a finite relation given by ordered pairs, check the required pairs directly.

## 8. Common mistakes

1. **Including antisymmetry:** It is not part of the definition of equivalence relation.
2. **Listing the same class repeatedly:** If $[a]=[b]$, list it only once in the quotient set.
3. **Allowing partial overlap:** Distinct equivalence classes must be disjoint.
4. **Missing an element:** Equivalence classes must cover the original set.
5. **Confusing a class with a partition:** A class is one block; a partition is the collection of all blocks.
6. **Assuming every relation is an equivalence relation:** It must satisfy all three properties.

## 9. Quick revision sheet

| Concept | Key point |
|---|---|
| Equivalence relation | Reflexive + symmetric + transitive |
| Equivalence class | $[a]=\{x\in A:xRa\}$ |
| Quotient set | $A/R=\{[a]:a\in A\}$ |
| Partition | Nonempty, disjoint blocks covering $A$ |
| Modulo n | $aRb$ iff $n\mid(a-b)$ |
| Class relationship | Any two classes are equal or disjoint |

## 10. Practice questions

1. What three properties define an equivalence relation?
2. Is equality an equivalence relation? Explain briefly.
3. On $\mathbb Z$, define $aRb$ iff $a-b$ is divisible by 4. List the distinct classes using remainders.
4. Is $\{\{1,2\},\{3,4\}\}$ a partition of $\{1,2,3,4\}$?
5. Is $\{\{1,2\},\{2,3\},\{4\}\}$ a partition of $\{1,2,3,4\}$?
6. Find the equivalence classes on $\{1,2,3,4,5,6\}$ under “has the same parity.”
7. Explain why two equivalence classes are either equal or disjoint.
8. Define a relation from a given partition by using the phrase “same block.”

<details>
<summary><strong>Answer check</strong></summary>

1. Reflexive, symmetric and transitive.
2. Yes; equality satisfies all three.
3. Four classes: remainders 0, 1, 2 and 3 modulo 4.
4. Yes.
5. No; the blocks overlap at 2.
6. $\{\{1,3,5\},\{2,4,6\}\}$.
7. If two classes share an element, symmetry and transitivity imply their representatives are related, making the classes equal.
8. $aRb$ iff $a$ and $b$ belong to the same block. This is an equivalence relation.

</details>

## 11. Exam-style questions

**2 marks**
- Define an equivalence relation.
- Define an equivalence class and quotient set.
- What is a partition of a set?

**3–4 marks**
- Find equivalence classes under congruence modulo 3 or 4.
- Determine whether a collection of subsets is a partition.
- Prove that congruence modulo $n$ is an equivalence relation.

**5 marks**
- Prove that every equivalence relation induces a partition.
- Explain the correspondence between partitions and equivalence relations with an example.

---

## Before moving on

You should now be able to:
- identify equivalence relations;
- prove congruence modulo $n$ is an equivalence relation;
- calculate equivalence classes;
- form quotient sets and partitions;
- explain the connection between partitions and equivalence relations.

**Next lesson:** Partial Orders, Posets and Hasse Diagrams — ordering elements when not every pair must be comparable.