# Lesson 35 — Unit III: Laplace and Fourier Transforms — Revision

## 1. Unit III roadmap

This unit connects three important ideas:

1. Laplace transforms convert functions of time into functions of \(s\), making initial-value differential equations easier to solve.
2. Fourier series represent periodic functions using sine and cosine harmonics.
3. Fourier integrals and transforms represent non-periodic functions through a continuous range of frequencies.

## 2. Laplace transform essentials

### Definition

$$
\mathcal L\{f(t)\}=F(s)
=\int_0^\infty e^{-st}f(t)\,dt.
$$

### Standard transforms

| Function | Laplace transform |
|---|---|
| \(1\) | \(1/s\) |
| \(t^n\) | \(n!/s^{n+1}\) |
| \(e^{at}\) | \(1/(s-a)\) |
| \(\sin bt\) | \(b/(s^2+b^2)\) |
| \(\cos bt\) | \(s/(s^2+b^2)\) |
| \(\sinh bt\) | \(b/(s^2-b^2)\) |
| \(\cosh bt\) | \(s/(s^2-b^2)\) |

Use the appropriate region of convergence, where required.

### Important properties

**Linearity**

$$
\mathcal L\{af+bg\}=aF(s)+bG(s).
$$

**First shifting theorem**

$$
\mathcal L\{e^{at}f(t)\}=F(s-a).
$$

**Derivative**

$$
\mathcal L\{f'(t)\}=sF(s)-f(0).
$$

**Second derivative**

$$
\mathcal L\{f''(t)\}
=s^2F(s)-sf(0)-f'(0).
$$

**Second shifting theorem**

$$
\mathcal L\{u(t-a)f(t-a)\}
=e^{-as}F(s).
$$

**Convolution**

$$
\mathcal L\{(f*g)(t)\}=F(s)G(s),
$$

where

$$
(f*g)(t)=\int_0^t f(u)g(t-u)\,du.
$$

## 3. Solving an initial-value ODE using Laplace transforms

A reliable sequence:

1. Take the Laplace transform of both sides.
2. Replace transforms of derivatives using initial conditions.
3. Solve the resulting algebraic equation for \(Y(s)\).
4. Use partial fractions or transform properties.
5. Take the inverse transform.
6. Check the initial conditions in the final answer.

For example,

$$
y'+ay=0,\qquad y(0)=C.
$$

Taking transforms,

$$
sY(s)-C+aY(s)=0.
$$

Therefore,

$$
Y(s)=\frac{C}{s+a},
$$

and

$$
\boxed{y(t)=Ce^{-at}.}
$$

## 4. Fourier series essentials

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
a_0=\frac1L\int_{-L}^{L}f(x)\,dx,
$$

$$
a_n=\frac1L\int_{-L}^{L}
f(x)\cos\left(\frac{n\pi x}{L}\right)dx,
$$

$$
b_n=\frac1L\int_{-L}^{L}
f(x)\sin\left(\frac{n\pi x}{L}\right)dx.
$$

### Symmetry shortcuts

- Even \(f\): \(b_n=0\); use cosine terms only.
- Odd \(f\): \(a_0=a_n=0\); use sine terms only.
- Half-range cosine series: use even extension on \((-L,L)\).
- Half-range sine series: use odd extension on \((-L,L)\).

At a jump discontinuity, the Fourier series converges to

$$
\frac{f(x^-)+f(x^+)}{2}.
$$

## 5. Fourier integral and transform essentials

One common real Fourier-integral form is

$$
f(x)=\int_0^\infty
[A(\omega)\cos(\omega x)+B(\omega)\sin(\omega x)]d\omega,
$$

where

$$
A(\omega)=\frac1\pi\int_{-\infty}^{\infty}
f(t)\cos(\omega t)\,dt,
$$

$$
B(\omega)=\frac1\pi\int_{-\infty}^{\infty}
f(t)\sin(\omega t)\,dt.
$$

For the complex Fourier transform convention used in Lessons 29–34,

$$
F(\omega)=\int_{-\infty}^{\infty}
f(x)e^{-i\omega x}\,dx,
$$

$$
f(x)=\frac1{2\pi}\int_{-\infty}^{\infty}
F(\omega)e^{i\omega x}\,d\omega.
$$

### Properties to remember

| Property | Result |
|---|---|
| Linearity | \(\mathcal F\{af+bg\}=aF+bG\) |
| Scaling | \(\mathcal F\{f(ax)\}=\frac1{|a|}F(\omega/a)\) |
| Time shift | \(\mathcal F\{f(x-a)\}=e^{-i\omega a}F(\omega)\) |
| Frequency shift | \(\mathcal F\{e^{ibx}f(x)\}=F(\omega-b)\) |
| First derivative | \(\mathcal F\{f'\}=i\omega F\) |
| Second derivative | \(\mathcal F\{f''\}=-\omega^2F\) |
| Multiplication | \(\mathcal F\{xf\}=iF'(\omega)\) |
| Convolution | \(\mathcal F\{f*g\}=FG\) |

### Sine and cosine transforms

Using the unnormalized forward convention,

$$
F_c(\omega)=\int_0^\infty f(x)\cos(\omega x)\,dx,
$$

$$
F_s(\omega)=\int_0^\infty f(x)\sin(\omega x)\,dx.
$$

Both inverse formulas use the factor \(2/\pi\).

## 6. Common exam mistakes

1. Forgetting initial-condition terms in Laplace transforms of derivatives.
2. Confusing the first and second shifting theorems.
3. Writing \(a_0\) instead of \(a_0/2\) in a Fourier series.
4. Ignoring even/odd symmetry before calculating coefficients.
5. Forgetting the midpoint rule at a jump.
6. Mixing Fourier transform conventions and their constants.
7. Confusing a Fourier sine transform with the sine coefficients of a Fourier series.

## 7. Mixed revision questions

1. Find \(\mathcal L\{t^3\}\).
2. Find \(\mathcal L\{e^{2t}\sin 3t\}\).
3. Write \(\mathcal L\{y''\}\) in terms of \(Y(s)\), \(y(0)\), and \(y'(0)\).
4. What is the constant term in a Fourier series?
5. Which Fourier coefficients vanish for an even function?
6. What is the Fourier-series limit at a jump?
7. State the Fourier transform of \(f'(x)\) using this unit's convention.
8. State the transform of \(f(x-a)\).
9. State the transform of a convolution.
10. Write the forward Fourier cosine transform.

### Answer check

1. \(6/s^4\).
2. \(3/[(s-2)^2+9]\).
3. \(s^2Y(s)-sy(0)-y'(0)\).
4. \(a_0/2\).
5. All \(b_n\).
6. The average of the one-sided limits.
7. \(i\omega F(\omega)\).
8. \(e^{-i\omega a}F(\omega)\).
9. \(F(\omega)G(\omega)\).
10. \(\int_0^\infty f(x)\cos(\omega x)\,dx\).

## 8. Unit III checklist

- [ ] Define the Laplace transform and use standard transform pairs.
- [ ] Apply linearity and shifting properties.
- [ ] Find inverse Laplace transforms.
- [ ] Use convolution and solve initial-value ODEs.
- [ ] Calculate Fourier coefficients.
- [ ] Use even/odd symmetry and half-range expansions.
- [ ] Explain Fourier integral representation.
- [ ] Calculate Fourier transforms and use their properties.
- [ ] Apply Fourier sine and cosine transforms.

**Unit III complete. Next:** begin Unit IV with finite differences and interpolation.
