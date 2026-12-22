# Lesson 24 — Solving Initial-Value ODEs Using Laplace Transforms

## 1. Why use Laplace transforms for ODEs?

An initial-value problem gives a differential equation together with values such as $y(0)$ and $y'(0)$.

The Laplace transform converts derivatives into expressions involving $s$ and the initial values. We can then solve an algebraic equation for $Y(s)$ and take its inverse transform.

Let:

$$
\\mathcal L\\{y(t)\\}=Y(s).
$$

Important derivative formulas are:

$$
\\mathcal L\\{y'(t)\\}=sY(s)-y(0),
$$

$$
\\mathcal L\\{y''(t)\\}
=s^2Y(s)-sy(0)-y'(0).
$$

## 2. Standard solving procedure

For a linear ODE with initial conditions:

1. Take the Laplace transform of both sides.
2. Replace each derivative using the derivative formulas.
3. Substitute the given initial values.
4. Collect all terms containing $Y(s)$.
5. Solve for $Y(s)$.
6. Use partial fractions or standard transform pairs.
7. Take the inverse Laplace transform to obtain $y(t)$.

## 3. Worked example 1 — First-order ODE

Solve:

$$
y'+2y=0,\\qquad y(0)=3.
$$

Take the Laplace transform:

$$
sY(s)-3+2Y(s)=0.
$$

Collect $Y(s)$:

$$
(s+2)Y(s)=3.
$$

Therefore:

$$
Y(s)=\\frac3{s+2}.
$$

Taking the inverse transform:

$$
\\boxed{y(t)=3e^{-2t}.}
$$

The initial condition is satisfied because $y(0)=3$.

## 4. Worked example 2 — Second-order ODE

Solve:

$$
y''+3y'+2y=0,
$$

with:

$$
y(0)=1,\\qquad y'(0)=0.
$$

Take the Laplace transform term by term:

$$
[s^2Y-s(1)-0]+3[sY-1]+2Y=0.
$$

Simplify:

$$
(s^2+3s+2)Y-s-3=0.
$$

Hence:

$$
Y(s)=\\frac{s+3}{s^2+3s+2}.
$$

Factor the denominator:

$$
Y(s)=\\frac{s+3}{(s+1)(s+2)}.
$$

Use partial fractions:

$$
\\frac{s+3}{(s+1)(s+2)}
=\\frac{A}{s+1}+\\frac{B}{s+2}.
$$

Then:

$$
s+3=A(s+2)+B(s+1).
$$

Putting $s=-1$ gives $A=2$. Putting $s=-2$ gives $B=-1$.

Therefore:

$$
Y(s)=\\frac2{s+1}-\\frac1{s+2}.
$$

Take the inverse transform:

$$
\\boxed{y(t)=2e^{-t}-e^{-2t}.}
$$

Check the initial conditions:

$$
y(0)=2-1=1,
$$

$$
y'(t)=-2e^{-t}+2e^{-2t}
\\quad\\Rightarrow\\quad y'(0)=0.
$$

Both conditions are satisfied.

## 5. Worked example 3 — Nonzero forcing function

Solve:

$$
y'+y=1,\\qquad y(0)=0.
$$

Take the transform:

$$
sY(s)+Y(s)=\\frac1s.
$$

Thus:

$$
Y(s)=\\frac1{s(s+1)}.
$$

Partial fractions give:

$$
Y(s)=\\frac1s-\\frac1{s+1}.
$$

Therefore:

$$
\\boxed{y(t)=1-e^{-t}.}
$$

Check: $y(0)=0$ and $y'+y=e^{-t}+1-e^{-t}=1$.

## 6. Why initial conditions are useful here

In the derivative transform formulas, the initial values appear directly:

$$
\\mathcal L\\{y'\\}=sY-y(0),
$$

$$
\\mathcal L\\{y''\\}=s^2Y-sy(0)-y'(0).
$$

This is why Laplace transforms are particularly convenient for initial-value problems: we do not need to find arbitrary constants first and apply initial conditions only at the end.

## 7. Common mistakes

- Forgetting to subtract $y(0)$ in the transform of $y'$.
- Forgetting the $-sy(0)-y'(0)$ terms in the transform of $y''$.
- Substituting an initial value with the wrong sign.
- Making an error in partial fractions.
- Not checking the final answer against the initial conditions.

## 8. Practice questions

Solve using Laplace transforms.

1. $y'+y=0$, $y(0)=2$.
2. $y'+3y=0$, $y(0)=1$.
3. $y'+2y=2$, $y(0)=0$.
4. State the Laplace transform of $y''$ in terms of $Y(s)$, $y(0)$ and $y'(0)$.

### Answer check

1. $y(t)=2e^{-t}$.
2. $y(t)=e^{-3t}$.
3. $y(t)=1-e^{-2t}$.
4. $s^2Y(s)-sy(0)-y'(0)$.

## 9. Exam-style questions

**2 marks:** Write the Laplace transform of the first and second derivatives of $y(t)$.

**3 marks:** Solve a first-order initial-value ODE using Laplace transforms.

**5 marks:** Solve a second-order linear initial-value ODE using Laplace transforms and partial fractions.

## Quick revision

For $Y(s)=\\mathcal L\\{y(t)\\}$:

$$
\\mathcal L\\{y'\\}=sY-y(0),
$$

$$
\\mathcal L\\{y''\\}=s^2Y-sy(0)-y'(0).
$$

Transform, substitute initial values, solve for $Y(s)$, then take the inverse transform.
