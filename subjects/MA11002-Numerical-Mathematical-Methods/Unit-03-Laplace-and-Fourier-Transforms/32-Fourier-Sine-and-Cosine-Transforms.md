# Lesson 32 — Fourier Sine and Cosine Transforms

## 1. Why separate sine and cosine transforms?

For a function defined on the positive half-line \(x\geq0\), we can represent it using cosine waves or sine waves.

These are called the Fourier cosine transform and Fourier sine transform. They are closely related to even and odd extensions of the original function.

We use the following convention throughout this lesson.

## 2. Fourier cosine transform

Define the (unnormalized) cosine transform by

$$
\boxed{
F_c(\omega)=\int_0^\infty f(x)\cos(\omega x)\,dx.
}
$$

Its inverse is

$$
\boxed{
f(x)=\frac{2}{\pi}
\int_0^\infty F_c(\omega)\cos(\omega x)\,d\omega.
}
$$

## 3. Fourier sine transform

Define the (unnormalized) sine transform by

$$
\boxed{
F_s(\omega)=\int_0^\infty f(x)\sin(\omega x)\,dx.
}
$$

Its inverse is

$$
\boxed{
f(x)=\frac{2}{\pi}
\int_0^\infty F_s(\omega)\sin(\omega x)\,d\omega.
}
$$

**Convention warning:** Some textbooks define the transforms with a factor \(\sqrt{2/\pi}\), so the inverse has the same factor. The convention here places no constant in the forward transform and \(2/\pi\) in the inverse.

## 4. Connection with even and odd extensions

- The cosine transform corresponds to extending \(f(x)\) evenly to the whole real line.
- The sine transform corresponds to extending \(f(x)\) oddly to the whole real line.

This is why cosine transforms naturally pair with even symmetry and sine transforms with odd symmetry.

## 5. Worked example: cosine transform of \(e^{-ax}\)

Let

$$
f(x)=e^{-ax},\qquad x\geq0,\quad a>0.
$$

Then

$$
F_c(\omega)=\int_0^\infty
e^{-ax}\cos(\omega x)\,dx.
$$

Using the standard integral,

$$
\int_0^\infty e^{-ax}\cos(\omega x)\,dx
=\frac{a}{a^2+\omega^2},
$$

we get

$$
\boxed{
F_c(\omega)=\frac{a}{a^2+\omega^2}.
}
$$

## 6. Worked example: sine transform of \(e^{-ax}\)

For the same function,

$$
F_s(\omega)=\int_0^\infty
e^{-ax}\sin(\omega x)\,dx.
$$

Using

$$
\int_0^\infty e^{-ax}\sin(\omega x)\,dx
=\frac{\omega}{a^2+\omega^2},
$$

we obtain

$$
\boxed{
F_s(\omega)=\frac{\omega}{a^2+\omega^2}.
}
$$

The cosine and sine transforms are different because they measure different types of components.

## 7. A useful table

For \(a>0\):

| Function \(f(x)\), \(x\geq0\) | Cosine transform \(F_c(\omega)\) | Sine transform \(F_s(\omega)\) |
|---|---|---|
| \(e^{-ax}\) | \(a/(a^2+\omega^2)\) | \(\omega/(a^2+\omega^2)\) |

Always check which transform the question asks for before selecting a formula.

## 8. Worked setup: recovering the original function

For \(f(x)=e^{-ax}\), its cosine transform is

$$
F_c(\omega)=\frac{a}{a^2+\omega^2}.
$$

The inverse cosine formula therefore gives

$$
e^{-ax}=
\frac{2}{\pi}\int_0^\infty
\frac{a\cos(\omega x)}{a^2+\omega^2}\,d\omega,
\qquad x>0.
$$

This is an integral representation of the original exponential function.

Similarly, using the sine transform,

$$
e^{-ax}=
\frac{2}{\pi}\int_0^\infty
\frac{\omega\sin(\omega x)}{a^2+\omega^2}\,d\omega,
\qquad x>0.
$$

## 9. Common mistakes

1. Mixing the normalized and unnormalized transform conventions.
2. Using the cosine inverse formula for a sine transform, or vice versa.
3. Forgetting that these one-sided transforms integrate from \(0\) to \(\infty\).
4. Assuming the sine and cosine transforms of the same function are equal.
5. Omitting the condition \(a>0\) in the exponential examples.

## 10. Practice questions

1. Define the Fourier cosine transform used in this lesson.
2. Define the Fourier sine transform used in this lesson.
3. Write the inverse cosine transform.
4. Find the cosine transform of \(e^{-ax}\), \(a>0\).
5. Find the sine transform of \(e^{-ax}\), \(a>0\).
6. Which extension is associated with the cosine transform?

### Answer check

1. \(F_c(\omega)=\int_0^\infty f(x)\cos(\omega x)\,dx\).
2. \(F_s(\omega)=\int_0^\infty f(x)\sin(\omega x)\,dx\).
3. \(f(x)=(2/\pi)\int_0^\infty F_c(\omega)\cos(\omega x)\,d\omega\).
4. \(a/(a^2+\omega^2)\).
5. \(\omega/(a^2+\omega^2)\).
6. Even extension.

## 11. Quick revision

- Cosine transform uses cosine and corresponds to even extension.
- Sine transform uses sine and corresponds to odd extension.
- Forward transforms in this convention have no prefactor.
- Both inverse transforms have the factor \(2/\pi\).

**Next:** consolidate Unit III with a Fourier-transform property table and mixed solved problems, then move to Numerical Analysis.
