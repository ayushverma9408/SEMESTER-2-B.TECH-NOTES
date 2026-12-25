# Lesson 87 — Linear Recurrences: Nonhomogeneous Cases and Repeated Roots

## 1. Homogeneous recurrence with a repeated root

For a second-order recurrence with characteristic equation \((r-\alpha)^2=0\), the general form is:
\[
a_n=(A+Bn)\alpha^n.
\]

Example:
\[
a_n=6a_{n-1}-9a_{n-2},\quad a_0=2,\ a_1=9.
\]
Characteristic equation \(r^2-6r+9=(r-3)^2\). Thus:
\[
a_n=(A+Bn)3^n.
\]
From \(a_0=2\), A=2. From \(a_1=9\):
\(3(2+B)=9\), so B=1. Therefore:
\[
a_n=(2+n)3^n.
\]

## 2. Nonhomogeneous recurrence: constant forcing

Consider:
\[
a_n=2a_{n-1}+3,\quad a_0=1.
\]
A constant particular solution p satisfies \(p=2p+3\), so p=−3. The homogeneous solution is \(C2^n\). Therefore:
\[
a_n=C2^n-3.
\]
Using \(a_0=1\), C=4. Hence \(a_n=4\cdot2^n-3\).

## 3. When the trial particular solution overlaps

For:
\[
a_n=3a_{n-1}+2^n,
\]
the homogeneous solution contains \(C3^n\). Try a particular solution \(K2^n\), since 2 is not a characteristic root.

Substitute:
\[
K2^n=3K2^{n-1}+2^n.
\]
Divide by \(2^{n-1}\): \(2K=3K+2\), so K=−2. Thus:
\[
a_n=C3^n-2\cdot2^n.
\]
Use the initial value to determine C.

If the forcing term has a base that is already a characteristic root, multiply the trial form by n (and by a higher power if the overlap has higher multiplicity).

## 4. Fibonacci-style recurrence

For \(a_n=a_{n-1}+a_{n-2}\), characteristic equation:
\[
r^2-r-1=0.
\]
Roots \(\frac{1+\sqrt5}{2}\) and \(\frac{1-\sqrt5}{2}\) are distinct, so:
\[
a_n=A\left(\frac{1+\sqrt5}{2}\right)^n+
B\left(\frac{1-\sqrt5}{2}\right)^n.
\]

## 5. Practice

1. Solve \(a_n=4a_{n-1}-4a_{n-2}\), \(a_0=1,a_1=4\).
2. Solve \(a_n=2a_{n-1}+5\), \(a_0=0\).
3. For \(a_n=5a_{n-1}-6a_{n-2}\), identify the characteristic roots.
4. In \(a_n=2a_{n-1}+3^n\), what trial form is suitable for a particular solution?
5. What change is needed if the forcing term's exponential base is already a characteristic root?

### Answers

1. Repeated root 2: \(a_n=(1+Bn)2^n\); \(a_1=4\) gives B=1. Thus \((n+1)2^n\).
2. Constant particular solution p=−5; \(a_n=C2^n-5\); a0=0 gives C=5. Thus \(5(2^n-1)\).
3. 2 and 3.
4. Try \(K3^n\), since 3 is not a characteristic root.
5. Multiply the trial form by n; increase the power of n for higher multiplicity.

## Exam checklist

- Write the characteristic polynomial with correct signs.
- Distinguish distinct and repeated roots.
- For nonhomogeneous recurrences, find homogeneous and particular parts.
- Use initial values only after forming the general solution.
- Substitute the final formula into the recurrence as a check.
