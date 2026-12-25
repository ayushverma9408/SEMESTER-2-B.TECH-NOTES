# Lesson 84 — Equivalence Relations, Partitions and Posets: Deep Dive

## 1. Equivalence classes

For an equivalence relation R on A, the class of a is:
\[
[a]=\{x\in A:xRa\}.
\]
Two useful facts:
- Every element belongs to its own class.
- Two equivalence classes are either identical or disjoint.

If \([a]\cap[b]\ne\varnothing\), choose c in the intersection. Then \(cRa\) and \(cRb\). Symmetry and transitivity imply \(aRb\), and this makes the classes equal.

## 2. Constructing a partition from a relation

On \(\mathbb Z\), define:
\[
aRb\iff 3\mid(a-b).
\]
The classes are:
\[
[0]=\{\ldots,-6,-3,0,3,6,\ldots\},
\]
\[
[1]=\{\ldots,-5,-2,1,4,7,\ldots\},
\]
\[
[2]=\{\ldots,-4,-1,2,5,8,\ldots\}.
\]
These three classes partition the integers.

## 3. Partition to equivalence relation

Given a partition of A, define aRb exactly when a and b belong to the same block. This is:
- reflexive: every element is in one block;
- symmetric: same block works both ways;
- transitive: if a,b share a block and b,c share a block, the blocks are the same, so a,c share it.

Thus partitions and equivalence relations describe the same grouping idea.

## 4. Poset terminology

For a partial order:
- minimal: no distinct element lies below it;
- maximal: no distinct element lies above it;
- least: lies below every element;
- greatest: lies above every element.

A least element, if it exists, is unique. A minimal element need not be unique. Likewise for maximal and greatest.

## 5. Example: divisibility on a set

Let \(A=\{1,2,3,4,6,12\}\), ordered by divisibility.

- Least element: 1.
- Greatest element: 12.
- 2 and 3 are incomparable.
- 4 and 6 are incomparable.
- Minimal element: 1 only.
- Maximal element: 12 only.

A cover relation \(a\prec b\) means a divides b and there is no distinct c in A with a divides c and c divides b.

The Hasse diagram cover edges are:
\[
1\prec2,\ 1\prec3,\ 2\prec4,\ 2\prec6,\ 3\prec6,\ 4\prec12,\ 6\prec12.
\]

## 6. Total order versus partial order

A total order additionally requires every pair to be comparable. Divisibility is not total on the example because neither 2 divides 3 nor 3 divides 2.

## 7. Practice

1. On integers, define aRb iff \(a\equiv b\pmod5\). List the number of equivalence classes.
2. In the divisibility poset \(\{1,2,3,6\}\), identify incomparable pairs.
3. Can a poset have two distinct least elements?
4. Can it have two maximal elements but no greatest element?
5. Explain why subset inclusion on a power set is a partial order.

### Answers

1. Five classes, represented by residues 0,1,2,3,4.
2. 2 and 3 are incomparable.
3. No. If a and b are both least, then a≤b and b≤a; antisymmetry gives a=b.
4. Yes. For example, \(\{1\},\{2\}\) are both maximal in the poset consisting of those two incomparable elements.
5. Reflexive, antisymmetric and transitive.

## Exam checklist

For relations, test properties using definitions and arbitrary elements. For posets, do not confuse minimal with least or maximal with greatest.
