# Lesson 05 — Introduction to Proofs and Proof Methods

> **Unit:** I — Logic  
> **Course:** CS11004 — Discrete Structure  
> **Level:** Beginner-friendly foundations → exam-ready proof writing

## 1. What is a mathematical proof?

A **mathematical proof** is a logically complete argument showing that a statement follows from accepted facts, definitions, axioms, or previously established results.

A proof is not merely a collection of examples. Examples can help us discover a pattern, but a proof must establish the claim for every case covered by the statement.

For example, checking that

\[
1+3=4,\quad 1+3+5=9,\quad 1+3+5+7=16
\]

suggests that the sum of the first \(n\) odd positive integers is \(n^2\). These checks alone do not prove the formula for every positive integer \(n\).

## 2. Anatomy of a proof

A well-written proof usually has:

1. **Given information:** The assumptions or hypotheses.
2. **Goal:** The exact statement to establish.
3. **Definitions:** Translate words such as even, odd, prime, divides, or subset into mathematical form.
4. **Reasoning:** Use algebra, known results, or valid logical steps.
5. **Conclusion:** State clearly that the required result has been proved.

### Example: Prove that the sum of two even integers is even

**Definition:** An integer \(a\) is even if there exists an integer \(k\) such that \(a=2k\).

**Proof:**

Let \(a\) and \(b\) be any two even integers.

Then, by the definition of even integers, there exist integers \(m,n\) such that

\[
a=2m,\qquad b=2n.
\]

Therefore,

\[
a+b=2m+2n=2(m+n).
\]

Since integers are closed under addition, \(m+n\) is an integer. Hence \(a+b\) is twice an integer, so it is even.

Thus the sum of two even integers is even. \(\square\)

**Notice:** We did not choose specific even numbers. We used arbitrary even integers.

## 3. Definitions you should know before proving

| Term | Mathematical meaning |
|---|---|
| Even integer | \(n=2k\) for some \(k\in\mathbb Z\) |
| Odd integer | \(n=2k+1\) for some \(k\in\mathbb Z\) |
| \(a\) divides \(b\) | \(b=ak\) for some \(k\in\mathbb Z\), written \(a\mid b\) |
| Prime integer | A positive integer greater than 1 with exactly two positive divisors |
| Composite integer | A positive integer greater than 1 that is not prime |
| Subset | \(A\subseteq B\) means every element of \(A\) is also in \(B\) |
| Equality of sets | \(A=B\) iff \(A\subseteq B\) and \(B\subseteq A\) |

Definitions are often the starting point of a proof. Expand them before trying complicated techniques.

## 4. Direct proof

A **direct proof** starts from the hypothesis and uses definitions and valid deductions to reach the conclusion.

General structure for an implication:

\[
P\rightarrow Q
\]

Assume \(P\) is true, then derive \(Q\).

### Example 1: The sum of two odd integers is even

Let \(a,b\) be odd integers.

By definition, there exist integers \(m,n\) such that

\[
a=2m+1,\qquad b=2n+1.
\]

Then

\[
a+b=2m+1+2n+1
=2(m+n+1).
\]

Since \(m+n+1\) is an integer, \(a+b\) is even.

### Example 2: If \(a\mid b\) and \(a\mid c\), then \(a\mid (b+c)\)

Since \(a\mid b\), there exists an integer \(m\) such that \(b=am\).

Since \(a\mid c\), there exists an integer \(n\) such that \(c=an\).

Adding,

\[
b+c=am+an=a(m+n).
\]

As \(m+n\in\mathbb Z\), we have \(a\mid(b+c)\).

### When is direct proof useful?

Use it when the hypothesis naturally gives an expression that can be transformed into the required conclusion.

## 5. Proof by contrapositive

An implication and its contrapositive are logically equivalent:

\[
P\rightarrow Q
\equiv
\neg Q\rightarrow\neg P.
\]

So instead of proving \(P\rightarrow Q\), we can prove \(\neg Q\rightarrow\neg P\).

### Example: If \(n^2\) is even, then \(n\) is even

We want to prove:

\[
n^2\text{ even}\rightarrow n\text{ even}.
\]

The contrapositive is:

\[
n\text{ odd}\rightarrow n^2\text{ odd}.
\]

Assume \(n\) is odd. Then \(n=2k+1\) for some integer \(k\).

\[
n^2=(2k+1)^2
=4k^2+4k+1
=2(2k^2+2k)+1.
\]

This is odd. Hence the contrapositive is true, so the original implication is true.

### When is contrapositive useful?

It is often useful when the conclusion is difficult to derive directly, but assuming its negation gives a convenient form.

**Important:** The contrapositive is not the converse. The converse of \(P\rightarrow Q\) is \(Q\rightarrow P\), which is not generally equivalent to the original statement.

## 6. Proof by contradiction

To prove a statement \(P\) by contradiction:

1. Assume \(P\) is false, i.e. assume \(\neg P\).
2. Use this assumption with known facts.
3. Derive a logical impossibility or contradiction.
4. Conclude that the assumption \(\neg P\) must be false, so \(P\) is true.

Symbolically, if \(\neg P\) leads to a contradiction, then \(P\) holds.

### Example: There is no greatest integer

Suppose, for contradiction, that a greatest integer \(N\) exists.

But \(N+1\) is also an integer, and

\[
N+1>N.
\]

This contradicts the assumption that \(N\) is the greatest integer.

Therefore, no greatest integer exists.

### Example: \(\sqrt{2}\) is irrational

Assume for contradiction that \(\sqrt 2\) is rational.

Then it can be written in lowest terms as

\[
\sqrt2=\frac ab
\]

where \(a,b\) are integers, \(b\neq0\), and \(a,b\) have no common factor greater than 1.

Squaring,

\[
2=\frac{a^2}{b^2}
\quad\Rightarrow\quad
a^2=2b^2.
\]

Thus \(a^2\) is even, which implies \(a\) is even. Write \(a=2k\).

Substitute:

\[
4k^2=2b^2
\quad\Rightarrow\quad
b^2=2k^2.
\]

Therefore \(b\) is also even.

So both \(a\) and \(b\) are divisible by 2, contradicting that the fraction was in lowest terms.

Hence \(\sqrt2\) is irrational.

### When is contradiction useful?

Use it when assuming the opposite of the desired result creates a clear conflict with a definition, known theorem, or established fact.

## 7. Proof by cases

Sometimes a domain can be divided into cases that cover every possibility.

To prove \(P(x)\), prove it separately in each exhaustive case.

### Example: For every integer \(n\), \(n(n+1)\) is even

Every integer is either even or odd.

**Case 1: \(n\) is even.**

Then \(n=2k\), so

\[
n(n+1)=2k(n+1),
\]

which is even.

**Case 2: \(n\) is odd.**

Then \(n+1\) is even. Hence the product \(n(n+1)\) is even.

Both cases are covered. Therefore \(n(n+1)\) is even for every integer \(n\).

**Key condition:** The cases must cover the entire domain. If even one possibility is omitted, the proof is incomplete.

## 8. Proof by counterexample

A universal statement claims that a property holds for every element.

To disprove it, one counterexample is sufficient.

### Example

Claim: Every prime number is odd.

Counterexample: 2 is prime and is even.

Therefore, the claim is false.

### How to use a counterexample

For a claim of the form

\[
\forall x\in D,\;P(x),
\]

find one \(c\in D\) such that \(P(c)\) is false.

Then the original statement is disproved.

**Do not confuse:** A few examples supporting a universal statement do not prove it. But one valid counterexample disproves it.

## 9. Proving a biconditional ("if and only if")

A statement

\[
P\leftrightarrow Q
\]

means both directions are true:

\[
(P\rightarrow Q)\land(Q\rightarrow P).
\]

Therefore, to prove “\(P\) if and only if \(Q\)”:

1. Prove \(P\rightarrow Q\).
2. Prove \(Q\rightarrow P\).

### Example: An integer \(n\) is even if and only if \(n^2\) is even

**Forward direction:** If \(n\) is even, write \(n=2k\). Then

\[
n^2=4k^2=2(2k^2),
\]

so \(n^2\) is even.

**Reverse direction:** If \(n^2\) is even, the contrapositive argument from Section 5 shows that \(n\) is even.

Both directions hold. Therefore \(n\) is even if and only if \(n^2\) is even.

## 10. Existence and uniqueness proofs

### 10.1 Proving existence

To prove that an object with a property exists, provide a valid example or construct one.

Example: There exists an integer whose square is 49.

Choose \(x=7\). Then \(x^2=49\). Thus such an integer exists.

### 10.2 Proving uniqueness

To prove exactly one object satisfies a property, establish both:

1. **Existence:** At least one such object exists.
2. **Uniqueness:** Any two objects satisfying the property must be equal.

Example: There is exactly one integer \(x\) satisfying \(x+3=0\).

- Existence: \(x=-3\) satisfies the equation.
- Uniqueness: If \(x+3=0\) and \(y+3=0\), then \(x=-3=y\).

Hence the solution is unique.

## 11. Choosing a proof method

| Situation | A useful method |
|---|---|
| Definitions lead naturally to the goal | Direct proof |
| Negating the conclusion gives a useful assumption | Contrapositive |
| The opposite assumption creates an impossibility | Contradiction |
| The domain splits into natural exhaustive groups | Proof by cases |
| You need to disprove a universal claim | Counterexample |
| The claim says “if and only if” | Prove both directions |
| The claim says “exactly one” | Prove existence and uniqueness |

There is no rule that every theorem must use the same method. Choose the method that makes the reasoning clear and complete.

## 12. Common proof-writing mistakes

1. **Using examples as proof:** A finite number of examples cannot establish a general statement.
2. **Assuming the conclusion:** Do not use the statement you are trying to prove as an intermediate fact.
3. **Confusing converse and contrapositive:** Only the contrapositive is always equivalent to the original implication.
4. **Skipping definitions:** State why an integer is even, odd, divisible, or prime.
5. **Incomplete cases:** Ensure all possible cases are included.
6. **Unjustified algebra:** Explain why quantities remain integers or why division is valid.
7. **Contradiction without a conflict:** Clearly identify the two incompatible facts.
8. **Forgetting the conclusion:** End by explicitly stating what has been proved.

## 13. Exam-style worked questions

### Question 1 — Direct proof

Prove that the product of two even integers is even.

Let \(a=2m\) and \(b=2n\), where \(m,n\in\mathbb Z\).

\[
ab=(2m)(2n)=2(2mn).
\]

Since \(2mn\) is an integer, \(ab\) is even.

### Question 2 — Contrapositive

Prove that if \(n^2\) is odd, then \(n\) is odd.

Contrapositive: If \(n\) is even, then \(n^2\) is even.

Let \(n=2k\). Then \(n^2=4k^2=2(2k^2)\), which is even. Thus the contrapositive, and hence the original statement, is true.

### Question 3 — Counterexample

Disprove: For all integers \(n\), \(n^2+n+41\) is prime.

Take \(n=41\):

\[
41^2+41+41=41(41+1+1)=41\cdot43.
\]

This is composite, so the universal claim is false.

### Question 4 — Proof by cases

Prove that \(|x|\geq0\) for every real number \(x\).

- If \(x\geq0\), then \(|x|=x\geq0\).
- If \(x<0\), then \(|x|=-x>0\).

These cases cover all real numbers. Hence \(|x|\geq0\).

## 14. Practice set

Attempt these independently.

### A. Identify the method

1. Assume the opposite of the claim and derive a contradiction.
2. Prove the contrapositive of an implication.
3. Divide all integers into even and odd cases.
4. Find one value that makes a universal claim false.
5. Prove both directions of an “if and only if” statement.

### B. Write short proofs

6. Prove that the sum of an even integer and an odd integer is odd.
7. Prove that if \(a\mid b\) and \(a\mid c\), then \(a\mid(b-c)\).
8. Prove that the square of an odd integer is odd.
9. Prove that if \(n\) is odd, then \(n+1\) is even.
10. Prove that the product of three consecutive integers is even.

### C. Reason carefully

11. Disprove the claim: Every positive integer is the sum of two prime numbers.
12. Prove that if \(n^2\) is divisible by 3, then \(n\) is divisible by 3. (Hint: use cases based on the remainder when dividing \(n\) by 3.)
13. Prove that an integer is odd if and only if its square is odd.
14. Prove that the equation \(2x+5=13\) has exactly one integer solution.

## 15. Answer check

<details>
<summary>Click to reveal hints and solutions</summary>

**A. Identify the method**

1. Contradiction.
2. Contrapositive.
3. Proof by cases.
4. Counterexample.
5. Biconditional proof (both directions).

**B. Short proofs**

6. Let \(a=2m\) and \(b=2n+1\). Then \(a+b=2(m+n)+1\), which is odd.

7. Let \(b=am\) and \(c=an\). Then \(b-c=a(m-n)\), and \(m-n\) is an integer. Hence \(a\mid(b-c)\).

8. Let \(n=2k+1\). Then \(n^2=4k^2+4k+1=2(2k^2+2k)+1\), which is odd.

9. If \(n=2k+1\), then \(n+1=2(k+1)\), which is even.

10. Among any three consecutive integers, at least one is even. Their product therefore has an even factor and is even.

**C. Reason carefully**

11. Take 1. It is positive but cannot be expressed as a sum of two primes if the usual definition of prime (integer greater than 1) is used. So 1 is a counterexample.

12. If \(n\) leaves remainder 0, 1, or 2 on division by 3, then \(n^2\) leaves remainder 0, 1, or 1 respectively. If \(3\mid n^2\), only remainder 0 is possible, so \(3\mid n\).

13. Forward: if \(n=2k+1\), then \(n^2=2(2k^2+2k)+1\), odd. Reverse: if \(n^2\) is odd, \(n\) cannot be even, because the square of an even integer is even. Thus \(n\) is odd.

14. Solve \(2x+5=13\), giving \(x=4\), so a solution exists. If both \(x\) and \(y\) solve it, then \(2x+5=2y+5\), so \(2x=2y\) and \(x=y\). Thus the solution is unique.

</details>

## 16. Quick revision sheet

- **Direct:** Assume the hypothesis and derive the conclusion.
- **Contrapositive:** Prove \(\neg Q\rightarrow\neg P\) instead of \(P\rightarrow Q\).
- **Contradiction:** Assume the claim is false and derive an impossibility.
- **Cases:** Prove the result in every case covering the domain.
- **Counterexample:** One failure disproves a universal claim.
- **Biconditional:** Prove both directions.
- **Existence:** Construct or identify one valid object.
- **Uniqueness:** Show any two solutions must be equal.

**Proof-writing habit:** Start from definitions, justify every important step, and finish with the exact conclusion.

## 17. What comes next?

**Lesson 06 — Mathematical Induction**

We will study the principle of induction, base cases, induction hypotheses, induction steps, strong induction, and applications to sums, divisibility, inequalities, and recursively defined sequences.

---

*Learning checkpoint: You should be able to choose an appropriate proof method and write a complete proof without relying on numerical examples alone.*
