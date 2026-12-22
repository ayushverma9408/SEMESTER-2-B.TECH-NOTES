# Lesson 06 — Mathematical Induction

> **Unit:** I — Logic  
> **Course:** CS11004 — Discrete Structure  
> **Level:** Beginner-friendly foundations → exam-ready proof techniques

## 1. What is mathematical induction?

Mathematical induction is a proof technique used to establish that a statement is true for every integer from a starting value onward.

Think of a row of dominoes:

- The first domino falls.
- Each domino, when it falls, makes the next domino fall.
- Therefore, every domino in the row falls.

The mathematical version has two essential parts:

1. **Base case:** Prove the statement for the starting value.
2. **Inductive step:** Prove that if it holds for an arbitrary value \(k\), then it also holds for \(k+1\).

Together, these establish the result for all integers from the starting value onward.

## 2. The principle of mathematical induction

Let \(P(n)\) be a statement about integers \(n\geq n_0\).

If:

**Base case:**

\[
P(n_0)\text{ is true}
\]

and

**Inductive step:**

\[
P(k)\rightarrow P(k+1)
\]

for an arbitrary integer \(k\geq n_0\), then

\[
P(n)\text{ is true for every integer }n\geq n_0.
\]

The statement \(P(k)\) assumed in the inductive step is called the **induction hypothesis**.

### The standard proof template

1. Define the statement \(P(n)\).
2. Verify the base case \(P(n_0)\).
3. Assume \(P(k)\) is true for an arbitrary \(k\geq n_0\).
4. Using this assumption, prove \(P(k+1)\).
5. State the conclusion by mathematical induction.

**Important:** The induction hypothesis is an assumption made temporarily for the purpose of proving the next case. Do not assume \(P(k+1)\).

## 3. Worked example 1 — Sum of first \(n\) natural numbers

Prove that

\[
1+2+\cdots+n=\frac{n(n+1)}2
\]

for every positive integer \(n\).

### Step 1: Define the statement

\[
P(n):\quad 1+2+\cdots+n=\frac{n(n+1)}2.
\]

### Step 2: Base case

For \(n=1\):

\[
LHS=1,\qquad RHS=\frac{1(1+1)}2=1.
\]

Both sides are equal. So \(P(1)\) is true.

### Step 3: Induction hypothesis

Assume \(P(k)\) is true for some arbitrary positive integer \(k\):

\[
1+2+\cdots+k=\frac{k(k+1)}2.
\]

### Step 4: Prove \(P(k+1)\)

We need to show:

\[
1+2+\cdots+k+(k+1)
=\frac{(k+1)(k+2)}2.
\]

Using the induction hypothesis:

\[
\begin{aligned}
LHS
&=\frac{k(k+1)}2+(k+1)\\
&=\frac{k(k+1)+2(k+1)}2\\
&=\frac{(k+1)(k+2)}2\\
&=RHS.
\end{aligned}
\]

Thus \(P(k+1)\) is true.

### Step 5: Conclusion

The base case and inductive step are established. Therefore,

\[
\boxed{1+2+\cdots+n=\frac{n(n+1)}2}
\]

for all positive integers \(n\).

## 4. Worked example 2 — Sum of first \(n\) odd numbers

Prove that

\[
1+3+5+\cdots+(2n-1)=n^2
\]

for every positive integer \(n\).

**Base case:** For \(n=1\), \(1=1^2\). True.

**Induction hypothesis:** Assume

\[
1+3+\cdots+(2k-1)=k^2.
\]

**Inductive step:** The next odd number is \(2(k+1)-1=2k+1\).

\[
\begin{aligned}
1+3+\cdots+(2k-1)+(2k+1)
&=k^2+2k+1\\
&=(k+1)^2.
\end{aligned}
\]

This is the required formula for \(k+1\).

Hence the identity holds for every positive integer \(n\).

## 5. Worked example 3 — Divisibility

Prove that

\[
7^n-1
\]

is divisible by 6 for every positive integer \(n\).

**Base case:** For \(n=1\),

\[
7^1-1=6,
\]

which is divisible by 6.

**Induction hypothesis:** Assume that for some \(k\geq1\),

\[
7^k-1=6m
\]

for an integer \(m\).

**Inductive step:**

\[
\begin{aligned}
7^{k+1}-1
&=7\cdot7^k-1\\
&=7(7^k-1)+6\\
&=7(6m)+6\\
&=6(7m+1).
\end{aligned}
\]

Since \(7m+1\) is an integer, \(7^{k+1}-1\) is divisible by 6.

Therefore, the result holds for every positive integer \(n\).

## 6. Worked example 4 — An inequality

Prove that

\[
2^n\geq n+1
\]

for every non-negative integer \(n\).

**Base case:** For \(n=0\),

\[
2^0=1\geq1=0+1.
\]

**Induction hypothesis:** Assume \(2^k\geq k+1\).

**Inductive step:**

\[
2^{k+1}=2\cdot2^k
\geq2(k+1)
=2k+2.
\]

Since \(2k+2\geq k+2\) for \(k\geq0\),

\[
2^{k+1}\geq k+2.
\]

This is the desired statement for \(k+1\).

Hence the inequality holds for every non-negative integer \(n\).

## 7. Induction with a different starting value

Not every induction proof begins at \(n=1\).

Suppose a statement is to be proved for all integers \(n\geq 4\). Then:

- Base case: Prove \(P(4)\).
- Inductive step: Assume \(P(k)\) for an arbitrary \(k\geq4\), and prove \(P(k+1)\).

Do not prove only \(P(1)\) if the required range begins at 4.

## 8. Strong mathematical induction

In **strong induction**, to prove \(P(k+1)\), we may assume that all earlier cases from the starting point through \(k\) are true.

Ordinary induction assumes only \(P(k)\).

### Principle of strong induction

To prove \(P(n)\) for all \(n\geq n_0\):

1. Prove the required initial case or initial cases.
2. Assume \(P(n_0),P(n_0+1),\ldots,P(k)\) are all true.
3. Use these assumptions to prove \(P(k+1)\).

Then \(P(n)\) is true for every \(n\geq n_0\).

Strong induction is logically equivalent in strength to ordinary induction, but it can be more convenient when the next case depends on several earlier cases.

## 9. Worked example 5 — Every integer greater than 1 is a product of primes

Prove that every integer \(n>1\) is either prime or can be expressed as a product of primes.

We use strong induction.

**Base case:** \(n=2\). Since 2 is prime, the statement is true.

**Strong induction hypothesis:** Assume every integer \(m\) satisfying \(2\leq m\leq k\) is prime or a product of primes.

**Inductive step:** Consider \(k+1\).

- If \(k+1\) is prime, the result is already true.
- If \(k+1\) is composite, then by the definition of composite numbers,

\[
k+1=ab
\]

where \(1<a<k+1\) and \(1<b<k+1\).

Thus \(2\leq a,b\leq k\). By the strong induction hypothesis, both \(a\) and \(b\) are primes or products of primes.

Therefore, \(k+1=ab\) is also a product of primes.

Hence every integer greater than 1 is prime or a product of primes.

## 10. Ordinary induction vs strong induction

| Ordinary induction | Strong induction |
|---|---|
| Assume \(P(k)\). | Assume \(P(n_0),\ldots,P(k)\). |
| Prove \(P(k+1)\). | Prove \(P(k+1)\). |
| Useful when the next case depends on the immediately previous case. | Useful when the next case may depend on several earlier cases. |
| One base case often suffices. | One or more initial cases may be needed. |

Both methods prove statements over an integer sequence. The choice depends on how the statement is naturally established.

## 11. Structural intuition: why induction works

The induction principle is connected to the **well-ordering principle**:

Every non-empty set of non-negative integers has a least element.

Suppose a statement fails for at least one non-negative integer. Then the set of counterexamples has a least element \(m\).

If the base case is true, \(m\) cannot be the starting value. Therefore \(m-1\) is in the range and, by minimality of \(m\), the statement is true at \(m-1\).

The inductive step then forces the statement to be true at \(m\), contradicting the fact that \(m\) was a counterexample.

This explains why induction and the well-ordering principle are closely related.

## 12. Induction and recursively defined sequences

Induction is particularly useful for proving properties of sequences defined recursively.

Example: Let

\[
a_1=1,\qquad a_{n+1}=a_n+2.
\]

Claim:

\[
a_n=2n-1.
\]

**Base case:** \(a_1=1=2(1)-1\).

**Induction hypothesis:** Assume \(a_k=2k-1\).

**Inductive step:**

\[
\begin{aligned}
a_{k+1}
&=a_k+2\\
&=(2k-1)+2\\
&=2k+1\\
&=2(k+1)-1.
\end{aligned}
\]

Thus the formula holds for all positive integers \(n\).

## 13. Common mistakes in induction

1. **Skipping the base case:** The chain has no starting point.
2. **Assuming what must be proved:** Assume \(P(k)\), not \(P(k+1)\).
3. **Not using the induction hypothesis:** The inductive step must connect the known case to the next one.
4. **Incorrect next term:** For a sum ending at \(2k-1\), the next odd term is \(2k+1\).
5. **Wrong starting value:** Match the base case to the statement's actual domain.
6. **Insufficient base cases:** Some recurrences depend on two or more previous terms and need multiple starting cases.
7. **Algebra errors:** Carefully factor expressions and verify the final form matches \(P(k+1)\).
8. **Confusing strong and ordinary induction:** State exactly which cases are assumed.

## 14. Exam-ready proof template

Use this structure in written examinations.

**Claim:** State \(P(n)\) and its range.

**Base case:** Substitute the smallest required value and verify the statement.

**Induction hypothesis:** Assume \(P(k)\) is true for an arbitrary integer \(k\) in the required range.

**Inductive step:** Start with the expression for \(P(k+1)\), use the induction hypothesis, and derive the required result.

**Conclusion:** State that the base case and inductive step establish the result for all required integers by mathematical induction.

For strong induction, explicitly state that all cases from the starting value through \(k\) are assumed.

## 15. Practice set

Attempt these before checking the solutions.

### A. Concepts

1. What are the two main steps of ordinary induction?
2. What is the induction hypothesis?
3. What is the difference between ordinary and strong induction?
4. If a statement is required for all \(n\geq5\), what is the first base case?
5. Why may a recurrence require more than one base case?

### B. Prove using ordinary induction

6. Prove that \(1+2+\cdots+n=\frac{n(n+1)}2\).
7. Prove that \(1+3+\cdots+(2n-1)=n^2\).
8. Prove that \(3^n\geq 2n+1\) for all non-negative integers \(n\).
9. Prove that \(5^n-1\) is divisible by 4 for all non-negative integers \(n\).
10. Prove that \(n^3-n\) is divisible by 3 for every positive integer \(n\).

### C. Strong induction and reasoning

11. Prove that every integer \(n\geq12\) can be written as \(4a+5b\), where \(a,b\) are non-negative integers.
12. Explain why proving \(P(1)\) and \(P(k)\rightarrow P(k+1)\) is enough to establish all positive integer cases.
13. A student proves \(P(2)\) and \(P(k)\rightarrow P(k+1)\) for \(k\geq2\). What range has been established?
14. For a sequence defined by \(a_1=1,\;a_2=1,\;a_{n+2}=a_{n+1}+a_n\), how many initial cases are needed before applying induction to a formula for \(a_n\)?

## 16. Answer check

<details>
<summary>Click to reveal hints and solutions</summary>

**A. Concepts**

1. Base case and inductive step.
2. The temporary assumption that \(P(k)\) is true for an arbitrary eligible \(k\).
3. Ordinary induction assumes only \(P(k)\); strong induction assumes all cases from the start through \(k\).
4. \(P(5)\).
5. The next term may depend on several earlier terms.

**B. Proof hints**

6. Use the formula for \(k\), then add \(k+1\):
\[
\frac{k(k+1)}2+(k+1)=\frac{(k+1)(k+2)}2.
\]

7. Add the next odd number \(2k+1\):
\[
k^2+(2k+1)=(k+1)^2.
\]

8. Base case \(n=0\): \(1\geq1\). If \(3^k\geq2k+1\), then
\[
3^{k+1}\geq3(2k+1)=6k+3\geq2k+3=2(k+1)+1.
\]

9. Base case \(n=0\): \(5^0-1=0\). If \(5^k-1=4m\), then
\[
5^{k+1}-1=5(5^k-1)+4=4(5m+1).
\]

10. Base case \(n=1\): \(1^3-1=0\). If \(k^3-k\) is divisible by 3, then
\[
(k+1)^3-(k+1)
=(k^3-k)+3k(k+1),
\]
which is divisible by 3.

**C. Strong induction and reasoning**

11. Base cases: \(12=4\cdot3\), \(13=4\cdot2+5\), \(14=4+2\cdot5\), and \(15=3\cdot5\). For \(n\geq16\), assume the claim for all integers from 12 through \(k\). Then \(k-3\geq12\), so by the hypothesis \(k-3=4a+5b\). Thus
\[
k+1=(k-3)+4=4(a+1)+5b.
\]
The result follows by strong induction.

12. The base case establishes the first value. The inductive step carries truth from each value to its successor, so the result propagates to every later positive integer.

13. All integers \(n\geq2\).

14. Two initial cases, \(a_1\) and \(a_2\), because each new term depends on the previous two terms.

</details>

## 17. Quick revision sheet

| Item | What to write |
|---|---|
| Base case | Verify the first required value |
| Induction hypothesis | Assume \(P(k)\) |
| Inductive step | Derive \(P(k+1)\) |
| Conclusion | State the result for all required integers |
| Strong induction | Assume all earlier cases through \(k\) |
| Well-ordering | Every non-empty set of non-negative integers has a least element |

**Remember:** Induction is not just checking a pattern. It is a proof that the pattern continues for every integer in the stated range.

---

# Unit I Complete — Logic

You have now covered all six syllabus topics in Unit I:

1. Propositions and Logical Connectives
2. Logical Equivalences and Laws of Logic
3. Predicates and Quantifiers
4. Rules of Inference
5. Introduction to Proofs and Proof Methods
6. Mathematical Induction

**Next unit:** Unit II — Set Theory, Functions and Algebraic Structures. We will begin with sets, set notation, subsets, set operations, and laws of set algebra.

*Learning checkpoint: Before starting Unit II, make sure you can write an induction proof independently, including the base case, hypothesis, and inductive step.*
