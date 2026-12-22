# Lesson 06 — Formation of Partial Differential Equations

## 1. What is a partial differential equation?

A partial differential equation (PDE) contains partial derivatives of an unknown function of two or more independent variables.

For example, if $z$ depends on $x$ and $y$, we write:

$$p=\\frac{\\partial z}{\\partial x},\\qquad q=\\frac{\\partial z}{\\partial y}.$$

A PDE may relate $z,p,q$ and higher partial derivatives.

**Formation of a PDE** means starting with a relation containing arbitrary constants or arbitrary functions and eliminating them by differentiation.

## 2. Why eliminate arbitrary constants?

Consider a family of surfaces:

$$z=ax+by,$$

where $a$ and $b$ are arbitrary constants.

Differentiate partially:

$$p=a,\\qquad q=b.$$

Substitute these into the original relation:

$$\\boxed{z=px+qy}.$$

The arbitrary constants have disappeared. The result is a PDE.

## 3. Example with two arbitrary constants

Form a PDE from:

$$z=(x+a)(y+b).$$

Differentiate with respect to $x$:

$$p=y+b.$$

Differentiate with respect to $y$:

$$q=x+a.$$

Thus:

$$y+b=p,\\qquad x+a=q.$$

The original equation becomes:

$$z=(x+a)(y+b)=qp.$$

Therefore:

$$\\boxed{z=pq}.$$

This is the required first-order PDE.

## 4. Formation by eliminating an arbitrary function

Suppose a relation contains an arbitrary function $\\phi$:

$$z=\\phi(x+y).$$

Differentiate with respect to $x$:

$$p=\\phi'(x+y).$$

Differentiate with respect to $y$:

$$q=\\phi'(x+y).$$

Eliminate the arbitrary function and its derivative:

$$\\boxed{p-q=0}.$$

The key observation is that both partial derivatives are equal.

## 5. Another arbitrary-function example

Given:

$$z=\\phi(x^2+y^2),$$

differentiate:

$$p=2x\\phi'(x^2+y^2),\\qquad
q=2y\\phi'(x^2+y^2).$$

Eliminate $\\phi'$ by cross-multiplication:

$$\\boxed{yp-xq=0}.$$

## 6. General procedure

### If arbitrary constants are present

1. Count the arbitrary constants.
2. Differentiate partially with respect to independent variables.
3. Obtain enough equations to eliminate the constants.
4. Substitute into the original relation if required.
5. Write the resulting PDE using partial-derivative notation.

### If an arbitrary function is present

1. Differentiate with respect to the independent variables.
2. Express the derivatives using the same unknown function or its derivative.
3. Eliminate the arbitrary function and its derivatives.
4. Simplify the resulting relation.

## 7. Common mistakes

- Differentiating with respect to $x$ while treating $y$ as a variable instead of a constant.
- Forgetting that $a,b$ are constants.
- Eliminating the arbitrary function incorrectly.
- Stopping before all arbitrary constants or functions have been removed.
- Confusing $p$ and $q$: $p=z_x$, while $q=z_y$.

## 8. Practice questions

Form a PDE by eliminating the arbitrary constants or function:

1. $z=ax+by+c$.
2. $z=(x+a)^2+y^2$.
3. $z=\\phi(x-y)$.
4. $z=\\phi(xy)$.

### Answer check

1. Since $p=a$, $q=b$, and $z=ax+by+c$, differentiating twice gives $z_{xx}=0$ and $z_{yy}=0$; one valid PDE consequence is $z_{xx}=0$ and $z_{yy}=0$. The full family with three arbitrary constants requires two independent differentiations to eliminate $a,b$ and a remaining relation involving $c$ cannot be removed by first derivatives alone; a second-order relation is needed.
2. $p=2(x+a)$, so $a=p/2-x$. Also $q=2y$. Eliminate $a$: $z=p^2/4+y^2$.
3. $p=\\phi'(x-y)$ and $q=-\\phi'(x-y)$, so $p+q=0$.
4. $p=y\\phi'(xy)$ and $q=x\\phi'(xy)$, so $xp-yq=0$.

## 9. Exam-style questions

**2 marks:** Define the formation of a PDE.

**3 marks:** Form a PDE by eliminating the arbitrary function from $z=\\phi(x+y)$.

**5 marks:** Form a PDE from a family containing two arbitrary constants. Show all differentiations and elimination steps.

## Quick revision

- Formation means eliminating arbitrary constants/functions.
- Use $p=z_x$ and $q=z_y$.
- Differentiate partially, then eliminate.
- Verify that no arbitrary parameter remains in the final PDE.
