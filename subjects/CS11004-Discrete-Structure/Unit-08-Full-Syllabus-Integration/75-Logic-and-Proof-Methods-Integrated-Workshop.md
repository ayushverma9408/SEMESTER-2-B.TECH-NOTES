# Lesson 75 — Logic and Proof Methods: Integrated Workshop

## 1. The central idea

A discrete-mathematics proof is a chain of justified statements. The most common exam errors are:
- proving the converse instead of the implication;
- checking examples instead of proving a universal statement;
- using induction without stating the induction hypothesis;
- dividing by an expression that may be zero.

This workshop connects propositional logic, quantifiers, inference, contradiction, contrapositive and induction.

## 2. Translate statements before proving them

Let the domain be the integers.

- “Every even integer has an even square”:
  \[
  \forall n\in\mathbb Z,\quad 2\mid n\Rightarrow 2\mid n^2.
  \]
- “Some integer has square 9”:
  \[
  \exists n\in\mathbb Z,\quad n^2=9.
  \]
- Negation of “every integer has property P”:
  \[
  \neg(\forall n\,P(n))\equiv \exists n\,\neg P(n).
  \]

**Exam warning:** The negation of “for every” is “there exists a counterexample”, not “for every, not”.

## 3. Contrapositive versus converse

To prove \(P\Rightarrow Q\), it is valid to prove \(\neg Q\Rightarrow\neg P\).

Example: If \(n^2\) is odd, then \(n\) is odd.

Contrapositive: If \(n\) is even, then \(n^2\) is even. Write \(n=2k\). Then \(n^2=4k^2=2(2k^2)\), which is even.

Do not replace the original statement with its converse. “If n is odd, then n² is odd” is a different implication.

## 4. Proof by contradiction

To prove that \(\sqrt 2\) is irrational, assume the opposite:
\[
\sqrt2=\frac ab
\]
where \(a,b\) are coprime integers and \(b\ne0\). Squaring gives \(a^2=2b^2\), so \(a\) is even. Put \(a=2k\). Then \(4k^2=2b^2\), hence \(b^2=2k^2\), so \(b\) is even too. This contradicts that \(a,b\) are coprime.

The contradiction is the final logical step; merely reaching an unusual equation is not enough.

## 5. Induction: exact structure

To prove \(P(n)\) for every integer \(n\ge n_0\):

1. **Base case:** Verify \(P(n_0)\).
2. **Hypothesis:** Assume \(P(k)\) for an arbitrary \(k\ge n_0\).
3. **Inductive step:** Use that assumption to prove \(P(k+1)\).
4. **Conclusion:** State that the result holds for all \(n\ge n_0\).

Example:
\[
1+3+5+\cdots +(2n-1)=n^2.
\]
Base \(n=1\): \(1=1^2\). Assume the sum through \(2k-1\) is \(k^2\). Add the next odd number:
\[
k^2+(2(k+1)-1)=k^2+2k+1=(k+1)^2.
\]

## 6. Strong induction

Strong induction assumes \(P(1),P(2),\ldots,P(k)\) when proving \(P(k+1)\). It is useful when the next case depends on more than the immediately preceding case.

Example: Every integer \(n\ge2\) is a product of primes. If n is prime, done. Otherwise \(n=ab\), where \(2\le a,b<n\). By the strong induction hypothesis, both a and b are products of primes; therefore n is too.

## 7. Worked exam problems

**Problem A.** Prove that the sum of the first n positive integers is \(n(n+1)/2\).

Base n=1: \(1=1(2)/2\). Assume the formula for k. Then
\[
\frac{k(k+1)}2+(k+1)=\frac{(k+1)(k+2)}2.
\]
Hence the formula holds.

**Problem B.** Negate: “For every real x, there exists a real y such that \(y>x\).”

Negation:
\[
\exists x\in\mathbb R\;\forall y\in\mathbb R,\quad y\le x.
\]
This negation is false because for any real x, \(x+1>x\).

**Problem C.** Is \(P\Rightarrow Q\) equivalent to \(Q\Rightarrow P\)?

No. Take \(P=\text{false}\), \(Q=\text{true}\). Then \(P\Rightarrow Q\) is true, while \(Q\Rightarrow P\) is false.

## 8. Practice set

1. Prove by contrapositive: if \(n^2\) is even, then n is even.
2. Prove by induction: \(2+4+\cdots+2n=n(n+1)\).
3. Negate: \(\forall x\in A\,\exists y\in B\,R(x,y)\).
4. Explain why one counterexample disproves a universal claim.
5. Use strong induction to prove every integer \(n\ge 2\) can be written as a product of primes.

### Answers / checkpoints

1. If n is odd, \(n=2k+1\), and \(n^2=4k(k+1)+1\) is odd.
2. Base n=1. If the sum through k is \(k(k+1)\), add \(2(k+1)\) to obtain \((k+1)(k+2)\).
3. \(\exists x\in A\,\forall y\in B\,\neg R(x,y)\).
4. A universal statement claims every member satisfies the property; one failing member is sufficient to refute it.
5. Use the factorisation argument in Section 6.

## Quick revision

- Implication: prove directly or prove its contrapositive.
- Contradiction: assume the negation and derive an impossibility.
- Universal claim: one counterexample disproves it.
- Induction: base + hypothesis + next case.
- Strong induction: assume all earlier cases.

