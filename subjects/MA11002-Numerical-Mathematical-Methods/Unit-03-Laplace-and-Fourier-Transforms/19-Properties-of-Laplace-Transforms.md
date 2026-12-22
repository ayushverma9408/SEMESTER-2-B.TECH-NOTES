# Lesson 19 — Properties of Laplace Transforms

Properties help us calculate transforms without returning to the defining integral every time.

Let:

$$\\mathcal{L}\\{f(t)\\}=F(s).$$

## 1. Linearity

For constants $a,b$:

$$\\boxed{\\mathcal{L}\\{af(t)+bg(t)\\}
=aF(s)+bG(s).}$$

**Example:** If $f(t)=2t+3$, then:

$$F(s)=2\\frac1{s^2}+3\\frac1s
=\\frac2{s^2}+\\frac3s.$$

## 2. First shifting theorem (exponential shift)

Multiplying a function by $e^{at}$ shifts its transform:

$$\\boxed{\\mathcal{L}\\{e^{at}f(t)\\}=F(s-a).}$$

In words: replace every $s$ in $F(s)$ by $s-a$.

### Worked example

Since:

$$\\mathcal{L}\\{\\sin 2t\\}=\\frac2{s^2+4},$$

we get:

$$\\mathcal{L}\\{e^{3t}\\sin 2t\\}
=\\frac2{(s-3)^2+4}.$$

## 3. Multiplication by t

If $\\mathcal{L}\\{f(t)\\}=F(s)$, then:

$$\\boxed{\\mathcal{L}\\{tf(t)\\}=-\\frac{dF}{ds}.}$$

More generally:

$$\\boxed{\\mathcal{L}\\{t^nf(t)\\}
=(-1)^n\\frac{d^nF}{ds^n}.}$$

### Worked example

Find $\\mathcal{L}\\{t\\sin 2t\\}$.

Start with:

$$F(s)=\\frac2{s^2+4}.$$

Differentiate:

$$F'(s)=-\\frac{4s}{(s^2+4)^2}.$$

Therefore:

$$\\boxed{\\mathcal{L}\\{t\\sin 2t\\}
=\\frac{4s}{(s^2+4)^2}.}$$

## 4. Transform of a derivative

If $f$ is sufficiently well behaved and $f(0^+)$ is defined:

$$\\boxed{\\mathcal{L}\\{f'(t)\\}
=sF(s)-f(0^+).}$$

For the second derivative:

$$\\boxed{\\mathcal{L}\\{f''(t)\\}
=s^2F(s)-sf(0^+)-f'(0^+).}$$

These formulas are especially important for solving initial-value ODEs.

### Worked example

Let $f(t)=t^2$. Then $F(s)=2/s^3$, and $f'(t)=2t$.

Using the derivative formula:

$$\\mathcal{L}\\{f'\\}=s\\frac2{s^3}-f(0)
=\\frac2{s^2}.$$

This agrees with $\\mathcal{L}\\{2t\\}=2/s^2$.

## 5. Integration in the time domain

If:

$$\\mathcal{L}\\{f(t)\\}=F(s),$$

then:

$$\\boxed{\\mathcal{L}\\left\\{\\int_0^t f(u)\\,du\\right\\}
=\\frac{F(s)}s.}$$

The variable $u$ is only a dummy integration variable.

### Example

Since $\\mathcal{L}\\{1\\}=1/s$:

$$\\mathcal{L}\\left\\{\\int_0^t 1\\,du\\right\\}
=\\frac1{s^2}.$$

The integral is simply $t$, whose transform is indeed $1/s^2$.

## 6. Initial value and final value theorems

Under suitable conditions:

**Initial value theorem**

$$\\boxed{f(0^+)=\\lim_{s\\to\\infty}sF(s).}$$

**Final value theorem**

$$\\boxed{\\lim_{t\\to\\infty}f(t)
=\\lim_{s\\to0^+}sF(s).}$$

The final value theorem is not valid for every function. It requires the poles of $sF(s) to satisfy the theorem's stability conditions; in particular, oscillating or growing responses generally cannot be treated by blindly taking this limit.

## 7. Quick property table

| Time-domain function | Transform |
|---|---|
| $af+bg$ | $aF+bG$ |
| $e^{at}f(t)$ | $F(s-a)$ |
| $tf(t)$ | $-F'(s)$ |
| $f'(t)$ | $sF(s)-f(0^+)$ |
| $f''(t)$ | $s^2F-sf(0^+)-f'(0^+)$ |
| $\\int_0^t f(u)du$ | $F(s)/s$ |

## 8. Practice questions

1. If $F(s)=1/(s^2+9)$, find the transform of $e^{2t}f(t)$.
2. If $F(s)=1/s^2$, find the transform of $tf(t)$.
3. State the transform of $f'(t)$.
4. State the transform of $\\int_0^t f(u)du$.
5. If $F(s)=2/s^3$, use the initial value theorem to find $f(0^+)$.

### Answer check

1. $1/((s-2)^2+9)$.
2. $-d(1/s^2)/ds=2/s^3$.
3. $sF(s)-f(0^+)$.
4. $F(s)/s$.
5. $\\lim_{s\\to\\infty}2/s^2=0$.

## 9. Exam-style questions

**2 marks:** State the first shifting theorem.

**3 marks:** Derive the Laplace transform of a first derivative.

**5 marks:** Use the multiplication-by-t property to find a transform.

## Quick revision

Remember these especially:

$$\\mathcal{L}\\{e^{at}f(t)\\}=F(s-a),$$

$$\\mathcal{L}\\{tf(t)\\}=-F'(s),$$

$$\\mathcal{L}\\{f'(t)\\}=sF(s)-f(0^+).$$

These three properties appear frequently in transform calculations and ODE solutions.
