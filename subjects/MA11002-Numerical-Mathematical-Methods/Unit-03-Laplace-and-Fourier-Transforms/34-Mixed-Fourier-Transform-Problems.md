# Lesson 34 — Mixed Fourier Transform Problems

## 1. Formula sheet for this lesson

We use

$$
F(\omega)=\int_{-\infty}^{\infty}
f(x)e^{-i\omega x}\,dx,
\qquad
f(x)=\frac{1}{2\pi}\int_{-\infty}^{\infty}
F(\omega)e^{i\omega x}\,d\omega.
$$

Important properties:

| Function | Transform |
|---|---|
| \(af+bg\) | \(aF+bG\) |
| \(f(ax)\) | \((1/|a|)F(\omega/a)\) |
| \(f(x-a)\) | \(e^{-i\omega a}F(\omega)\) |
| \(e^{ibx}f(x)\) | \(F(\omega-b)\) |
| \(f'(x)\) | \(i\omega F(\omega)\) |
| \(xf(x)\) | \(iF'(\omega)\) |
| \(f*g\) | \(FG\) |

Use this table only with the convention written above.

## 2. Problem 1 — Transform of a shifted function

Suppose

$$
\mathcal F\{f(x)\}=F(\omega).
$$

Find the transform of \(f(x-4)\).

**Solution**

The time-shifting property gives

$$
\boxed{\mathcal F\{f(x-4)\}
=e^{-i4\omega}F(\omega).}
$$

The shift changes the phase factor, while the magnitude of the transform remains unchanged.

## 3. Problem 2 — Transform of a scaled function

Find the transform of \(f(3x)\), given that \(\mathcal F\{f\}=F\).

**Solution**

Use the scaling property with \(a=3\):

$$
\boxed{\mathcal F\{f(3x)\}
=\frac13F\left(\frac{\omega}{3}\right).}
$$

Remember both the factor \(1/3\) and the changed argument \(\omega/3\).

## 4. Problem 3 — Transform of a modulated function

Find the transform of \(f(x)\cos(5x)\).

**Solution**

Use

$$
\cos(5x)=\frac{e^{i5x}+e^{-i5x}}{2}.
$$

Frequency shifting gives

$$
\boxed{
\mathcal F\{f(x)\cos(5x)\}
=\frac12[F(\omega-5)+F(\omega+5)].
}
$$

## 5. Problem 4 — Transform of a derivative

Suppose

$$
F(\omega)=\frac{2}{4+\omega^2}.
$$

Find the transform of \(f''(x)\).

**Solution**

The second-derivative property is

$$
\mathcal F\{f''(x)\}=-\omega^2F(\omega).
$$

Therefore,

$$
\boxed{
\mathcal F\{f''(x)\}
=-\frac{2\omega^2}{4+\omega^2}.
}
$$

## 6. Problem 5 — Transform of \(xf(x)\)

Suppose

$$
F(\omega)=\frac{1}{a+i\omega},
\qquad a>0.
$$

Find the transform of \(xf(x)\).

**Solution**

Use

$$
\mathcal F\{xf(x)\}=i\frac{dF}{d\omega}.
$$

Differentiate:

$$
\frac{dF}{d\omega}
=-\frac{i}{(a+i\omega)^2}.
$$

Hence

$$
\boxed{
\mathcal F\{xf(x)\}
=\frac{1}{(a+i\omega)^2}.
}
$$

## 7. Problem 6 — Use the convolution theorem

If

$$
F(\omega)=\frac{1}{a+i\omega},
\qquad
G(\omega)=\frac{1}{b+i\omega},
$$

find the transform of \(f*g\).

**Solution**

By the convolution theorem,

$$
\boxed{
\mathcal F\{f*g\}
=\frac{1}{(a+i\omega)(b+i\omega)}.
}
$$

## 8. Problem 7 — Sine and cosine transforms

For \(f(x)=e^{-ax}\), \(x\geq0\), \(a>0\), calculate both one-sided transforms.

**Cosine transform**

$$
F_c(\omega)=\int_0^\infty e^{-ax}\cos(\omega x)\,dx
=\boxed{\frac{a}{a^2+\omega^2}}.
$$

**Sine transform**

$$
F_s(\omega)=\int_0^\infty e^{-ax}\sin(\omega x)\,dx
=\boxed{\frac{\omega}{a^2+\omega^2}}.
$$

Do not interchange the two answers.

## 9. How to choose a property in an exam

1. Identify what changed in the original function.
2. Match that change to the property table.
3. Write the property before substituting values.
4. Check signs, absolute values and constants.
5. If the question gives a transform pair, avoid unnecessary integration.

## 10. Practice set

1. Given \(\mathcal F\{f\}=F\), find \(\mathcal F\{f(x+2)\}\).
2. Find \(\mathcal F\{f(-4x)\}\).
3. Find \(\mathcal F\{e^{i3x}f(x)\}\).
4. Find \(\mathcal F\{f'(x)\}\) if \(F(\omega)=1/(1+\omega^2)\).
5. Find \(\mathcal F\{xf(x)\}\) if \(F(\omega)=e^{-\omega^2}\).
6. State the transform of a convolution.

### Answer check

1. \(e^{i2\omega}F(\omega)\).
2. \((1/4)F(-\omega/4)\).
3. \(F(\omega-3)\).
4. \(i\omega/(1+\omega^2)\).
5. \(-2i\omega e^{-\omega^2}\).
6. \(F(\omega)G(\omega)\).

## 11. Quick revision

- A shift in \(x\) creates a phase factor.
- Multiplication by an exponential shifts frequency.
- Scaling changes both amplitude and frequency argument.
- Derivatives become powers of \(i\omega\).
- Convolution becomes multiplication.

**Next:** revise all of Unit III and check the essential formulas before moving to numerical methods.
