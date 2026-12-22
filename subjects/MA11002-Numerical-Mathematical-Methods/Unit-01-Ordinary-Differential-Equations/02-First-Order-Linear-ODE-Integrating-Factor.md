# Lesson 02 — First-Order Linear ODEs and Integrating Factors

## 1. Recognising the equation

A first-order linear differential equation can be written as:

$$\\frac{dy}{dx}+P(x)y=Q(x).$$

The unknown is $y$, and its first derivative appears to the first power. The functions $P$ and $Q$ depend only on $x$.

The key idea is to multiply the equation by a carefully chosen function called the **integrating factor (I.F.)** so that the left side becomes the derivative of a product.

## 2. Deriving the integrating factor

Start with:

$$\\frac{dy}{dx}+P(x)y=Q(x).$$

We want the left side, after multiplication by a function $\\mu(x)$, to become:

$$\\frac{d}{dx}[\\mu(x)y].$$

By the product rule:

$$\\frac{d}{dx}(\\mu y)=\\mu\\frac{dy}{dx}+y\\frac{d\\mu}{dx}.$$

This matches $\\mu y'+\\mu Py$ if:

$$\\frac{d\\mu}{dx}=P(x)\\mu.$$

Divide by $\\mu$ and integrate:

$$\\ln|\\mu|=\\int P(x)dx.$$

We may choose:

$$\\boxed{\\mu(x)=e^{\\int P(x)dx}}.$$

Multiplying the original equation by this factor gives:

$$\\frac{d}{dx}(\\mu y)=\\mu Q.$$

Integrating:

$$\\mu y=\\int\\mu Q(x)dx+C.$$

Therefore:

$$\\boxed{y=\\frac{1}{\\mu}\\left(\\int\\mu Q(x)dx+C\\right)}.$$

## 3. Worked example 1

Solve:

$$\\frac{dy}{dx}+2y=e^{-x}.$$

**Step 1:** Compare with $y'+Py=Q$. Thus $P=2$ and $Q=e^{-x}$.

**Step 2:** Find the integrating factor:

$$\\mu=e^{\\int2dx}=e^{2x}.$$

**Step 3:** Multiply the equation by $e^{2x}$:

$$e^{2x}y'+2e^{2x}y=e^x.$$

The left side is the derivative of $e^{2x}y$:

$$\\frac{d}{dx}(e^{2x}y)=e^x.$$

**Step 4:** Integrate:

$$e^{2x}y=e^x+C.$$

Hence:

$$\\boxed{y=e^{-x}+Ce^{-2x}}.$$

## 4. Worked example 2

Solve:

$$x\\frac{dy}{dx}+y=x^2,\\qquad x>0.$$

First divide by $x$:

$$y'+\\frac1x y=x.$$

Here $P=1/x$ and $Q=x$. The integrating factor is:

$$\\mu=e^{\\int(1/x)dx}=e^{\\ln x}=x$$

because the question specifies $x>0$.

Multiply through by $x$:

$$xy'+y=x^2.$$

Recognise the product derivative:

$$\\frac{d}{dx}(xy)=x^2.$$

Integrate:

$$xy=\\frac{x^3}{3}+C.$$

Therefore:

$$\\boxed{y=\\frac{x^2}{3}+\\frac Cx}.$$

## 5. Initial conditions

If a value such as $y(0)=2$ is supplied, substitute it into the general solution to determine $C$.

For example, from $y=e^{-x}+Ce^{-2x}$ and $y(0)=2$:

$$2=1+C\\quad\\Rightarrow\\quad C=1.$$

The particular solution is $y=e^{-x}+e^{-2x}$.

## 6. Common mistakes

- Forgetting to divide by the coefficient of $dy/dx$ before identifying $P(x)$.
- Using $e^{\\int Qdx}$ instead of $e^{\\int Pdx}$.
- Losing the constant $C$ during integration.
- Forgetting to divide by the integrating factor at the end.
- Applying this formula to a nonlinear equation without first checking its form.

## 7. Practice questions

1. Find the integrating factor of $y'+3y=6$.
2. Solve $y'+y=1$.
3. Solve $y'-\\frac{2}{x}y=x^2$, for $x>0$.
4. Solve $y'+2y=0$ with $y(0)=4$.

### Answer check

1. $e^{3x}$.
2. $y=1+Ce^{-x}$.
3. I.F. $=x^{-2}$; solution $y=x^3/2+Cx^2$.
4. $y=4e^{-2x}$.

## 8. Exam-style questions

**2 marks:** Write the integrating factor for $y'+P(x)y=Q(x)$.

**3 marks:** Derive the product-derivative form obtained after multiplying by the integrating factor.

**5 marks:** Solve a first-order linear ODE with a given initial condition, showing the integrating factor and integration.

## Quick revision

1. Put the equation in $y'+Py=Q$ form.
2. Compute $\\mu=e^{\\int Pdx}$.
3. Use $(\\mu y)'=\\mu Q$.
4. Integrate and solve for $y$.
5. Apply the initial condition if supplied.
