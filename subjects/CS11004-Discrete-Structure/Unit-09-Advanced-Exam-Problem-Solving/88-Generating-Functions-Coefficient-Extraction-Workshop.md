# Lesson 88 — Generating Functions: Coefficient Extraction Workshop

## 1. The coefficient is the answer

If:
\[
A(x)=\sum_{n\ge0}a_nx^n,
\]
then \(a_n\) is the coefficient of \(x^n\), written \([x^n]A(x)\).

Useful series:
\[
\frac1{1-x}=\sum_{n\ge0}x^n,
\quad
\frac1{(1-x)^2}=\sum_{n\ge0}(n+1)x^n.
\]
More generally:
\[
\frac1{(1-x)^k}=\sum_{n\ge0}\binom{n+k-1}{k-1}x^n.
\]

## 2. Shifts

If \(A(x)=\sum_{n\ge0}a_nx^n\), then:
\[
xA(x)=\sum_{n\ge1}a_{n-1}x^n.
\]
Multiplication by x shifts coefficients one place to the right.

For a recurrence, this shift is how the generating-function equation is assembled.

## 3. Product means convolution

If \(A(x)=\sum a_nx^n\) and \(B(x)=\sum b_nx^n\), then:
\[
[x^n](A(x)B(x))=\sum_{j=0}^{n}a_jb_{n-j}.
\]
This is useful when a problem asks for the number of ways to combine two independent choices whose sizes add to n.

## 4. Example: nonnegative solutions

Number of nonnegative integer solutions to \(x_1+x_2+x_3=n\) has generating function:
\[
(1+x+x^2+\cdots)^3=\frac1{(1-x)^3}.
\]
Therefore coefficient:
\[
[x^n]\frac1{(1-x)^3}=\binom{n+2}{2}.
\]
For n=5, the answer is \(\binom72=21\).

## 5. Example: at most two of each type

Suppose a selection uses 0, 1 or 2 objects of each of two types, and total selected is 3. Generating function:
\[
(1+x+x^2)^2.
\]
Coefficient of \(x^3\) is 2, corresponding to (1,2) and (2,1).

## 6. Recovering Fibonacci numbers

Let \(F_0=0,F_1=1\), and \(F_n=F_{n-1}+F_{n-2}\). Its generating function is:
\[
F(x)=\frac{x}{1-x-x^2}.
\]
The denominator encodes the recurrence; the numerator and initial values encode the starting terms.

## 7. Practice

1. Find \([x^4](1-x)^{-2}\).
2. Find the number of nonnegative solutions to \(a+b+c=7\).
3. Find the coefficient of \(x^3\) in \((1+x+x^2)^2\).
4. State the generating function for the constant sequence 1,1,1,...
5. Explain what multiplication of two ordinary generating functions counts.

### Answers

1. 5.
2. \(\binom{9}{2}=36\).
3. 2.
4. \(1/(1-x)\).
5. It combines choices from two sequences; coefficient n is the sum over all splits of n between the two components.

## Exam checklist

- Identify the sequence represented by each factor.
- Convert the question into a coefficient extraction.
- Apply the correct binomial-series identity.
- Check the first few coefficients to catch indexing errors.
