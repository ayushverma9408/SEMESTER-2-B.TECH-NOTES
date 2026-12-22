# Lesson 25 — Periodic Functions and the Basics of Fourier Series

## 1. Why do we study Fourier series?

Many functions in engineering repeat after a fixed interval. Examples include alternating voltage, rotating motion, sound waves and repeating signals.

A Fourier series expresses a suitable periodic function as a sum of simple sine and cosine waves. Instead of handling one complicated repeating curve, we study its sinusoidal components.

## 2. Periodic functions

A function \(f(x)\) is periodic with period \(T>0\) if

$$
f(x+T)=f(x)
$$

for every \(x\) in its domain.

The smallest positive value of \(T\), when it exists, is called the fundamental period.

**Examples**

- \(\sin x\) and \(\cos x\) have fundamental period \(2\pi\).
- \(\sin 3x\) has period \(2\pi/3\).
- A constant function repeats for every positive \(T\); it has no unique smallest positive period.

For a function of period \(2L\), one complete cycle can be studied on any interval of length \(2L\), commonly \((-L,L)\).

## 3. The idea behind a Fourier series

For a function with period \(2L\), we try to represent it as

$$
f(x)=\frac{a_0}{2}
+\sum_{n=1}^{\infty}
\left[
a_n\cos\left(\frac{n\pi x}{L}\right)
+b_n\sin\left(\frac{n\pi x}{L}\right)
\right].
$$

Here:

- \(a_0/2\) is the average or constant component.
- \(a_n\) measures the contribution of the \(n\)-th cosine wave.
- \(b_n\) measures the contribution of the \(n\)-th sine wave.
- \(n=1,2,3,\ldots\) labels the harmonics.

The terms with \(n=1\), \(n=2\), and \(n=3\) are called the first, second and third harmonics.

The angular frequency of the fundamental sine/cosine component is \(\pi/L\), and the corresponding period is \(2L\).

## 4. Standard Fourier coefficients

For a piecewise continuous function on \((-L,L)\), the coefficients are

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

Do not confuse \(a_0\) with the constant term in the series: the constant term is \(a_0/2\).

A useful memory aid:

- \(a\)-coefficients pair the function with cosine.
- \(b\)-coefficients pair the function with sine.

We derive and practise these integrals in the next lesson.

## 5. A simple example: the constant function

Let \(f(x)=C\) on \((-L,L)\), periodically extended.

Then

$$
a_0=\frac{1}{L}\int_{-L}^{L}C\,dx
=\frac{1}{L}(2LC)=2C.
$$

For \(n\geq1\),

$$
a_n=\frac{C}{L}\int_{-L}^{L}
\cos\left(\frac{n\pi x}{L}\right)dx=0,
$$

and

$$
b_n=\frac{C}{L}\int_{-L}^{L}
\sin\left(\frac{n\pi x}{L}\right)dx=0.
$$

Therefore the Fourier series is simply

$$
f(x)=\frac{a_0}{2}=C.
$$

This is exactly what we expect: a constant function needs no sine or cosine waves.

## 6. What does a Fourier series converge to?

Under the usual Dirichlet conditions, the Fourier series converges:

- to \(f(x)\) at a point where \(f\) is continuous;
- to the average of the left- and right-hand limits at a jump discontinuity.

At a jump at \(x=c\), the limiting value is

$$
\frac{f(c^-)+f(c^+)}{2}.
$$

This means the Fourier series does not necessarily equal the originally assigned value at a jump.

## 7. Worked example: identify the period

Find the fundamental period of

$$
f(x)=\cos(4x)+\sin(6x).
$$

The individual periods are

$$
T_1=\frac{2\pi}{4}=\frac{\pi}{2},
\qquad
T_2=\frac{2\pi}{6}=\frac{\pi}{3}.
$$

A common period must be a common multiple of these two values. The smallest positive common period is \(\pi\), since

$$
f(x+\pi)=\cos(4x+4\pi)+\sin(6x+6\pi)=f(x).
$$

Hence the fundamental period is \(\boxed{\pi}\).

## 8. Common mistakes

1. Writing \(a_0\) instead of \(a_0/2\) as the constant term.
2. Forgetting that the standard formula above is for a period of \(2L\).
3. Using \(n\pi x/L\) inconsistently in the coefficient integrals.
4. Assuming the series equals the assigned function value at every jump.

## 9. Practice questions

1. Define a periodic function and its fundamental period.
2. Find the period of \(\sin 5x\).
3. Find the period of \(\cos 2x+\sin 3x\).
4. Write the general Fourier series for a function of period \(2L\).
5. What value does a Fourier series approach at a jump discontinuity?

### Answer check

1. \(f(x+T)=f(x)\); the smallest positive such \(T\) is the fundamental period.
2. \(2\pi/5\).
3. \(2\pi\).
4. Use the general expansion in Section 3.
5. The average of the left- and right-hand limits.

## 10. Quick revision

- Period \(2L\) means one cycle repeats after \(2L\).
- Fourier series uses a constant term plus sine and cosine harmonics.
- The constant term is \(a_0/2\).
- Coefficients are calculated by integration over one complete period.
- At a jump, the series converges to the midpoint of the two one-sided limits.

**Next:** derive the Fourier coefficients and understand the conditions that guarantee convergence.
