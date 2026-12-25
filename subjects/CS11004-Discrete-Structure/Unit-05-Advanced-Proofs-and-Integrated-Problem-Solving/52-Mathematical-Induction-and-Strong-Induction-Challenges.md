# Lesson 52 — Mathematical Induction and Strong-Induction Challenges

## 1. Weak induction
To prove P(n) for all integers n≥n₀:
1. Verify P(n₀).
2. Assume P(k).
3. Use that assumption to prove P(k+1).
4. State the conclusion.

## 2. Worked sum
Prove \(1+2+\cdots+n=n(n+1)/2\).
Base n=1: both sides equal 1.
Assume the formula for k. Then
\[
1+\cdots+k+(k+1)=\frac{k(k+1)}2+(k+1)
=\frac{(k+1)(k+2)}2.
\]
This is the required formula at k+1.

## 3. Strong induction example
Every integer n≥2 is a product of primes.
Base n=2: prime.
For n>2, if n is prime we are done. Otherwise n=ab with 2≤a,b<n. By the strong induction hypothesis, a and b each factor into primes; hence so does n.

## 4. Divisibility challenge
Show \(7^n-1\) is divisible by 6 for every n≥1.
Base: 7−1=6.
Assume \(7^k-1=6t\). Then
\(7^{k+1}-1=7(7^k-1)+6=6(7t+1)\).

## 5. Common errors
- Starting at n=0 when the claim is stated only for n≥1.
- Assuming the statement for k+1 instead of k.
- Skipping the algebra that connects the induction hypothesis to the next case.
- Using weak induction where the construction needs multiple earlier cases.

## Practice
1. Prove \(1+3+\cdots+(2n-1)=n^2\).
2. Prove \(2^n\ge n+1\) for n≥0.
3. Explain why prime factorisation is naturally proved by strong induction.

**Answers/checks:** 1) Add the next odd term \(2k+1\) to k². 2) Base 0; from \(2^k\ge k+1\), \(2^{k+1}\ge2k+2\ge k+2\).