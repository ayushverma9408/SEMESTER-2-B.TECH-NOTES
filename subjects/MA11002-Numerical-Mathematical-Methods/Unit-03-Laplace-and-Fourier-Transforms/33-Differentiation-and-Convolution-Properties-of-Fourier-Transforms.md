# Lesson 33 — Differentiation and Convolution Properties of Fourier Transforms

## 1. Convention used

We use the Fourier transform pair

$$
F(\omega)=\int_{-\infty}^{\infty}f(x)e^{-i\omega x}\,dx,
$$

$$
f(x)=\frac{1}{2\pi}\int_{-\infty}^{\infty}
F(\omega)e^{i\omega x}\,d\omega.
$$

All constants and signs below follow this convention.

## 2. Transform of a derivative

If \(f(x)\) and its derivative satisfy suitable decay and integrability conditions, then

$$
\boxed{\mathcal F\{f'(x)\}=i\omega F(\omega).}
$$

### Derivation

Start with

$$
\mathcal F\{f'\}=
\int_{-\infty}^{\infty}f'(x)e^{-i\omega x}\,dx.
$$

Integrate by parts:

$$
=\left[f(x)e^{-i\omega x}\right]_{-\infty}^{\infty}
+i\omega\int_{-\infty}^{\infty}f(x)e^{-i\omega x}\,dx.
$$

If \(f(x)\to0\) at both ends, the boundary term vanishes. Hence

$$
\mathcal F\{f'\}=i\omega F(\omega).
$$

Repeated differentiation gives

$$
\boxed{\mathcal F\{f^{(n)}(x)\}=(i\omega)^nF(\omega).}
$$

For the second derivative,

$$
\mathcal F\{f''(x)\}=-\omega^2F(\omega).
$$

## 3. Transform of multiplication by \(x\)

Differentiate the transform with respect to \(\omega\):

$$
\frac{dF}{d\omega}
=\int_{-\infty}^{\infty}
f(x)(-ix)e^{-i\omega x}\,dx.
$$

Therefore,

$$
\boxed{\mathcal F\{xf(x)\}
=i\frac{dF}{d\omega}.}
$$

More generally,

$$
\mathcal F\{x^nf(x)\}
=i^n\frac{d^nF}{d\omega^n},
$$

when the required differentiation and integration conditions hold.

## 4. Worked example: transform of a derivative

Suppose

$$
\mathcal F\{f(x)\}=\frac{1}{a+i\omega},
\qquad a>0.
$$

Find the transform of \(f'(x)\).

Use the derivative property:

$$
\mathcal F\{f'(x)\}
=i\omega F(\omega).
$$

Thus

$$
\boxed{
\mathcal F\{f'(x)\}
=\frac{i\omega}{a+i\omega}.
}
$$

No fresh integration is needed.

## 5. Convolution of two functions

The convolution of \(f\) and \(g\) is defined by

$$
(f*g)(x)=
\int_{-\infty}^{\infty}f(u)g(x-u)\,du.
$$

Think of it as combining one function with a shifted and reversed copy of another. It appears in signal processing, systems and differential equations.

## 6. Convolution theorem

If

$$
\mathcal F\{f(x)\}=F(\omega),
\qquad
\mathcal F\{g(x)\}=G(\omega),
$$

then

$$
\boxed{
\mathcal F\{f*g\}=F(\omega)G(\omega).
}
$$

With our convention, the product in the frequency domain has no extra constant.

The related product theorem is

$$
\boxed{
\mathcal F\{f(x)g(x)\}
=\frac{1}{2\pi}(F*G)(\omega).
}
$$

Here the convolution on the right is taken with respect to frequency.

## 7. Worked example: convolution theorem

Suppose

$$
F(\omega)=\frac{1}{a+i\omega},
\qquad
G(\omega)=\frac{1}{b+i\omega},
$$

where \(a,b>0\).

Then

$$
\mathcal F\{f*g\}
=F(\omega)G(\omega)
=\boxed{\frac{1}{(a+i\omega)(b+i\omega)}}.
$$

The key point is the method: convolution in the original variable becomes ordinary multiplication in the transform variable.

## 8. Property summary

| Original function | Fourier transform |
|---|---|
| \(f'(x)\) | \(i\omega F(\omega)\) |
| \(f''(x)\) | \(-\omega^2F(\omega)\) |
| \(x f(x)\) | \(iF'(\omega)\) |
| \(f*g\) | \(F(\omega)G(\omega)\) |
| \(f(x)g(x)\) | \((1/2\pi)(F*G)(\omega)\) |

## 9. Conditions and cautions

- The derivative formula assumes the boundary term vanishes; otherwise boundary contributions must be retained.
- The convolution theorem is stated here for functions for which the relevant integrals and transforms are well-defined.
- Do not mix this convention with a symmetric-normalization convention.
- A prime on \(F\) means differentiation with respect to \(\omega\), not \(x\).

## 10. Practice questions

1. State the transform of \(f'(x)\).
2. State the transform of \(f''(x)\).
3. If \(\mathcal F\{f\}=F\), find \(\mathcal F\{xf(x)\}\).
4. State the convolution theorem.
5. If \(F=1/(a+i\omega)\) and \(G=1/(b+i\omega)\), find the transform of \(f*g\).

### Answer check

1. \(i\omega F(\omega)\).
2. \(-\omega^2F(\omega)\).
3. \(iF'(\omega)\).
4. \(\mathcal F\{f*g\}=FG\).
5. \(1/[(a+i\omega)(b+i\omega)]\).

## 11. Quick revision

- Differentiation in \(x\) becomes multiplication by \(i\omega\).
- Multiplication by \(x\) becomes \(i\) times differentiation in \(\omega\).
- Convolution in \(x\) becomes multiplication in \(\omega\).
- Keep track of the transform convention and boundary conditions.

**Next:** apply the transform definitions and properties to mixed exam-style problems.
