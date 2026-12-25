# Lesson 56 — Recurrences and Generating Functions Workshop

## 1. Recurrence relations
A recurrence defines terms using earlier terms plus initial conditions. The recurrence alone may not determine a unique sequence without enough initial values.

## 2. First-order example
Solve \(a_n=3a_{n-1}\), with \(a_0=2\).
Repeated substitution gives \(a_n=2\cdot3^n\).

## 3. Second-order homogeneous example
Solve \(a_n-5a_{n-1}+6a_{n-2}=0\), with a₀=1 and a₁=4.
Characteristic equation: r²−5r+6=0=(r−2)(r−3).
Thus \(a_n=A2^n+B3^n\).
From A+B=1 and 2A+3B=4, obtain A=−1 and B=2.
So \(a_n=2\cdot3^n-2^n\).

## 4. Generating function idea
For sequence a₀,a₁,... define \(A(x)=\sum_{n\ge0}a_nx^n\). It stores the sequence as coefficients. Algebraic manipulation can turn a recurrence into a function whose coefficients are extracted.

For \(a_n=1\) for all n≥0:
\(A(x)=1+x+x²+\cdots=1/(1-x)\), for |x|<1 as an analytic series (or formally as a power series).

## 5. Fibonacci generating function
For F₀=0,F₁=1 and Fₙ=Fₙ₋₁+Fₙ₋₂:
\[
F(x)=\frac{x}{1-x-x^2}.
\]

## 6. Practice
1. Solve aₙ=2aₙ₋₁, a₀=5.
2. Solve aₙ−4aₙ₋₁+4aₙ₋₂=0 with a₀=1,a₁=4.
3. Write the generating function for the constant sequence 2,2,2,...

**Answers:** 1) 5·2ⁿ. 2) Repeated root 2 gives (A+Bn)2ⁿ; A=1,B=1, so (n+1)2ⁿ. 3) 2/(1−x).