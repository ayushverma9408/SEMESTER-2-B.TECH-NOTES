# Lesson 57 — Catalan, Stirling and Fibonacci Problem Set

## 1. Catalan numbers
\[
C_n=\frac{1}{n+1}\binom{2n}{n}.
\]
The first values are 1,1,2,5,14,42 for n=0,...,5. They count several structures, including correctly matched parenthesis strings and full binary tree shapes under standard conventions.

Example: the number of valid pairs of parentheses is C₃=5.

## 2. Stirling numbers of the second kind
\(S(n,k)\) counts partitions of n distinct labelled objects into k nonempty, unlabelled blocks.
Recurrence:
\[
S(n,k)=kS(n-1,k)+S(n-1,k-1).
\]
Reason: the nth object either joins one of k existing blocks, or forms a new singleton block.

Example: S(4,2)=7.

## 3. Fibonacci numbers
F₀=0,F₁=1 and Fₙ=Fₙ₋₁+Fₙ₋₂.
Values: 0,1,1,2,3,5,8,13,...
Useful identity: \(\sum_{i=0}^{n}F_i=F_{n+2}-1\).

## 4. Worked check
For n=5, the sum F₀+...+F₅=0+1+1+2+3+5=12.
The formula gives F₇−1=13−1=12.

## 5. Practice
1. Calculate C₄.
2. Interpret S(3,1) and S(3,3).
3. Find F₈.
4. Find the number of valid parenthesis strings with four pairs.

**Answers:** 1) 14. 2) Both equal 1: one block containing all objects; three singleton blocks. 3) 21. 4) C₄=14.

## Common distinctions
Catalan numbers count structured arrangements; Stirling numbers partition labelled objects into unlabelled nonempty groups; binomial coefficients choose an unstructured subset.