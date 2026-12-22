# Lesson 28 — Fourier Integral Theorem and Representation

## 1. Why do we need a Fourier integral?

A Fourier series represents a periodic function using discrete harmonics.

But many functions are not periodic. For a non-periodic function, the frequency components are no longer restricted to integer multiples of one fundamental frequency. We use a continuous range of frequencies instead.

This leads to the Fourier integral representation.

## 2. From Fourier series to Fourier integral

For a function with period \(2L\), the Fourier series contains frequencies

$$
\omega_n=\frac{n\pi}{L}.
$$

As \(L\) becomes very large, the spacing between neighbouring frequencies,

$$
\Delta\omega=\frac{\pi}{L},
$$

becomes very small. The discrete frequency sum approaches an integral over a continuous frequency variable.

This is the main idea behind the Fourier integral theorem.

## 3. Fourier integral representation

Under suitable integrability and piecewise smoothness conditions, a real-valued function can be represented as

$$
f(x)=\int_0^\infty
\left[
A(\omega)\cos(\omega x)
+B(\omega)\sin(\omega x)
\right]d\omega
$$

at a point of continuity.

At a finite jump discontinuity, the right-hand side gives the average of the left and right limits.

The coefficient functions are

$$
A(\omega)=\frac{1}{\pi}
\int_{-\infty}^{\infty}
f(t)\cos(\omega t)\,dt,
$$

$$
B(\omega)=\frac{1}{\pi}
\int_{-\infty}^{\infty}
f(t)\sin(\omega t)\,dt.
$$

Here:

- \(t\) is the integration variable in the original function.
- \(\omega\) is a continuous angular-frequency variable.
- \(A(\omega)\) describes cosine contributions.
- \(B(\omega)\) describes sine contributions.

These formulas are one common real Fourier-integral convention. Always keep the chosen convention consistent.

## 4. Cosine and sine integral forms

If \(f\) is even, then its sine contribution vanishes:

$$
B(\omega)=0.
$$

The representation becomes

$$
f(x)=\int_0^\infty A(\omega)\cos(\omega x)\,d\omega,
$$

where

$$
A(\omega)=\frac{2}{\pi}
\int_0^\infty f(t)\cos(\omega t)\,dt.
$$

If \(f\) is odd, then its cosine contribution vanishes:

$$
A(\omega)=0.
$$

The representation becomes

$$
f(x)=\int_0^\infty B(\omega)\sin(\omega x)\,d\omega,
$$

where

$$
B(\omega)=\frac{2}{\pi}
\int_0^\infty f(t)\sin(\omega t)\,dt.
$$

These are called the Fourier cosine integral and Fourier sine integral, respectively.

## 5. Worked coefficient calculation for an even function

Consider the even function

$$
f(t)=e^{-a|t|},\qquad a>0.
$$

Since it is even, only the cosine coefficient is required:

$$
A(\omega)=\frac{2}{\pi}
\int_0^\infty e^{-at}\cos(\omega t)\,dt.
$$

Use the standard integral

$$
\int_0^\infty e^{-at}\cos(\omega t)\,dt
=\frac{a}{a^2+\omega^2},
\qquad a>0.
$$

Therefore,

$$
A(\omega)=\frac{2a}{\pi(a^2+\omega^2)}.
$$

The Fourier cosine integral representation is

$$
\boxed{
e^{-a|x|}
=\frac{2a}{\pi}\int_0^\infty
\frac{\cos(\omega x)}{a^2+\omega^2}\,d\omega
}
$$

for \(a>0\).

This example demonstrates how symmetry reduces a two-sided integral to a simpler one-sided cosine integral.

## 6. Fourier series versus Fourier integral

| Fourier series | Fourier integral |
|---|---|
| Used for periodic functions | Commonly used for non-periodic functions |
| Discrete frequencies | Continuous frequencies |
| Sum over integer harmonics | Integral over frequency |
| Coefficients \(a_n,b_n\) | Coefficient functions \(A(\omega),B(\omega)\) |

## 7. Common mistakes

1. Treating \(\omega\) as an integer harmonic index. It is continuous here.
2. Forgetting the factor \(1/\pi\) in the stated coefficient convention.
3. Integrating an even function over the whole real line without using symmetry carefully.
4. Mixing Fourier-integral conventions that place constants differently.
5. Forgetting the convergence midpoint rule at a jump.

## 8. Practice questions

1. Why is a Fourier integral useful for non-periodic functions?
2. What is the difference between discrete and continuous frequency?
3. Write the real Fourier integral representation.
4. Which coefficient vanishes when \(f\) is even?
5. Which coefficient vanishes when \(f\) is odd?
6. For \(f(t)=e^{-a|t|}\), \(a>0\), calculate \(A(\omega)\).

### Answer check

1. A non-periodic function does not have a single repeating fundamental period, so a continuous frequency representation is useful.
2. Discrete frequencies occur at separated harmonic values; continuous frequency can take any nonnegative real value.
3. See Section 3.
4. \(B(\omega)=0\).
5. \(A(\omega)=0\).
6. \(A(\omega)=2a/[\pi(a^2+\omega^2)]\).

## 9. Quick revision

- Fourier series: periodic functions and discrete harmonics.
- Fourier integral: continuous frequency representation.
- Even functions use cosine integrals.
- Odd functions use sine integrals.
- State the convention being used and keep its constants consistent.

**Next:** Fourier transforms, including their definition and basic properties.
