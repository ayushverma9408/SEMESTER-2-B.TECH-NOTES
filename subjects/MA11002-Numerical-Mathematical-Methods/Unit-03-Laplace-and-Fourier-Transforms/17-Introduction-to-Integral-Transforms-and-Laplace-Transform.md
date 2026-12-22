# Lesson 17 — Introduction to Integral Transforms and the Laplace Transform

## 1. Why do we use integral transforms?

Differential equations contain derivatives. Sometimes solving them directly is lengthy, especially when initial conditions are given.

An **integral transform** converts a function from one representation into another. In many problems, this changes differentiation into algebraic operations, making the equation easier to solve.

A general integral transform has the form:

$$G(s)=\\int_a^b K(s,t)f(t)\\,dt.$$

- $f(t)$ is the original function.
- $G(s)$ is the transformed function.
- $K(s,t)$ is called the kernel.
- $s$ is the transform variable.

Different choices of kernel and limits give different transforms.

## 2. Laplace transform: definition

For a function $f(t)$ defined for $t\\geq0$, its Laplace transform is:

$$\\boxed{\\mathcal{L}\\{f(t)\\}=F(s)=\\int_0^\\infty e^{-st}f(t)\\,dt.}$$

Here:
- $t$ is the original time variable.
- $s$ is the transform variable.
- $e^{-st}$ is the kernel.
- $F(s)$ is the Laplace transform of $f(t)$.

The integral must converge for the transform to exist.

## 3. A first calculation: transform of 1

Take $f(t)=1$:

$$F(s)=\\int_0^\\infty e^{-st}\\,dt.$$

For $s>0$:

$$F(s)=\\left[-\\frac{e^{-st}}{s}\\right]_0^\\infty
=0-\\left(-\\frac1s\\right).$$

Therefore:

$$\\boxed{\\mathcal{L}\\{1\\}=\\frac1s,\\quad s>0.}$$

The condition $s>0$ ensures that $e^{-st}$ tends to zero as $t$ tends to infinity.

## 4. Transform of an exponential

Let $f(t)=e^{at}$:

$$F(s)=\\int_0^\\infty e^{-st}e^{at}\\,dt
=\\int_0^\\infty e^{-(s-a)t}\\,dt.$$

This converges when $s>a$, giving:

$$\\boxed{\\mathcal{L}\\{e^{at}\\}=\\frac1{s-a},\\quad s>a.}$$

For example:

$$\\mathcal{L}\\{e^{3t}\\}=\\frac1{s-3},\\quad s>3.$$

## 5. Transform of a power of t

For a non-negative integer $n$:

$$\\boxed{\\mathcal{L}\\{t^n\\}=\\frac{n!}{s^{n+1}},\\quad s>0.}$$

Some important cases are:

| Function | Laplace transform |
|---|---|
| $1$ | $1/s$ |
| $t$ | $1/s^2$ |
| $t^2$ | $2/s^3$ |
| $t^3$ | $6/s^4$ |

For example:

$$\\mathcal{L}\\{t^2\\}=\\frac{2!}{s^3}=\\frac2{s^3}.$$

## 6. Linearity

The Laplace transform is linear:

$$\\boxed{\\mathcal{L}\\{af(t)+bg(t)\\}
=aF(s)+bG(s).}$$

Here $a,b$ are constants, and $F,G$ are the transforms of $f,g$.

### Worked example

Find the Laplace transform of:

$$f(t)=4+3t+2e^{2t}.$$

Apply linearity:

$$F(s)=4\\mathcal{L}\\{1\\}
+3\\mathcal{L}\\{t\\}
+2\\mathcal{L}\\{e^{2t}\\}.$$

Therefore:

$$\\boxed{F(s)=\\frac4s+\\frac3{s^2}+\\frac2{s-2}.}$$

The common region of convergence is $s>2$.

## 7. When does a Laplace transform exist?

A common sufficient condition is that $f(t)$ is piecewise continuous on every finite interval and is of exponential order.

Being of exponential order means that, for sufficiently large $t$, there are constants $M,a$ such that:

$$|f(t)|\\leq Me^{at}.$$

Then its Laplace transform exists for sufficiently large $s$.

This is a sufficient condition used in standard engineering mathematics problems; it is not a claim that every function outside this class has no transform.

## 8. Common mistakes

- Forgetting the lower limit is zero and the upper limit is infinity.
- Replacing $s-a$ by $s+a$ in the transform of $e^{at}$.
- Forgetting the factorial in the transform of $t^n$.
- Ignoring convergence conditions.
- Applying linearity without preserving the numerical coefficients.

## 9. Practice questions

Find each transform.

1. $\mathcal{L}\\{1\\}$.
2. $\mathcal{L}\\{t\\}$.
3. $\mathcal{L}\\{t^3\\}$.
4. $\mathcal{L}\\{e^{5t}\\}$.
5. $\mathcal{L}\\{2+4t\\}$.

### Answer check

1. $1/s$, for $s>0$.
2. $1/s^2$, for $s>0$.
3. $6/s^4$, for $s>0$.
4. $1/(s-5)$, for $s>5$.
5. $2/s+4/s^2$.

## 10. Exam-style questions

**2 marks:** Define the Laplace transform of a function.

**3 marks:** Derive the Laplace transform of $e^{at}$.

**5 marks:** Find the Laplace transform of a polynomial-exponential combination using linearity.

## Quick revision

$$\\mathcal{L}\\{f(t)\\}=\\int_0^\\infty e^{-st}f(t)\\,dt$$

$$\\mathcal{L}\\{1\\}=\\frac1s,\\quad
\\mathcal{L}\\{t^n\\}=\\frac{n!}{s^{n+1}},\\quad
\\mathcal{L}\\{e^{at}\\}=\\frac1{s-a}.$$

Linearity lets us transform sums term by term.
