# CS11004 — Unit I Question Bank: Logic

**Official unit scope:** Propositions and logical connectives; logical equivalences; predicates and quantifiers; rules of inference; introduction to proofs and proof methods; weak and strong mathematical induction.

**Source alignment:** Prepared against the six Unit I lesson files in `subjects/CS11004-Discrete-Structure/Unit-01-Logic/`. The repository also contains Tutorial 01, Assignment 1 and an older midsem paper. Questions below are newly authored practice unless explicitly labelled otherwise; they are not claimed to be copied from those documents or verified PYQs. Consult the original PDFs for the instructor's exact wording and marks.

## 1. Syllabus checklist

- [ ] Identify propositions, open sentences and compound propositions.
- [ ] Translate English statements into symbols, especially “if”, “only if” and “iff”.
- [ ] Construct truth tables and classify tautologies, contradictions and contingencies.
- [ ] Prove logical equivalences using truth tables and laws.
- [ ] Apply implication, contrapositive, converse, inverse and De Morgan's laws.
- [ ] Translate predicates and quantified statements; negate nested quantifiers.
- [ ] Test argument validity using rules of inference.
- [ ] Write direct, contrapositive, contradiction and proof-by-cases arguments.
- [ ] Complete ordinary and strong induction proofs with correct base cases.

## 2. Formula and theorem sheet

### Propositional connectives

| Operation | Symbol | Truth condition |
|---|---|---|
| Negation | $\neg p$ | True exactly when $p$ is false |
| Conjunction | $p\land q$ | Both true |
| Inclusive disjunction | $p\lor q$ | At least one true |
| Implication | $p\to q$ | False only for $p=T,q=F$ |
| Biconditional | $p\leftrightarrow q$ | Same truth value |

Useful transformations:

$$p\to q\equiv\neg p\lor q$$
$$p\to q\equiv\neg q\to\neg p$$
$$p\leftrightarrow q\equiv(p\to q)\land(q\to p)$$

Converse of $p\to q$ is $q\to p$; inverse is $\neg p\to\neg q$. Neither is generally equivalent to the original. The contrapositive is equivalent.

### Standard logical laws

| Law | Equivalence |
|---|---|
| Identity | $p\land T\equiv p$; $p\lor F\equiv p$ |
| Domination | $p\lor T\equiv T$; $p\land F\equiv F$ |
| Idempotent | $p\lor p\equiv p$; $p\land p\equiv p$ |
| Double negation | $\neg\neg p\equiv p$ |
| Complement | $p\lor\neg p\equiv T$; $p\land\neg p\equiv F$ |
| Commutative | $p\lor q\equiv q\lor p$; $p\land q\equiv q\land p$ |
| Distributive | $p\land(q\lor r)\equiv(p\land q)\lor(p\land r)$ |
| Distributive | $p\lor(q\land r)\equiv(p\lor q)\land(p\lor r)$ |
| De Morgan | $\neg(p\land q)\equiv\neg p\lor\neg q$ |
| De Morgan | $\neg(p\lor q)\equiv\neg p\land\neg q$ |
| Absorption | $p\lor(p\land q)\equiv p$; $p\land(p\lor q)\equiv p$ |

### Quantifiers

- Universal: $\forall x\,P(x)$ — every element in the domain satisfies $P$.
- Existential: $\exists x\,P(x)$ — at least one element in the domain satisfies $P$.

Negation rules:

$$\neg(\forall x\,P(x))\equiv\exists x\,\neg P(x)$$
$$\neg(\exists x\,P(x))\equiv\forall x\,\neg P(x)$$

For nested quantifiers, reverse each quantifier and negate the predicate. Order matters: $\forall x\exists y\,R(x,y)$ is not generally equivalent to $\exists y\forall x\,R(x,y)$.

### Common rules of inference

| Rule | Form |
|---|---|
| Modus ponens | $p,\;p\to q\;\therefore q$ |
| Modus tollens | $\neg q,\;p\to q\;\therefore\neg p$ |
| Hypothetical syllogism | $p\to q,\;q\to r\;\therefore p\to r$ |
| Disjunctive syllogism | $p\lor q,\;\neg p\;\therefore q$ |
| Addition | $p\;\therefore p\lor q$ |
| Simplification | $p\land q\;\therefore p$ |
| Conjunction | $p,q\;\therefore p\land q$ |
| Resolution | $p\lor q,\;\neg p\lor r\;\therefore q\lor r$ |

Quantified inference:
- Universal instantiation: from $\forall xP(x)$ infer $P(c)$ for an arbitrary domain element $c$.
- Existential generalization: from $P(c)$ infer $\exists xP(x)$.
- Universal generalization requires that the element was arbitrary, not a specially chosen example.
- Existential instantiation introduces a fresh representative whose identity is not assumed to be special.

### Proof methods

- Direct proof: assume the hypothesis and derive the conclusion.
- Contrapositive: prove $\neg Q\to\neg P$ instead of $P\to Q$.
- Contradiction: assume the claim is false and derive an impossibility.
- Cases: prove the result separately for exhaustive cases.
- Counterexample: one valid counterexample disproves a universal claim.

### Induction

Ordinary induction:
1. Prove the base case $P(n_0)$.
2. Assume $P(k)$ for arbitrary $k\ge n_0$.
3. Use that assumption to prove $P(k+1)$.
4. Conclude $P(n)$ for all integers $n\ge n_0$.

Strong induction assumes $P(n_0),P(n_0+1),\ldots,P(k)$ when proving $P(k+1)$. Use enough base cases to cover the recurrence or construction.

## 3. Worked examples

### Example 1 — Truth-table classification

Classify $[(p\to q)\land p]\to q$.

| $p$ | $q$ | $p\to q$ | $(p\to q)\land p$ | Final implication |
|---|---|---|---|---|
| T | T | T | T | T |
| T | F | F | F | T |
| F | T | T | F | T |
| F | F | T | F | T |

Every final entry is T, so the expression is a **tautology**. It expresses modus ponens.

### Example 2 — Equivalence by laws

Show $\neg(p\to q)\equiv p\land\neg q$.

$$\neg(p\to q)\equiv\neg(\neg p\lor q)$$
$$\equiv\neg\neg p\land\neg q$$
$$\equiv p\land\neg q.$$

### Example 3 — Quantifier negation

Negate: “Every student has solved at least one tutorial problem.”

Let $S(x)$ mean “$x$ is a student”, and $T(x,y)$ mean “student $x$ solved problem $y$”. Over student and problem domains, the statement is:

$$\forall x\,[S(x)\to\exists y\,T(x,y)].$$

Its negation is:

$$\exists x\,[S(x)\land\forall y\,\neg T(x,y)].$$

In words: at least one student has solved no tutorial problem.

### Example 4 — Rules of inference

Premises: $p\to q$, $q\to r$, and $p$.

From the first two premises, hypothetical syllogism gives $p\to r$. With $p$, modus ponens gives $r$. The argument is valid.

### Example 5 — Direct proof

Prove that the sum of two even integers is even.

Let $a=2m$ and $b=2n$ for integers $m,n$. Then

$$a+b=2m+2n=2(m+n).$$

Since $m+n$ is an integer, $a+b$ is divisible by 2 and is even.

### Example 6 — Contrapositive proof

Prove: if $n^2$ is odd, then $n$ is odd.

Contrapositive: if $n$ is even, then $n^2$ is even. If $n=2k$, then $n^2=4k^2=2(2k^2)$, which is even. Therefore the original implication holds.

### Example 7 — Ordinary induction

Prove $1+2+\cdots+n=\frac{n(n+1)}2$ for $n\ge1$.

Base $n=1$: $1=1(2)/2$.

Assume $1+\cdots+k=\frac{k(k+1)}2$. Then

$$1+\cdots+k+(k+1)=\frac{k(k+1)}2+(k+1)$$
$$=\frac{(k+1)(k+2)}2.$$

This is the required formula for $k+1$, so the result follows by induction.

### Example 8 — Strong induction

Show every integer $n\ge12$ can be written as $4a+5b$ for non-negative integers $a,b$.

Base cases: $12=4\cdot3$, $13=4\cdot2+5$, $14=4+2\cdot5$, $15=3\cdot5$.

For $n\ge15$, assume the statement holds for all integers from 12 through $n$. Then $n+1-4=n-3\ge12$, so by the strong induction hypothesis $n-3=4a+5b$. Thus

$$n+1=4(a+1)+5b,$$

which has the required form. Hence the result holds for all $n\ge12$.

## 4. Original practice questions

### A. Foundations and truth tables — 2 marks each

1. Define a proposition. Give one true and one false example.
2. Explain why $x+3=8$ is an open sentence before a value of $x$ is assigned.
3. State the truth condition for implication.
4. Translate “The system is active only if the password is valid” using $A$ and $P$.
5. Distinguish a tautology, contradiction and contingency.
6. How many rows are required for a truth table with four variables?
7. State the difference between $P\equiv Q$ and $P\leftrightarrow Q$.
8. Define a predicate and a domain of discourse.

### B. Logical equivalences — 3–4 marks each

9. Verify $p\to q\equiv\neg p\lor q$ using a truth table.
10. Prove $\neg(p\land q)\equiv\neg p\lor\neg q$.
11. Simplify $p\lor(p\land q)$ and name the law.
12. Rewrite $\neg(p\to q)$ using AND and NOT only.
13. Write converse, inverse and contrapositive of “If an integer is divisible by 8, then it is even.”
14. Show $[(p\to q)\land p]\to q$ is a tautology.
15. Simplify $\neg(\neg p\land q)\lor q$ using laws.
16. Prove $p\leftrightarrow q\equiv(p\land q)\lor(\neg p\land\neg q)$.

### C. Predicates and quantifiers — 3–5 marks each

17. Express “Every real number has a square that is non-negative” using a quantifier.
18. Express “There exists an integer that is both even and prime.”
19. Negate $\forall x\in\mathbb R,\;x^2\ge0$.
20. Negate $\exists x\in\mathbb Z,\;x^2=4$.
21. Translate “Every student has read some book” using predicates $S(x)$ and $R(x,y)$.
22. Negate $\forall x\exists y\,P(x,y)$.
23. Explain the difference between $\forall x\exists y\,R(x,y)$ and $\exists y\forall x\,R(x,y)$, with a counterexample to equivalence.
24. Determine the truth value of $\forall x\in\mathbb Z,\;x^2\ge x$ and justify.

### D. Inference and proof methods — 4–6 marks each

25. Identify the inference rule: $p\to q$, $p$, therefore $q$.
26. From $p\to q$, $q\to r$ and $p$, derive $r$, naming each rule.
27. Test the validity of: $p\lor q$, $\neg p$, therefore $q$.
28. Give a counterexample showing that affirming the consequent is invalid.
29. Prove directly that the sum of two odd integers is even.
30. Prove by contrapositive: if $n^2$ is even, then $n$ is even.
31. Prove that there is no greatest integer using a direct argument.
32. Explain the structure of a proof by contradiction and illustrate it with a simple parity claim.

### E. Induction — 5–8 marks each

33. Prove $1+2+\cdots+n=\frac{n(n+1)}2$ for all $n\ge1$.
34. Prove $1+3+\cdots+(2n-1)=n^2$ for all $n\ge1$.
35. Prove $5^n-1$ is divisible by 4 for every integer $n\ge0$.
36. Prove $n^3-n$ is divisible by 3 for every positive integer $n$.
37. Prove $2^n\ge n+1$ for all integers $n\ge0$.
38. Prove by strong induction that every integer $n\ge12$ is expressible as $4a+5b$ for non-negative integers $a,b$.
39. A sequence satisfies $a_1=2$, $a_2=5$, and $a_{n+2}=3a_{n+1}-2a_n$. Explain how many base cases are needed and why.
40. A student proves $P(3)$ and proves $P(k)\to P(k+1)$ for all $k\ge3$. State the range established and identify the missing requirement if the claim begins at $n=1$.

## 5. Answer key and solution outlines

### A. Foundations

1. A declarative statement with exactly one truth value; e.g. “2 is even” (true), “9 is prime” (false).
2. Its truth depends on the value assigned to $x$; it is not yet a closed proposition.
3. False only when antecedent is true and consequent is false.
4. $A\to P$.
5. Tautology: always true; contradiction: always false; contingency: sometimes true and sometimes false.
6. $2^4=16$.
7. $P\equiv Q$ is a relation saying two expressions always match; $P\leftrightarrow Q$ is a proposition evaluated under an assignment.
8. Predicate: statement with variable(s) that becomes a proposition after values are assigned; domain: allowed values for variables.

### B. Equivalences

9. Rows TT, TF, FT, FF give identical final columns for $p\to q$ and $\neg p\lor q$: T,F,T,T.
10. De Morgan: $\neg(p\land q)\equiv\neg p\lor\neg q$.
11. Absorption: result $p$.
12. $p\land\neg q$.
13. Converse: if even, divisible by 8. Inverse: if not divisible by 8, not even. Contrapositive: if not even, not divisible by 8.
14. The final column is T for all four assignments; alternatively it is an instance of modus ponens expressed as a tautology.
15. $\neg(\neg p\land q)\lor q\equiv(p\lor\neg q)\lor q\equiv T$.
16. Expand biconditional as $(p\to q)\land(q\to p)$ and use implication equivalence and distributive/absorption laws, or compare truth tables.

### C. Quantifiers

17. $\forall x\in\mathbb R,\;x^2\ge0$.
18. $\exists x\in\mathbb Z\,[x\text{ is even}\land x\text{ is prime}]$; witness $x=2$.
19. $\exists x\in\mathbb R,\;x^2<0$.
20. $\forall x\in\mathbb Z,\;x^2\ne4$.
21. $\forall x\,[S(x)\to\exists y\,R(x,y)]$ (with $x$ over people and $y$ over books).
22. $\exists x\forall y\,\neg P(x,y)$.
23. First: each $x$ may have its own $y$. Second: one common $y$ must work for every $x$. Example over integers with $R(x,y)$ defined by $x=y$: $\forall x\exists y(x=y)$ is true, while $\exists y\forall x(x=y)$ is false.
24. True: $x^2-x=x(x-1)\ge0$ for every integer, since consecutive integers are either both nonnegative or both nonpositive.

### D. Inference and proof

25. Modus ponens.
26. Hypothetical syllogism gives $p\to r$; modus ponens with $p$ gives $r$.
27. Valid: disjunctive syllogism.
28. Let $p$ mean “it rains” and $q$ mean “the ground is wet”. $p\to q$ and $q$ do not guarantee $p$; the ground could be wet for another reason.
29. Let $a=2m+1$, $b=2n+1$. Then $a+b=2(m+n+1)$, even.
30. Contrapositive: if $n$ is odd, $n=2k+1$, so $n^2=4k(k+1)+1$ is odd. Thus the contrapositive holds.
31. For any integer $n$, $n+1$ is an integer and is greater than $n$; hence no integer can be greatest.
32. Assume the negation of the claim, derive a contradiction with an established fact; e.g. parity: if an integer is both even and odd, $n=2a=2b+1$, giving $2(a-b)=1$, impossible for an integer.

### E. Induction

33. Base $n=1$. Assume sum through $k$ is $k(k+1)/2$. Add $k+1$ to obtain $(k+1)(k+2)/2$.
34. Base $n=1$. Add next odd term $2k+1$: $k^2+2k+1=(k+1)^2$.
35. Base $n=0$: 0. If $5^k-1=4m$, then $5^{k+1}-1=5(5^k-1)+4=4(5m+1)$.
36. Base $n=1$: 0. Difference $(k+1)^3-(k+1)-(k^3-k)=3k(k+1)$, divisible by 3.
37. Base $n=0$: $1\ge1$. If $2^k\ge k+1$, then $2^{k+1}\ge2k+2\ge k+2$ for $k\ge0$.
38. Four bases 12,13,14,15. For $n\ge15$, assume all cases 12 through $n$. Since $n-3\ge12$, write $n-3=4a+5b$; then $n+1=4(a+1)+5b$.
39. Two base cases, because each new term depends on the previous two terms. Verify $a_1$ and $a_2$ before proving the step.
40. Establishes $P(n)$ for all $n\ge3$. To claim all $n\ge1$, also prove $P(1)$ and $P(2)$ (or adjust the induction start and step appropriately).

## 6. 50-mark mock examination

**Suggested time:** 90 minutes. Original mock; not a past paper.

### Section A — Answer all (5 × 2 = 10)

1. Define a proposition and give one example. (2)
2. When is $p\to q$ false? (2)
3. State one De Morgan law. (2)
4. Negate $\forall xP(x)$. (2)
5. State the two main steps of mathematical induction. (2)

### Section B — Answer any five (5 × 4 = 20)

6. Construct a truth table for $p\land\neg q$. (4)
7. Distinguish converse and contrapositive. (4)
8. Simplify $\neg(p\to q)$ and justify. (4)
9. Translate and negate “Every integer has a larger integer.” (4)
10. Explain modus ponens and modus tollens with symbolic forms. (4)
11. Explain direct proof and proof by contrapositive. (4)

### Section C — Answer any two (2 × 10 = 20)

12. Verify $[(p\to q)\land p]\to q$ by truth table and classify it. (10)
13. Prove that the sum of two odd integers is even, then prove that if $n^2$ is odd, $n$ is odd. (10)
14. Prove by induction that $1+3+\cdots+(2n-1)=n^2$. (10)
15. Use strong induction to prove every integer $n\ge12$ can be expressed as $4a+5b$ for non-negative integers $a,b$. (10)

### Mock answer outline

1. Declarative statement with definite truth value.
2. Only T→F.
3. Either $\neg(p\land q)\equiv\neg p\lor\neg q$ or $\neg(p\lor q)\equiv\neg p\land\neg q$.
4. $\exists x\neg P(x)$.
5. Base case and inductive step.
6. Rows TT, TF, FT, FF; outputs F,F,T,F.
7. Converse $q\to p$; contrapositive $\neg q\to\neg p$; original equivalent to contrapositive.
8. $\neg(p\to q)=\neg(\neg p\lor q)=p\land\neg q$.
9. $\forall x\in\mathbb Z\exists y\in\mathbb Z(y>x)$; negation $\exists x\in\mathbb Z\forall y\in\mathbb Z(y\le x)$.
10. Modus ponens: $p,p\to q\therefore q$; modus tollens: $\neg q,p\to q\therefore\neg p$.
11. Direct: assume hypothesis and derive conclusion. Contrapositive: prove $\neg Q\to\neg P$.
12. Final column all T, tautology.
13. Use $2m+1$ representation for odd sum; use contrapositive with even $n$.
14. Base 1; add $2k+1$ to $k^2$.
15. Bases 12–15; for $n+1$, represent $n-3$ by induction and add 4.

## 7. Common mistakes

- Treating a false declarative statement as “not a proposition”.
- Reading inclusive OR as exclusive OR.
- Reversing “if” and “only if”.
- Assuming an implication is false whenever its antecedent is false.
- Claiming equivalence after checking only selected truth-table rows.
- Negating a quantified statement without switching the quantifier.
- Interchanging quantifier order without justification.
- Using affirming the consequent or denying the antecedent as valid inference.
- Giving a proof example instead of a proof for an arbitrary element.
- Omitting base cases or assuming the induction hypothesis proves itself.
- Using too few base cases for a recurrence that depends on multiple previous terms.

## 8. Readiness tracker

- [ ] I can translate English statements and build truth tables.
- [ ] I can prove equivalences using laws and truth tables.
- [ ] I can negate nested quantifiers correctly.
- [ ] I can identify valid inference rules and detect fallacies.
- [ ] I can write direct, contrapositive and contradiction proofs.
- [ ] I can complete ordinary and strong induction proofs independently.
- [ ] I can complete the mock within the suggested time and justify each step.

**Source integrity:** The question bank is original practice aligned to Unit I lesson coverage. Use the original Tutorial 01, Assignment 1 and archived examination PDF in the subject folder for their exact instructor-provided questions; do not treat this bank as a transcription of those files.
