# Lesson 81 — Cross-Unit Challenge Set with Worked Checkpoints

This lesson deliberately mixes topics. In an examination, the chapter is not always announced; first identify the mathematical structure, then choose the method.

## Challenge 1 — Quantifier negation

Negate: \(\forall n\in\mathbb Z\,\exists m\in\mathbb Z: m>n\).

**Answer:** \(\exists n\in\mathbb Z\,\forall m\in\mathbb Z: m\le n\). The original is true; its negation is false.

## Challenge 2 — Set identity

Prove \(A\cap(B\setminus C)=(A\cap B)\setminus C\).

**Answer:** Both sides contain exactly those x for which \(x\in A\), \(x\in B\), and \(x\notin C\).

## Challenge 3 — Relation

On integers, define \(aRb\) iff a and b have the same parity. Is R an equivalence relation?

**Answer:** Yes. Every integer has the same parity as itself; parity agreement is symmetric; if a and b agree and b and c agree, a and c agree. There are two classes: even and odd integers.

## Challenge 4 — Function count

How many surjections are there from a 3-element set to a 2-element set?

**Answer:** Total functions \(2^3=8\). Exclude the two constant functions. Answer = 6.

## Challenge 5 — Inclusion–exclusion

In a group of 60, 32 know Python, 28 know Java and 15 know both. How many know neither?

**Answer:** At least one = 32+28−15=45. Neither = 60−45=15.

## Challenge 6 — Stirling number

Find \(S(4,2)\).

**Answer:** Partition four distinct objects into two nonempty unlabeled groups. There are \((2^4-2)/2=7\) ways.

## Challenge 7 — Recurrence

Solve \(a_n=2a_{n-1}+3\), \(a_0=1\).

**Answer:** Put \(b_n=a_n+3\). Then \(b_n=2b_{n-1}\), \(b_0=4\). Hence \(a_n=4\cdot2^n-3\).

## Challenge 8 — Group classification

Is the set of nonzero real numbers under multiplication a group?

**Answer:** Yes, an abelian group. Identity 1; inverse of x is 1/x; multiplication is associative and commutative.

## Challenge 9 — Modular inverse

Find inverse of 9 modulo 23.

**Answer:** 18, because \(9(18)=162=7(23)+1\).

## Challenge 10 — Linear congruence

Solve \(10x\equiv15\pmod{25}\).

**Answer:** gcd(10,25)=5 divides 15. Divide by 5: \(2x\equiv3\pmod5\). Inverse of 2 mod 5 is 3, so \(x\equiv9\equiv4\pmod5\). Modulo 25, solutions are 4, 9, 14, 19, 24.

## Challenge 11 — CRT

Solve \(x\equiv2\pmod5\), \(x\equiv1\pmod3\).

**Answer:** \(x\equiv7\pmod{15}\).

## Challenge 12 — Induction

Prove \(1+2+\cdots+n=n(n+1)/2\).

**Answer checkpoint:** Base n=1. Assume sum through k is \(k(k+1)/2\). Add k+1:
\[
\frac{k(k+1)}2+(k+1)=\frac{(k+1)(k+2)}2.
\]

## Challenge 13 — Pigeonhole

What is the minimum number of integers chosen from \(\{1,\ldots,20\}\) to guarantee two have the same remainder modulo 6?

**Answer:** 7. There are six possible remainders; six selected values could all have distinct remainders, but the seventh forces a repeat.

## Challenge 14 — Boolean algebra

Simplify \(x\lor(x\land y)\).

**Answer:** \(x\), by the absorption law.

## Challenge 15 — Diophantine equation

Does \(14x+35y=8\) have integer solutions?

**Answer:** No. gcd(14,35)=7 does not divide 8.

## Challenge 16 — Mixed reasoning

A function \(f:A\to B\) is injective and \(|A|=|B|<\infty\). Must it be surjective?

**Answer:** Yes. An injection maps the \(|A|\) elements to \(|A|\) distinct elements of B. Since B has exactly that many elements, none can be left out.

## How to use this set

- First attempt without looking at answers.
- Label each question with its topic and the theorem used.
- For every wrong answer, write the exact reason: wrong model, wrong condition, arithmetic, or proof gap.
- Reattempt missed questions after a gap.

