# Lesson 53 — Relations: Equivalence and Poset Problem-Solving

## 1. Test properties systematically
For a relation R on A:
- Reflexive: every a satisfies aRa.
- Symmetric: aRb implies bRa.
- Antisymmetric: aRb and bRa together imply a=b.
- Transitive: aRb and bRc imply aRc.

Symmetric and antisymmetric are not opposites.

## 2. Worked example: congruence
On integers define aRb iff \(a\equiv b\pmod 4\).
It is reflexive because 4 divides a−a; symmetric because divisibility is preserved under negation; transitive because if 4 divides a−b and b−c, it divides a−c. Thus R is an equivalence relation.

Its classes are [0], [1], [2], [3] modulo 4.

## 3. Worked example: divisibility
On positive integers, define aRb iff a divides b.
It is reflexive and transitive. It is antisymmetric: if a|b and b|a for positive integers, then a=b. It is not symmetric: 2|4 but 4 does not divide 2. Therefore it is a partial order.

## 4. Hasse diagram reminders
Draw an edge only for a cover relation: x<y with no z strictly between them. Omit loops, arrowheads and transitive edges. Minimal does not necessarily mean least; maximal does not necessarily mean greatest.

## 5. Practice
1. On {1,2,3}, is the relation “same parity” an equivalence relation?
2. On positive integers, is ≤ a partial order?
3. In the divisibility poset on {1,2,3,6}, identify least and greatest elements.

**Answers:** 1) Yes; classes {1,3} and {2}. 2) Yes; it is reflexive, antisymmetric and transitive. 3) Least 1 and greatest 6.

## Exam checklist
Name the property, write its quantified condition, and either prove it for arbitrary elements or give a valid counterexample.