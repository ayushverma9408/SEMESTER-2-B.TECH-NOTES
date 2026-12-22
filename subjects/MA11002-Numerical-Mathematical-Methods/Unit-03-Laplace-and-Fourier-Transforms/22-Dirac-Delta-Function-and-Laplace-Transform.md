# Lesson 22 — Dirac Delta Function and Its Laplace Transform

## 1. What does an impulse represent?

A short-duration input can sometimes be idealised as an instantaneous impulse. Examples in mathematical models include an idealised tap, kick or instantaneous input to a system.

The **Dirac delta** is not an ordinary function with a finite height at one point. It is a generalised function (distribution) defined through how it acts under integration.

## 2. Defining property

An impulse at time $t=a$ is denoted by $\\delta(t-a)$.

Its key sampling property is:

$$
\\boxed{\\int_{-\\infty}^{\\infty}
f(t)\\delta(t-a)\\,dt=f(a).}
$$

If the integral is over $0\\leq t<\\infty$ and $a>0$, the same sampling property applies.

Informally, the impulse is concentrated at $t=a$ and has unit area.

## 3. Laplace transform of the impulse

Using the sampling property:

$$
\\mathcal L\\{\\delta(t-a)\\}
=\\int_0^\\infty e^{-st}\\delta(t-a)\\,dt.
$$

The impulse selects the value of $e^{-st}$ at $t=a$:

$$
\\boxed{\\mathcal L\\{\\delta(t-a)\\}=e^{-as},\\quad a>0.}
$$

For an impulse at the origin, introductory engineering treatments commonly use $\\mathcal L\\{\\delta(t)\\}=1$.

## 4. Worked example 1

Find:

$$
\\mathcal L\\{5\\delta(t-2)\\}.
$$

By linearity:

$$
5\\mathcal L\\{\\delta(t-2)\\}
=5e^{-2s}.
$$

Therefore:

$$
\\boxed{F(s)=5e^{-2s}.}
$$

The coefficient 5 is the impulse strength and the delay is 2.

## 5. Worked example 2 — Inverse transform

Find:

$$
\\mathcal L^{-1}\\{e^{-4s}\\}.
$$

Compare with:

$$
\\mathcal L\\{\\delta(t-a)\\}=e^{-as}.
$$

Here $a=4$, so:

$$
\\boxed{f(t)=\\delta(t-4).}
$$

## 6. Impulse combined with a function

A useful sampling identity is:

$$
f(t)\\delta(t-a)=f(a)\\delta(t-a).
$$

For example:

$$
(t^2+1)\\delta(t-3)=10\\delta(t-3),
$$

because $3^2+1=10$.

Thus:

$$
\\mathcal L\\{(t^2+1)\\delta(t-3)\\}
=10e^{-3s}.
$$

## 7. Difference between a step and an impulse

| Unit-step function | Dirac delta |
|---|---|
| Turns on at a specified time | Models an idealised instantaneous impulse |
| $u(t-a)$ | $\\delta(t-a)$ |
| Transform: $e^{-as}/s$ | Transform: $e^{-as}$ |
| Remains one after switching on | Concentrated at the impulse time in the distributional sense |

Do not confuse the two transforms.

## 8. Common mistakes

- Treating the delta as an ordinary finite-valued function.
- Writing $e^{as}$ instead of $e^{-as}$.
- Confusing $\\delta(t-a)$ with $u(t-a)$.
- Forgetting that multiplying by $f(t)$ evaluates that factor at the impulse location.

## 9. Practice questions

1. Find $\\mathcal L\\{\\delta(t-5)\\}$.
2. Find $\\mathcal L\\{3\\delta(t-1)\\}$.
3. Find $\\mathcal L^{-1}\\{7e^{-2s}\\}$.
4. Simplify $(t+4)\\delta(t-2)$.
5. Find the transform of $(t+4)\\delta(t-2)$.

### Answer check

1. $e^{-5s}$.
2. $3e^{-s}$.
3. $7\\delta(t-2)$.
4. $6\\delta(t-2)$.
5. $6e^{-2s}$.

## 10. Exam-style questions

**2 marks:** State the sampling property of the Dirac delta.

**3 marks:** Derive the Laplace transform of $\\delta(t-a)$ using its defining property.

**5 marks:** Find the Laplace transform of a weighted, delayed impulse.

## Quick revision

$$
\\mathcal L\\{\\delta(t-a)\\}=e^{-as}.
$$

$$
f(t)\\delta(t-a)=f(a)\\delta(t-a).
$$

A delayed unit-step has transform $e^{-as}/s$; a delayed unit impulse has transform $e^{-as}$.
