# Lesson 29 — Fourier Transform: Definition and Inversion

## 1. From Fourier series to Fourier transform

A Fourier series represents a periodic function using separate sine and cosine harmonics. A non-periodic function can instead be represented using a continuous range of frequencies.

The Fourier transform converts a function of position or time into a function of frequency. It tells us how strongly different frequencies contribute to the original signal.

## 2. Convention used in this lesson

We use the angular-frequency convention

$$
\boxed{F(\omega)=\int_{-\infty}^{\infty}f(x)e^{-i\omega x}\,dx}
$$

and its inverse

$$
\boxed{f(x)=\frac{1}{2\pi}
\int_{-\infty}^{\infty}F(\omega)e^{i\omega x}\,d\omega.}
$$

Here:

- \(f(x)\) is the original function.
- \(F(\omega)\) is its Fourier transform.
- \(x\) is the original variable (often time or position).
- \(\omega\) is angular frequency, measured in radians per unit of \(x\).
- \(i\) is the imaginary unit, with \(i^2=-1\).

**Convention warning:** Some books put the factor \(1/\sqrt{2\pi}\) in both directions, or use ordinary frequency instead of angular frequency. Those conventions are also valid, but their constants differ. Do not mix formulas from different conventions.

## 3. Why does the exponential appear?

Euler's formula says

$$
e^{-i\omega x}=\cos(\omega x)-i\sin(\omega x).
$$

Therefore,

$$
F(\omega)=
\int_{-\infty}^{\infty}f(x)\cos(\omega x)\,dx
-i\int_{-\infty}^{\infty}f(x)\sin(\omega x)\,dx.
$$

The complex exponential packages the cosine and sine contributions into one expression.

## 4. When does the transform exist?

A common sufficient condition is that \(f\) is absolutely integrable:

$$
\int_{-\infty}^{\infty}|f(x)|\,dx<\infty.
$$

There are broader ways to define Fourier transforms, but absolute integrability is a useful starting point for elementary problems.

## 5. Worked example: transform of an exponential on the positive half-line

Let

$$
f(x)=
\begin{cases}
e^{-ax},&x\geq0,\\
0,&x<0,
\end{cases}
\qquad a>0.
$$

Using the definition,

$$
F(\omega)=\int_0^\infty e^{-ax}e^{-i\omega x}\,dx.
$$

Combine the exponentials:

$$
F(\omega)=\int_0^\infty e^{-(a+i\omega)x}\,dx.
$$

Since \(a>0\), the exponential decays as \(x\) increases. Hence

$$
F(\omega)=
\left[
-\frac{e^{-(a+i\omega)x}}{a+i\omega}
\right]_0^\infty
=\frac{1}{a+i\omega}.
$$

Thus,

$$
\boxed{F(\omega)=\frac{1}{a+i\omega},\qquad a>0.}
$$

## 6. A second example: transform of a rectangular pulse

Let

$$
f(x)=
\begin{cases}
1,&-A<x<A,\\
0,&\text{otherwise},
\end{cases}
\qquad A>0.
$$

Then

$$
F(\omega)=\int_{-A}^{A}e^{-i\omega x}\,dx.
$$

For \(\omega\ne0\),

$$
F(\omega)=
\left[\frac{e^{-i\omega x}}{-i\omega}\right]_{-A}^{A}
=\frac{e^{-i\omega A}-e^{i\omega A}}{-i\omega}.
$$

Using \(e^{i\theta}-e^{-i\theta}=2i\sin\theta\),

$$
\boxed{F(\omega)=\frac{2\sin(A\omega)}{\omega}.}
$$

At \(\omega=0\), use the original integral or the limit:

$$
F(0)=\int_{-A}^{A}1\,dx=2A.
$$

So the apparent division by zero is removable; the transform is finite at zero frequency.

## 7. Important interpretation

- A narrow pulse in the original variable generally spreads over a wide range of frequencies.
- A broad pulse generally concentrates more strongly near low frequencies.
- \(F(\omega)\) can be complex: its magnitude describes strength and its argument describes phase.

## 8. Practice questions

1. Write the Fourier transform and inverse transform using this lesson's convention.
2. What does \(\omega\) represent?
3. Find the transform of \(f(x)=e^{-ax}\) for \(x\geq0\), zero otherwise, where \(a>0\).
4. Find the transform of the pulse equal to 1 on \((-A,A)\) and zero elsewhere.
5. Why must the value at \(\omega=0\) be checked separately in the pulse example?

### Answer check

1. \(F(\omega)=\int_{-\infty}^{\infty}f(x)e^{-i\omega x}dx\), and \(f(x)=(1/2\pi)\int_{-\infty}^{\infty}F(\omega)e^{i\omega x}d\omega\).
2. Angular frequency.
3. \(1/(a+i\omega)\).
4. \(2\sin(A\omega)/\omega\), with value \(2A\) at \(\omega=0\).
5. The simplified expression has \(\omega\) in its denominator, although the original integral is finite at zero.

## 9. Quick revision

- Forward transform: exponential with negative sign.
- Inverse transform: exponential with positive sign and factor \(1/(2\pi)\).
- The transform changes the variable from \(x\) to \(\omega\).
- State the convention before using a transform table.

**Next:** use linearity and scaling to calculate transforms efficiently.
