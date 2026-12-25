# Lesson 51 — Logic: Proof Strategies and Equivalence Drills

## 1. Translate before proving
A statement such as “if n is even, then n² is even” has the form P → Q. A direct proof assumes P and derives Q. A proof of the converse Q → P is a separate task.

## 2. Core equivalences
- Implication: \(p\to q\equiv\neg p\lor q\).
- Contrapositive: \(p\to q\equiv\neg q\to\neg p\).
- De Morgan: \(\neg(p\land q)\equiv\neg p\lor\neg q\).
- Biconditional: \(p\leftrightarrow q\equiv(p\to q)\land(q\to p)\).

## 3. Worked proof
Prove that the sum of two odd integers is even.
Let the integers be \(a=2m+1\) and \(b=2n+1\), where m,n are integers.
Then \(a+b=2(m+n+1)\), which is divisible by 2. Hence the sum is even.

## 4. Counterexample technique
To disprove “every prime is odd”, one counterexample is sufficient: 2 is prime and even. A counterexample must satisfy the hypothesis and violate the conclusion.

## 5. Quantifier negation
\(\neg(\forall x\,P(x))\equiv\exists x\,\neg P(x)\).
\(\neg(\exists x\,P(x))\equiv\forall x\,\neg P(x)\).
Example: “Every student passed” negates to “There exists a student who did not pass.”

## 6. Practice
1. Prove the sum of an even integer and an odd integer is odd.
2. Disprove: \(n^2+n+41\) is prime for every integer n.
3. Negate: Every real number has a larger real number.
4. Prove \(p\to q\) and its contrapositive are equivalent.

**Checks:** 2) n=40 gives 1681=41². 3) There exists a real number with no larger real number (false over R, so the original is true). The negation is \(\exists x\in\mathbb R\,\forall y\in\mathbb R: y\le x\).

## Exam tip
State the domain, identify the logical form, and distinguish a converse from a contrapositive.