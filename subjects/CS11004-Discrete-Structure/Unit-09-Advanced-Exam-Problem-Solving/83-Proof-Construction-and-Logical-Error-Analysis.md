# Lesson 83 — Proof Construction and Logical Error Analysis

## 1. A proof must match the statement's logical form

Before writing, identify the statement type:

| Statement | What a proof must do |
|---|---|
| \(P\Rightarrow Q\) | Assume P and derive Q |
| \(P\iff Q\) | Prove both directions |
| \(\forall x\,P(x)\) | Prove for arbitrary x |
| \(\exists x\,P(x)\) | Give a valid witness |
| \(A=B\) | Prove both set inclusions |

A proof that establishes only one direction of an equivalence is incomplete.

## 2. Direct proof, contrapositive and contradiction

To prove \(P\Rightarrow Q\), you may:
- assume P and derive Q;
- prove \(\neg Q\Rightarrow\neg P\);
- assume P and \(\neg Q\), then derive a contradiction.

Choose the method that makes the algebra or definitions simplest.

**Example:** If \(a\) and b are odd integers, prove \(ab\) is odd.

Write \(a=2r+1\), \(b=2s+1\). Then:
\[
ab=4rs+2r+2s+1=2(2rs+r+s)+1.
\]
Therefore ab is odd.

## 3. Common invalid arguments

**Error A: Examples as proof.** Testing n=1,2,3 does not prove a statement for every positive integer.

**Error B: Converse confusion.** \(P\Rightarrow Q\) does not generally imply \(Q\Rightarrow P\).

**Error C: Circular reasoning.** Do not use the statement being proved as an unexplained step.

**Error D: Division by zero.** From \(xy=xz\), cancellation to y=z is valid only when x is nonzero.

**Error E: Hidden domain change.** A claim over positive integers need not hold over all integers or real numbers.

## 4. Induction with inequalities

Prove \(2^n\ge n+1\) for all integers \(n\ge0\).

Base n=0: \(1\ge1\).

Assume \(2^k\ge k+1\). Then:
\[
2^{k+1}=2\cdot2^k\ge2(k+1)\ge k+2
\]
because \(2k+2\ge k+2\) for k≥0. Thus the statement holds.

## 5. Prove both directions carefully

Claim: For an integer n, n is even iff \(n^2\) is even.

Forward: if n=2k, then \(n^2=4k^2\), even.

Reverse: prove contrapositive. If n is odd, n=2k+1, and:
\[
n^2=4k(k+1)+1,
\]
which is odd. Hence if \(n^2\) is even, n must be even.

## 6. Practice: identify and repair the gap

1. “The formula holds for n=1,2,3, so it holds for all n.” What is missing?
2. A proof of \(P\iff Q\) proves only \(P\Rightarrow Q\). What remains?
3. Is cancellation from \(5x=5y\) valid over integers?
4. Is cancellation from \(0x=0y\) enough to conclude x=y?
5. Prove that the sum of two even integers is even.

### Answers

1. A general argument, such as induction or an algebraic proof.
2. Prove \(Q\Rightarrow P\).
3. Yes, because 5 is nonzero.
4. No; both sides are zero for all x,y.
5. Write x=2a and y=2b. Then x+y=2(a+b).

## Exam checklist

- State the domain.
- Translate words into symbols.
- Use definitions explicitly.
- Keep both directions separate.
- Check every cancellation and division.
- End with the exact claim proved.
