# Lesson 23 — Convolution Theorem for Laplace Transforms

## 1. What is convolution?

Convolution combines two functions to produce a third function. It appears in systems where an output depends on the accumulated effect of an input over time.

For functions defined for $t\\geq0$, their convolution is:

$$
\\boxed{(f*g)(t)=\\int_0^t f(\\tau)g(t-\\tau)\\,d\\tau.}
$$

Here $\\tau$ is a dummy integration variable.

The upper limit is $t$, so the integral collects contributions from the interval from 0 to the current time.

## 2. Convolution theorem

If:

$$
\\mathcal L\\{f(t)\\}=F(s),\\qquad
\\mathcal L\\{g(t)\\}=G(s),
$$

then:

$$
\\boxed{\\mathcal L\\{(f*g)(t)\\}=F(s)G(s).}
$$

The inverse-transform form is:

$$
\\boxed{\\mathcal L^{-1}\\{F(s)G(s)\\}
=\\int_0^t f(\\tau)g(t-\\tau)\\,d\\tau.}
$$

In words: a product in the transform domain corresponds to a convolution in the original time domain.

## 3. Worked example 1 — Convolution of two constants

Let $f(t)=1$ and $g(t)=1$.

Then:

$$
(f*g)(t)=\\int_0^t 1\\cdot1\\,d\\tau.
$$

Therefore:

$$
\\boxed{(f*g)(t)=t.}
$$

Check using transforms:

$$
F(s)=\\frac1s,\\qquad G(s)=\\frac1s.
$$

Their product is $1/s^2$, whose inverse transform is $t$. Both methods agree.

## 4. Worked example 2 — Inverse transform using convolution

Find:

$$
\\mathcal L^{-1}\\left\\{\\frac1{s(s^2+4)}\\right\\}.
$$

Split the expression into two transform factors:

$$
F(s)=\\frac1s,\\qquad G(s)=\\frac1{s^2+4}.
$$

Their inverse transforms are:

$$
f(t)=1,\\qquad g(t)=\\frac12\\sin 2t.
$$

Apply convolution:

$$
h(t)=\\int_0^t 1\\cdot\\frac12\\sin(2(t-\\tau))\\,d\\tau.
$$

Let $v=t-\\tau$. The integral becomes:

$$
h(t)=\\frac12\\int_0^t\\sin(2v)\\,dv.
$$

Hence:

$$
h(t)=\\frac12\\left[-\\frac12\\cos(2v)\\right]_0^t.
$$

So:

$$
\\boxed{h(t)=\\frac{1-\\cos 2t}{4}.}
$$

## 5. Useful properties

For suitable functions:

**Commutative property**

$$
f*g=g*f.
$$

**Associative property**

$$
(f*g)*h=f*(g*h).
$$

**Linearity**

$$
f*(ag+bh)=a(f*g)+b(f*h).
$$

Convolution is not ordinary pointwise multiplication. The integral definition must be used.

## 6. When should you use the theorem?

Use convolution when:

- The transform expression is a product of two recognisable transforms.
- Direct partial fractions are lengthy.
- The question explicitly asks for the convolution theorem.
- You need to express an output as an integral involving an input and a response function.

If partial fractions are shorter, they are also a valid inverse-transform method unless the question specifies otherwise.

## 7. Common mistakes

- Writing $f(t)g(t)$ instead of the convolution integral.
- Using $g(\\tau)$ instead of $g(t-\\tau)$.
- Integrating from $0$ to infinity instead of $0$ to $t$ for the causal convolution.
- Forgetting to identify the two inverse transforms before integrating.
- Losing a factor such as $1/2$ in a trigonometric inverse transform.

## 8. Practice questions

1. State the convolution integral for $f*g$.
2. If $F(s)=1/s$ and $G(s)=1/s^2$, find $\\mathcal L^{-1}\\{F(s)G(s)\\}$.
3. Find the convolution of $f(t)=1$ and $g(t)=t$.
4. State the commutative property of convolution.

### Answer check

1. $(f*g)(t)=\\int_0^t f(\\tau)g(t-\\tau)\\,d\\tau$.
2. $\\mathcal L^{-1}\\{1/s^3\\}=t^2/2$.
3. $\\int_0^t(t-\\tau)\\,d\\tau=t^2/2$.
4. $f*g=g*f$.

## 9. Exam-style questions

**2 marks:** Define convolution of two functions.

**3 marks:** State the convolution theorem for Laplace transforms.

**5 marks:** Evaluate an inverse Laplace transform using the convolution integral.

## Quick revision

$$
(f*g)(t)=\\int_0^t f(\\tau)g(t-\\tau)\\,d\\tau
$$

$$
\\mathcal L\\{f*g\\}=F(s)G(s).
$$

A product in the $s$-domain becomes a convolution in the $t$-domain.
