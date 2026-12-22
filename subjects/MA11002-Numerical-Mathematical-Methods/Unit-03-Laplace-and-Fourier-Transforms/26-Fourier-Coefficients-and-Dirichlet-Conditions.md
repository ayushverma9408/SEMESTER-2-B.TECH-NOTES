# Lesson 26 — Fourier Coefficients and Dirichlet Conditions

## 1. The Fourier series formula

For a function of period \(2L\),

$$
f(x)=\frac{a_0}{2}
+\sum_{n=1}^{\infty}
\left[
a_n\cos\left(\frac{n\pi x}{L}\right)
+b_n\sin\left(\frac{n\pi x}{L}\right)
\right].
$$

The coefficients are

$$
a_0=\frac{1}{L}\int_{-L}^{L}f(x)\,dx,
$$

$$
a_n=\frac{1}{L}\int_{-L}^{L}
f(x)\cos\left(\frac{n\pi x}{L}\right)\,dx,
$$

$$
b_n=\frac{1}{L}\int_{-L}^{L}
f(x)\sin\left(\frac{n\pi x}{L}\right)\,dx.
$$

Why do these separate integrals work? The sine and cosine functions at different integer harmonics are orthogonal over a complete period.

## 2. Orthogonality: the key idea

Over \((-L,L)\), for positive integers \(m,n\),

$$
\int_{-L}^{L}
\cos\left(\frac{n\pi x}{L}\right)
\sin\left(\frac{m\pi x}{L}\right)dx=0.
$$

Also, for \(m\ne n\),

$$
\int_{-L}^{L}
\cos\left(\frac{n\pi x}{L}\right)
\cos\left(\frac{m\pi x}{L}\right)dx=0,
$$

$$
\int_{-L}^{L}
\sin\left(\frac{n\pi x}{L}\right)
\sin\left(\frac{m\pi x}{L}\right)dx=0.
$$

For \(n\geq1\),

$$
\int_{-L}^{L}\cos^2\left(\frac{n\pi x}{L}\right)dx=L,
$$

$$
\int_{-L}^{L}\sin^2\left(\frac{n\pi x}{L}\right)dx=L.
$$

The integral of a product of two different harmonics vanishes. This allows us to isolate one coefficient at a time.

## 3. A reliable method for finding a Fourier series

1. Identify the interval and period. For \((-L,L)\), the period is \(2L\).
2. Check whether the function is even or odd.
3. Choose the correct coefficient formula.
4. Evaluate \(a_0\), then the required \(a_n\) and \(b_n\).
5. Substitute the coefficients into the series.
6. State the convergence value at any jump discontinuity.

## 4. Worked example: Fourier series of \(f(x)=x\)

Find the Fourier series of \(f(x)=x\) on \((-L,L)\), with periodic extension of period \(2L\).

### Step 1: Use symmetry

Since

$$
f(-x)=-x=-f(x),
$$

the function is odd.

Therefore,

$$
a_0=0,\qquad a_n=0.
$$

Only sine coefficients are needed.

### Step 2: Calculate \(b_n\)

$$
b_n=\frac{1}{L}\int_{-L}^{L}
x\sin\left(\frac{n\pi x}{L}\right)dx.
$$

The product of two odd functions is even, so

$$
b_n=\frac{2}{L}\int_0^L
x\sin\left(\frac{n\pi x}{L}\right)dx.
$$

Use integration by parts. Let

$$
u=x,\qquad
dv=\sin\left(\frac{n\pi x}{L}\right)dx.
$$

Then

$$
du=dx,\qquad
v=-\frac{L}{n\pi}
\cos\left(\frac{n\pi x}{L}\right).
$$

Thus

$$
b_n=
-\frac{2}{n\pi}
\left[x\cos\left(\frac{n\pi x}{L}\right)\right]_0^L
+\frac{2}{n\pi}\int_0^L
\cos\left(\frac{n\pi x}{L}\right)dx.
$$

The remaining integral is zero, and

$$
\cos(n\pi)=(-1)^n.
$$

Therefore,

$$
b_n=\frac{2L(-1)^{n+1}}{n\pi}.
$$

### Step 3: Write the series

$$
\boxed{
x=\frac{2L}{\pi}
\left[
\sin\left(\frac{\pi x}{L}\right)
-\frac{1}{2}\sin\left(\frac{2\pi x}{L}\right)
+\frac{1}{3}\sin\left(\frac{3\pi x}{L}\right)
-\cdots
\right]
}
$$

for \(-L<x<L\).

At the endpoints of the periodic extension, the left and right limits average to zero.

## 5. Dirichlet conditions

A common sufficient set of conditions for Fourier convergence over one period is:

1. The function is absolutely integrable over one period.
2. It has only a finite number of maxima and minima in one period.
3. It has only a finite number of finite jump discontinuities in one period.
4. It is single-valued and piecewise sufficiently smooth (the usual classroom statement is piecewise continuous with piecewise smooth behaviour).

Under these conditions, the Fourier series converges to:

- \(f(x)\) at points of continuity;
- \(\dfrac{f(x^-)+f(x^+)}{2}\) at a finite jump.

These are sufficient conditions, not a claim that every function outside them has a divergent Fourier series.

## 6. What happens at a discontinuity?

Consider the periodic extension of \(f(x)=x\) from \((-L,L)\).

At \(x=L\), the left limit is \(L\). Immediately to the right, periodic repetition makes the value approach \(-L\).

So the Fourier series converges there to

$$
\frac{L+(-L)}{2}=0.
$$

This explains why the series represents the midpoint at the jump rather than either endpoint value.

## 7. Exam approach

For a full Fourier-series problem:

- Write the period and the general formula first.
- Identify symmetry before integrating.
- Show the coefficient integral and its limits clearly.
- Keep \(n\) symbolic until the final expression.
- Mention the interval where the series represents the function.
- If asked about convergence, state the midpoint rule at jumps.

## 8. Practice questions

1. State the orthogonality property of sine and cosine functions.
2. Write the formulas for \(a_0\), \(a_n\), and \(b_n\).
3. Find the Fourier coefficients of \(f(x)=x\) on \((-L,L)\).
4. State the Dirichlet conditions in the standard engineering-mathematics form.
5. At a jump where the left limit is 4 and the right limit is 10, what is the Fourier-series limit?

### Answer check

1. Integrals of products of distinct harmonics over a full period are zero; sine and cosine are also mutually orthogonal.
2. See Section 1.
3. \(a_0=a_n=0\), \(b_n=2L(-1)^{n+1}/(n\pi)\).
4. See Section 5.
5. \((4+10)/2=7\).

## 9. Quick revision

- Orthogonality isolates individual Fourier coefficients.
- Even/odd symmetry can eliminate half the integrals.
- A piecewise smooth periodic function satisfies the usual sufficient Dirichlet conditions.
- At a jump, the series converges to the average of the one-sided limits.

**Next:** use symmetry to obtain half-range sine and cosine series.
