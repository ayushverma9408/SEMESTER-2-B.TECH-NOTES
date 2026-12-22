# Lesson 20 — Inverse Laplace Transforms and Partial Fractions

## 1. What is an inverse Laplace transform?

The Laplace transform maps a time-domain function $f(t)$ to a function $F(s)$:

$$f(t)\\xrightarrow{\\mathcal L}F(s).$$

The inverse transform reverses this process:

$$\\boxed{F(s)\\xrightarrow{\\mathcal L^{-1}}f(t).}$$

For example:

$$\\mathcal{L}\\{1\\}=\\frac1s
\\quad\\Longrightarrow\\quad
\\mathcal{L}^{-1}\\left\\{\\frac1s\\right\\}=1.$$

The main strategy is to rewrite $F(s)$ as a sum of standard transform forms.

## 2. Basic inverse-transform table

| $F(s)$ | $\\mathcal{L}^{-1}\\{F(s)\\}$ |
|---|---|
| $1/s$ | $1$ |
| $1/s^{n+1}$ | $t^n/n!$ |
| $1/(s-a)$ | $e^{at}$ |
| $s/(s^2+b^2)$ | $\\cos bt$ |
| $b/(s^2+b^2)$ | $\\sin bt$ |
| $1/(s^2+b^2)$ | $(1/b)\\sin bt$, for $b\\ne0$ |

Inverse transforms are linear:

$$\\mathcal{L}^{-1}\\{aF(s)+bG(s)\\}
=a f(t)+b g(t).$$

## 3. Partial fractions: distinct linear factors

Suppose:

$$F(s)=\\frac{N(s)}{(s-a)(s-b)},\\qquad a\\ne b.$$

Write:

$$\\frac{N(s)}{(s-a)(s-b)}
=\\frac{A}{s-a}+\\frac{B}{s-b}.$$

Find $A$ and $B$ by clearing denominators and comparing coefficients or substituting convenient values of $s$.

### Worked example 1

Find:

$$\\mathcal{L}^{-1}\\left\\{\\frac{5s+1}{(s+1)(s+2)}\\right\\}.$$

Set:

$$\\frac{5s+1}{(s+1)(s+2)}
=\\frac{A}{s+1}+\\frac{B}{s+2}.$$

Multiply through:

$$5s+1=A(s+2)+B(s+1).$$

Put $s=-1$:

$$-4=A\\quad\\Rightarrow\\quad A=-4.$$

Put $s=-2$:

$$-9=-B\\quad\\Rightarrow\\quad B=9.$$

Thus:

$$F(s)=-\\frac4{s+1}+\\frac9{s+2}.$$

Take inverse transforms:

$$\\boxed{f(t)=-4e^{-t}+9e^{-2t}.}$$

## 4. Repeated linear factors

For a repeated factor, include every required power:

$$\\frac{N(s)}{(s-a)^2}
=\\frac{A}{s-a}+\\frac{B}{(s-a)^2}.$$

Recall:

$$\\mathcal{L}^{-1}\\left\\{\\frac1{(s-a)^2}\\right\\}
=te^{at}.$$

### Worked example 2

Find:

$$\\mathcal{L}^{-1}\\left\\{\\frac{2s+3}{(s+1)^2}\\right\\}.$$

Rewrite the numerator:

$$2s+3=2(s+1)+1.$$

Therefore:

$$F(s)=\\frac2{s+1}+\\frac1{(s+1)^2}.$$

Hence:

$$\\boxed{f(t)=2e^{-t}+te^{-t}.}$$

## 5. Irreducible quadratic factors

For a quadratic expression, arrange the numerator to match sine and cosine forms.

### Worked example 3

Find:

$$\\mathcal{L}^{-1}\\left\\{\\frac{3s+5}{s^2+4}\\right\\}.$$

Split the expression:

$$F(s)=3\\frac{s}{s^2+4}
+\\frac52\\frac2{s^2+4}.$$

Therefore:

$$\\boxed{f(t)=3\\cos 2t+\\frac52\\sin 2t.}$$

## 6. Completing the square

If the denominator is not already in standard form, complete the square.

For example:

$$s^2+4s+13=(s+2)^2+9.$$

The numerator should also be rewritten using $(s+2)$ where possible. Then use the exponential-shifting property together with the sine and cosine transform pairs.

## 7. A reliable exam workflow

1. Check whether the rational function is proper. If the numerator degree is at least the denominator degree, perform polynomial division first.
2. Factor the denominator where possible.
3. Write the correct partial-fraction form, including repeated powers.
4. Determine the unknown constants.
5. Match each term with the standard inverse-transform table.
6. Apply linearity and simplify.
7. If a shifted quadratic appears, complete the square.

## 8. Common mistakes

- Leaving out a term for a repeated factor.
- Using $te^{at}$ for $1/(s-a)$ instead of $1/(s-a)^2$.
- Forgetting the coefficient $1/b$ when inverting $1/(s^2+b^2)$.
- Failing to complete the square for a shifted quadratic.
- Not performing polynomial division when the rational function is improper.

## 9. Practice questions

Find each inverse Laplace transform.

1. $1/(s-4)$.
2. $6/(s^3)$.
3. $(2s+5)/((s+1)(s+3))$.
4. $(s+2)/(s^2+4s+13)$.
5. $1/(s+2)^2$.

### Answer check

1. $e^{4t}$.
2. $3t^2$.
3. $3/(2(s+1))+1/(2(s+3))$, so $(3/2)e^{-t}+(1/2)e^{-3t}$.
4. $e^{-2t}\\cos 3t$.
5. $te^{-2t}$.

## 10. Exam-style questions

**2 marks:** Define the inverse Laplace transform.

**3 marks:** Find an inverse transform using partial fractions with distinct linear factors.

**5 marks:** Find an inverse transform involving repeated factors or an irreducible quadratic.

## Quick revision

- Split rational functions into standard pieces.
- Distinct factors: one constant numerator per factor.
- Repeated factors: include each power.
- Quadratics: match sine/cosine forms.
- Shifted quadratic: complete the square and use exponential shifting.
