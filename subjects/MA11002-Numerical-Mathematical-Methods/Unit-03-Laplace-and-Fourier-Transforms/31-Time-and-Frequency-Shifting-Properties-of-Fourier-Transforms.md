# Lesson 31 — Time Shifting and Frequency Shifting

## 1. The transform convention

We continue with

$$
F(\omega)=\mathcal F\{f(x)\}
=\int_{-\infty}^{\infty}f(x)e^{-i\omega x}\,dx.
$$

The inverse transform is

$$
f(x)=\frac{1}{2\pi}
\int_{-\infty}^{\infty}F(\omega)e^{i\omega x}\,d\omega.
$$

In signal processing, \(x\) is often time. For that reason, a shift in \(x\) is commonly called a time shift.

## 2. Time-shifting property

If

$$
\mathcal F\{f(x)\}=F(\omega),
$$

then

$$
\boxed{
\mathcal F\{f(x-a)\}
=e^{-i\omega a}F(\omega).
}
$$

The function is shifted to the right by \(a\), and its transform is multiplied by a complex exponential.

### Derivation

Let

$$
H(\omega)=\int_{-\infty}^{\infty}
f(x-a)e^{-i\omega x}\,dx.
$$

Put \(u=x-a\). Then \(x=u+a\) and \(dx=du\):

$$
H(\omega)=
\int_{-\infty}^{\infty}
f(u)e^{-i\omega(u+a)}\,du.
$$

Separate the factor independent of \(u\):

$$
H(\omega)=e^{-i\omega a}
\int_{-\infty}^{\infty}f(u)e^{-i\omega u}\,du.
$$

Hence

$$
H(\omega)=e^{-i\omega a}F(\omega).
$$

## 3. Worked example: shift an exponential pulse

Let

$$
f(x)=
\begin{cases}
e^{-ax},&x\geq0,\\
0,&x<0,
\end{cases}
\qquad a>0.
$$

Its transform, from the previous lesson, is

$$
F(\omega)=\frac{1}{a+i\omega}.
$$

Find the transform of \(f(x-c)\), where \(c>0\).

By time shifting,

$$
\boxed{
\mathcal F\{f(x-c)\}
=\frac{e^{-i\omega c}}{a+i\omega}.
}
$$

The shift changes the phase factor but not the magnitude of the transform.

## 4. Frequency-shifting property

If

$$
\mathcal F\{f(x)\}=F(\omega),
$$

then

$$
\boxed{
\mathcal F\{e^{ibx}f(x)\}
=F(\omega-b).
}
$$

Multiplication by a complex exponential in the original variable shifts the transform along the frequency axis.

### Derivation

$$
\mathcal F\{e^{ibx}f(x)\}
=\int_{-\infty}^{\infty}
e^{ibx}f(x)e^{-i\omega x}\,dx.
$$

Combine the exponentials:

$$
=\int_{-\infty}^{\infty}
f(x)e^{-i(\omega-b)x}\,dx.
$$

This is exactly

$$
F(\omega-b).
$$

## 5. Worked example: frequency shift

Suppose

$$
\mathcal F\{f(x)\}=F(\omega).
$$

Find the transform of \(e^{i5x}f(x)\).

Use \(b=5\):

$$
\boxed{
\mathcal F\{e^{i5x}f(x)\}=F(\omega-5).
}
$$

The spectrum is shifted by 5 units in angular frequency.

Similarly,

$$
\mathcal F\{e^{-i5x}f(x)\}=F(\omega+5).
$$

## 6. Connection with sine and cosine modulation

Euler's identities give

$$
\cos(bx)=\frac{e^{ibx}+e^{-ibx}}{2},
$$

$$
\sin(bx)=\frac{e^{ibx}-e^{-ibx}}{2i}.
$$

Therefore,

$$
\boxed{
\mathcal F\{f(x)\cos(bx)\}
=\frac{1}{2}
\left[F(\omega-b)+F(\omega+b)\right]
}
$$

and

$$
\boxed{
\mathcal F\{f(x)\sin(bx)\}
=\frac{1}{2i}
\left[F(\omega-b)-F(\omega+b)\right].
}
$$

Multiplication by a cosine or sine creates two shifted copies of the original transform.

## 7. Compare the two shifting rules

| Change in original function | Effect on transform |
|---|---|
| \(f(x-a)\) | \(e^{-i\omega a}F(\omega)\) |
| \(e^{ibx}f(x)\) | \(F(\omega-b)\) |

**Memory aid:**

- Shift the function in \(x\): multiply the transform by an exponential.
- Multiply the function by an exponential: shift the transform's frequency argument.

## 8. Practice questions

1. State the time-shifting property.
2. State the frequency-shifting property.
3. If \(\mathcal F\{f\}=F\), find \(\mathcal F\{f(x-3)\}\).
4. Find \(\mathcal F\{e^{-i2x}f(x)\}\).
5. Express the transform of \(f(x)\cos(4x)\) in terms of \(F\).

### Answer check

1. \(\mathcal F\{f(x-a)\}=e^{-i\omega a}F(\omega)\).
2. \(\mathcal F\{e^{ibx}f(x)\}=F(\omega-b)\).
3. \(e^{-i3\omega}F(\omega)\).
4. \(F(\omega+2)\).
5. \(\frac12[F(\omega-4)+F(\omega+4)]\).

## 9. Quick revision

- Time shift \(f(x-a)\) creates the factor \(e^{-i\omega a}\).
- Frequency shift \(e^{ibx}f(x)\) changes \(F(\omega)\) to \(F(\omega-b)\).
- Cosine and sine modulation produce two shifted copies.
- Always check the sign in the exponential.

**Next:** define Fourier sine and cosine transforms and practise their inverse formulas.
