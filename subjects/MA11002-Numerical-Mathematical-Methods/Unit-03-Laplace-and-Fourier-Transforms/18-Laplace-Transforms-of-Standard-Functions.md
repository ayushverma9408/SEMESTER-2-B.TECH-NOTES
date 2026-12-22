# Lesson 18 — Laplace Transforms of Standard Functions

This lesson builds a practical transform table. Learn to recognise the function first, then select the matching formula.

## 1. Standard transform table

For values of $s$ where the integrals converge:

| Function $f(t)$ | Laplace transform $F(s)$ |
|---|---|
| $1$ | $1/s$ |
| $t$ | $1/s^2$ |
| $t^n$ | $n!/s^{n+1}$ |
| $e^{at}$ | $1/(s-a)$ |
| $\\sin bt$ | $b/(s^2+b^2)$ |
| $\\cos bt$ | $s/(s^2+b^2)$ |
| $\\sinh bt$ | $b/(s^2-b^2)$ |
| $\\cosh bt$ | $s/(s^2-b^2)$ |

For the trigonometric transforms, $b$ is a constant frequency. For hyperbolic functions, the usual convergence condition is $s>|b|$.

## 2. Deriving the sine transform

By definition:

$$\\mathcal{L}\\{\\sin bt\\}
=\\int_0^\\infty e^{-st}\\sin(bt)\\,dt.$$

Evaluating the integral gives:

$$\\boxed{\\mathcal{L}\\{\\sin bt\\}
=\\frac{b}{s^2+b^2},\\quad s>0.}$$

Similarly:

$$\\boxed{\\mathcal{L}\\{\\cos bt\\}
=\\frac{s}{s^2+b^2},\\quad s>0.}$$

Do not interchange the numerators: sine has $b$; cosine has $s$.

## 3. Hyperbolic functions

Recall:

$$\\sinh(bt)=\\frac{e^{bt}-e^{-bt}}2,$$

$$\\cosh(bt)=\\frac{e^{bt}+e^{-bt}}2.$$

Using linearity and the exponential transform:

$$\\boxed{\\mathcal{L}\\{\\sinh bt\\}
=\\frac{b}{s^2-b^2},\\quad s>|b|,}$$

$$\\boxed{\\mathcal{L}\\{\\cosh bt\\}
=\\frac{s}{s^2-b^2},\\quad s>|b|.}$$

## 4. Worked example 1 — A trigonometric combination

Find:

$$\\mathcal{L}\\{3\\sin 2t+4\\cos 2t\\}.$$

Use the standard formulas:

$$3\\mathcal{L}\\{\\sin 2t\\}
+4\\mathcal{L}\\{\\cos 2t\\}.$$

Therefore:

$$\\boxed{F(s)=\\frac6{s^2+4}+\\frac{4s}{s^2+4}
=\\frac{4s+6}{s^2+4}.}$$

## 5. Worked example 2 — Polynomial plus exponential

Find:

$$\\mathcal{L}\\{2t^2-5e^{3t}+7\\}.$$

Transform each term:

$$F(s)=2\\frac{2!}{s^3}
-5\\frac1{s-3}+7\\frac1s.$$

Thus:

$$\\boxed{F(s)=\\frac4{s^3}-\\frac5{s-3}+\\frac7s,\\quad s>3.}$$

## 6. Worked example 3 — A frequency check

Find the transform of $\\sin(5t)$.

Compare with $\\sin(bt)$, so $b=5$:

$$\\boxed{\\mathcal{L}\\{\\sin 5t\\}
=\\frac5{s^2+25}.}$$

The number multiplying $t$ inside the sine becomes the numerator and is squared in the denominator.

## 7. How to approach a transform question

1. Split sums into individual terms.
2. Identify whether each term is a power, exponential, sine, cosine or hyperbolic function.
3. Substitute the correct constant into the formula.
4. Preserve all coefficients and signs.
5. State a convergence condition if the question asks for it.

## 8. Common mistakes

- Writing $s$ in the numerator for sine.
- Writing $b$ in the numerator for cosine.
- Using $s^2+b^2$ for hyperbolic functions instead of $s^2-b^2$.
- Forgetting that $\\mathcal{L}\\{t^2\\}=2/s^3$, not $1/s^3$.
- Dropping negative signs when transforming a linear combination.

## 9. Practice questions

Find the Laplace transform.

1. $\\sin 3t$.
2. $\\cos 4t$.
3. $\\sinh 2t$.
4. $2t^3+3\\cos t$.
5. $5e^{-2t}+\\sin 2t$.

### Answer check

1. $3/(s^2+9)$.
2. $s/(s^2+16)$.
3. $2/(s^2-4)$, for $s>2$.
4. $12/s^4+3s/(s^2+1)$.
5. $5/(s+2)+2/(s^2+4)$.

## 10. Exam-style questions

**2 marks:** Write the transforms of $\\sin bt$ and $\\cos bt$.

**3 marks:** Derive the transform of $\\sinh bt$ using exponentials.

**5 marks:** Find the Laplace transform of a function containing polynomial, exponential and trigonometric terms.

## Quick revision

- Power: $\\mathcal{L}\\{t^n\\}=n!/s^{n+1}$.
- Exponential: $\\mathcal{L}\\{e^{at}\\}=1/(s-a)$.
- Sine: $b/(s^2+b^2)$.
- Cosine: $s/(s^2+b^2)$.
- Hyperbolic sine: $b/(s^2-b^2)$.
- Hyperbolic cosine: $s/(s^2-b^2)$.
