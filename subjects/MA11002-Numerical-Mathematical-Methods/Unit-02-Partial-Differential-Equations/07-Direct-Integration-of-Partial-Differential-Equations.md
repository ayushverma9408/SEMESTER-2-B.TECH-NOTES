# Lesson 07 — Direct Integration of Partial Differential Equations

## 1. The basic idea

Direct integration is the simplest way to solve certain PDEs. If a partial derivative is given explicitly, integrate with respect to that variable while treating the other independent variable as constant.

For a function $z=z(x,y)$, write:

$$p=\\frac{\\partial z}{\\partial x},\\qquad q=\\frac{\\partial z}{\\partial y}.$$

Remember: when integrating with respect to $x$, the constant of integration may be a function of $y$.

## 2. Case A — The equation gives $p$

Suppose:

$$\\frac{\\partial z}{\\partial x}=2x+y.$$

Integrate with respect to $x$, treating $y$ as constant:

$$z=\\int(2x+y)\\,dx.$$

Therefore:

$$\\boxed{z=x^2+xy+\\phi(y)}.$$

Why $\\phi(y)$ rather than just $C$? Because any function depending only on $y$ has zero partial derivative with respect to $x$.

## 3. Case B — The equation gives $q$

Suppose:

$$\\frac{\\partial z}{\\partial y}=x+3y^2.$$

Integrate with respect to $y$, treating $x$ as constant:

$$\\boxed{z=xy+y^3+\\psi(x)}.$$

Here $\\psi(x)$ is an arbitrary function of $x$.

## 4. Case C — Both partial derivatives are given

Suppose:

$$p=2x+y,\\qquad q=x+4y.$$

Integrate the first equation with respect to $x$:

$$z=x^2+xy+\\phi(y).$$

Differentiate this expression with respect to $y$:

$$q=x+\\phi'(y).$$

Compare with the given $q=x+4y$:

$$\\phi'(y)=4y\\quad\\Rightarrow\\quad\\phi(y)=2y^2+C.$$

Thus:

$$\\boxed{z=x^2+xy+2y^2+C}.$$

The two prescribed partial derivatives are compatible because the mixed partial derivatives agree:

$$\\frac{\\partial p}{\\partial y}=1
=\\frac{\\partial q}{\\partial x}.$$

## 5. Case D — A relation involving only $p$ and $q$

Consider:

$$p+q=0.$$

This means:

$$z_x+z_y=0.$$

A suitable solution family is:

$$\\boxed{z=\\phi(y-x)}.$$

Check it: if $z=\\phi(y-x)$, then $p=-\\phi'(y-x)$ and $q=\\phi'(y-x)$, so $p+q=0$.

This example also connects to the characteristic method for first-order PDEs. It is not obtained by integrating with respect to just one variable.

## 6. The compatibility check

If both $p$ and $q$ are specified, a sufficiently smooth solution must satisfy:

$$\\boxed{\\frac{\\partial p}{\\partial y}
=\\frac{\\partial q}{\\partial x}}.$$

If these expressions differ, there is no function $z(x,y)$ having both specified partial derivatives on the region.

## 7. Common mistakes

- Writing an ordinary constant instead of an arbitrary function after a single partial integration.
- Integrating $y$ as though it changed when integrating with respect to $x$.
- Forgetting to differentiate the partially integrated expression to use the second condition.
- Ignoring the compatibility condition when both $p$ and $q$ are specified.

## 8. Practice questions

1. Solve $z_x=3x^2+2y$.
2. Solve $z_y=2x+6y$.
3. Given $p=2x+3y$ and $q=3x+4y$, find $z$.
4. Check whether $p=2x+y$ and $q=x+2y$ are compatible.

### Answer check

1. $z=x^3+2xy+\\phi(y)$.
2. $z=2xy+3y^2+\\psi(x)$.
3. $z=x^2+3xy+2y^2+C$.
4. Yes: $p_y=1$ and $q_x=1$.

## 9. Exam-style questions

**2 marks:** Why does integration of $z_x=f(x,y)$ introduce an arbitrary function of $y$?

**3 marks:** Solve a PDE by integrating with respect to one independent variable.

**5 marks:** Given both $z_x$ and $z_y$, find $z$ and verify compatibility.

## Quick revision

- Integrate $p$ with respect to $x$ and add $\\phi(y)$.
- Integrate $q$ with respect to $y$ and add $\\psi(x)$.
- If both are given, use the second condition to determine the arbitrary function.
- Check $p_y=q_x$ for compatible smooth data.
