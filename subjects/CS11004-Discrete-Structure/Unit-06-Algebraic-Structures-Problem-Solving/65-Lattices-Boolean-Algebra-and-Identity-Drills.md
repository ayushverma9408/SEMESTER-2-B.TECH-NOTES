# Lesson 65 — Lattices, Boolean Algebra and Identity Drills

## 1. Lattice from a partial order

A lattice is a partially ordered set in which every pair of elements has:
- a **meet**: greatest lower bound;
- a **join**: least upper bound.

For the power set \(P(S)\), ordered by subset inclusion:
- meet is intersection;
- join is union.

For example, in \(P(\{a,b\})\), the meet of \(\{a\}\) and \(\{b\}\) is \(\varnothing\), while their join is \(\{a,b\}\).

## 2. Lattice laws

Meet \(\wedge\) and join \(\vee\) satisfy:
- Idempotent: \(a\wedge a=a\), \(a\vee a=a\).
- Commutative: \(a\wedge b=b\wedge a\), and similarly for join.
- Associative: grouping does not matter.
- Absorption:
\[
a\wedge(a\vee b)=a,\qquad a\vee(a\wedge b)=a.
\]

A lattice is **bounded** if it has a least element 0 and greatest element 1.

It is **complemented** if each \(a\) has an element \(a'\) with \(a\wedge a'=0\) and \(a\vee a'=1\).

## 3. Boolean algebra

A Boolean algebra is a complemented distributive lattice. Its operations are commonly written as AND, OR and NOT.

For sets:
- AND corresponds to intersection;
- OR corresponds to union;
- NOT corresponds to complement relative to a fixed universal set.

For logic:
- AND corresponds to conjunction;
- OR corresponds to disjunction;
- NOT corresponds to negation.

## 4. Essential Boolean identities

| Name | Identity |
|---|---|
| Identity | \(a\land1=a\), \(a\lor0=a\) |
| Domination | \(a\lor1=1\), \(a\land0=0\) |
| Idempotent | \(a\lor a=a\), \(a\land a=a\) |
| Complement | \(a\lor a'=1\), \(a\land a'=0\) |
| Double negation | \((a')'=a\) |
| De Morgan | \((a\land b)'=a'\lor b'\) |
| De Morgan | \((a\lor b)'=a'\land b'\) |
| Absorption | \(a\lor(a\land b)=a\) |

## 5. Simplification example

Simplify \(a\land(a\lor b)\).

By the absorption law, the expression equals \(a\). No truth table is necessary if the identity is recognised.

Another example:
\[
(a\land b)\lor(a\land b')=a\land(b\lor b')=a\land1=a.
\]
The steps use distributivity, complement and identity.

## 6. Worked set example

Let universal set \(U=\{1,2,3,4,5\}\), \(A=\{1,2,3\}\), and \(B=\{3,4\}\).
- \(A\cap B=\{3\}\).
- \(A\cup B=\{1,2,3,4\}\).
- \(A'=\{4,5\}\).
- \(A'\cup B'=(A\cap B)'=\{1,2,4,5\}\).

## Practice

1. In a power-set lattice, identify meet and join.
2. Simplify \(x\lor(x\land y)\).
3. Write the complement of \(A\cup B\).
4. What extra property distinguishes a Boolean algebra from an arbitrary lattice?

### Answers

1. Intersection and union, respectively.
2. \(x\), by absorption.
3. \(A'\cap B'\), by De Morgan's law.
4. It is distributive and complemented (with the bounded lattice structure).