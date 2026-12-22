# Lesson 21 — Second Shifting Theorem and Unit-Step Functions

## 1. Why do we need time shifting?

So far, we have transformed functions that begin at $t=0$. In applications, a signal or input may switch on later, for example at $t=a$.

The **unit-step function** lets us describe such delayed behaviour neatly.

## 2. Heaviside unit-step function

The unit-step function shifted by $a$ is:

$$
u(t-a)=
\begin{cases}
0, & t<a,\\
1, & t\\geq a.
\end{cases}
$$

It is zero before $t=a$ and becomes one from $t=a$ onward.

For example, $u(t-3)$ represents a switch that turns on at time $t=3$.

The value assigned at the single point $t=a$ does not affect the Laplace integral.

## 3. Writing a delayed function

Suppose a function is zero until $t=a$, and after that it behaves like $g(t-a)$. We write:

$$
f(t)=u(t-a)g(t-a).
$$

The key feature is that the function inside the step is expressed using the shifted variable $t-a$.

## 4. Second shifting theorem

If:

$$
\\mathcal L\\{g(t)\\}=G(s),
$$

then:

$$
\\boxed{\\mathcal L\\{u(t-a)g(t-a)\\}=e^{-as}G(s),\\quad a\\geq0.}
$$

In words:

1. Find the Laplace transform of the unshifted function $g(t)$.
2. Multiply the result by $e^{-as}$.

For the inverse transform:

$$
\\boxed{\\mathcal L^{-1}\\{e^{-as}G(s)\\}
=u(t-a)g(t-a).}
$$

## 5. Worked example 1 — Delayed polynomial

Find:

$$
\\mathcal L\\{u(t-2)(t-2)^2\\}.
$$

First, identify $g(t)=t^2$.

$$
\\mathcal L\\{t^2\\}=\\frac{2}{s^3}.
$$

The delay is $a=2$. Therefore:

$$
\\boxed{\\mathcal L\\{u(t-2)(t-2)^2\\}
=\\frac{2e^{-2s}}{s^3}.}
$$

## 6. Worked example 2 — Inverse transform

Find:

$$
\\mathcal L^{-1}\\left\\{e^{-3s}\\frac{1}{s^2+4}\\right\\}.
$$

First ignore the exponential factor:

$$
\\mathcal L^{-1}\\left\\{\\frac1{s^2+4}\\right\\}
=\\frac12\\sin 2t.
$$

Now apply the delay $a=3$ and replace $t$ by $t-3$:

$$
\\boxed{f(t)=\\frac12u(t-3)\\sin(2(t-3)).}
$$

## 7. Rewriting a switched-on constant or polynomial

For $t\\geq a$, a function may be described using the original variable. For example:

$$
f(t)=
\\begin{cases}
0,&t<2,\\\\
t+1,&t\\geq2.
\\end{cases}
$$

Rewrite the second branch in terms of $t-2$:

$$
t+1=(t-2)+3.
$$

Thus:

$$
f(t)=u(t-2)[(t-2)+3].
$$

Its transform is:

$$
e^{-2s}\\left(\\frac1{s^2}+\\frac3s\\right).
$$

This rewriting step is essential: use $g(t-a)$ before applying the theorem.

## 8. Common mistakes

- Multiplying by $e^{as}$ instead of $e^{-as}$.
- Forgetting to replace $t$ by $t-a$ in the delayed function.
- Applying the theorem to $u(t-a)g(t)$ without first rewriting the expression in shifted form.
- Forgetting the unit-step factor in the inverse transform.

## 9. Practice questions

1. Write the piecewise definition of $u(t-4)$.
2. Find $\\mathcal L\\{u(t-1)(t-1)^3\\}$.
3. Find $\\mathcal L^{-1}\\{e^{-2s}/s\\}$.
4. Rewrite the function $f(t)=0$ for $t<3$, and $f(t)=t+2$ for $t\\geq3$, using a unit-step function.

### Answer check

1. It is zero for $t<4$ and one for $t\\geq4$.
2. $6e^{-s}/s^4$.
3. $u(t-2)$.
4. $u(t-3)[(t-3)+5]$.

## 10. Exam-style questions

**2 marks:** Define the unit-step function.

**3 marks:** State the second shifting theorem for Laplace transforms.

**5 marks:** Find the Laplace transform of a piecewise function that switches on at a specified time.

## Quick revision

$$
\\mathcal L\\{u(t-a)g(t-a)\\}=e^{-as}G(s).
$$

For inverse transforms, the factor $e^{-as}$ introduces a delay of $a$ and the original function becomes $g(t-a)$.
