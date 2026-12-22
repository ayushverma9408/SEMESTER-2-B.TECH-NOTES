# Lesson 01 — Exact First-Order Differential Equations

## 1. What is a first-order differential equation?

A differential equation contains an unknown function and one or more of its derivatives. A first-order equation contains only the first derivative (and possibly the function itself).

A common form is:

$$M(x,y)\\,dx+N(x,y)\\,dy=0.$$

Here $M$ and $N$ are known functions of $x$ and $y$. The goal is to find a relation between $x$ and $y$ that satisfies the equation.

## 2. The intuition behind an exact equation

Recall the total differential of a function $F(x,y)$:

$$dF=\\frac{\\partial F}{\\partial x}dx+\\frac{\\partial F}{\\partial y}dy.$$

If we can identify $M=F_x$ and $N=F_y$, then the given equation becomes:

$$dF=0.$$

A function whose differential is zero is constant along a solution curve. Therefore the solution is:

$$\\boxed{F(x,y)=C}$$

An equation of the form $Mdx+Ndy=0$ is called **exact** when such a potential function $F$ exists.

## 3. Test for exactness

For sufficiently smooth functions on a suitable simply connected region, a standard test is:

$$\\boxed{\\frac{\\partial M}{\\partial y}=\\frac{\\partial N}{\\partial x}}$$

Remember what is held constant:
- When differentiating $M$ with respect to $y$, treat $x$ as constant.
- When differentiating $N$ with respect to $x$, treat $y$ as constant.

## 4. Step-by-step method

Given $Mdx+Ndy=0$:

1. Identify $M(x,y)$ and $N(x,y)$.
2. Calculate $M_y$ and $N_x$.
3. If they are equal, the equation is exact.
4. Integrate $M$ with respect to $x$:
   $$F(x,y)=\\int M(x,y)\\,dx+g(y).$$
   The term $g(y)$ is needed because differentiation with respect to $x$ would make any function of $y$ disappear.
5. Differentiate this expression with respect to $y$ and compare it with $N$ to determine $g(y)$.
6. Write $F(x,y)=C$.

## 5. Fully worked example

Solve:

$$(2xy+3)dx+(x^2+4y)dy=0.$$

**Step 1 — Identify the functions**

$$M=2xy+3,\\qquad N=x^2+4y.$$

**Step 2 — Test exactness**

$$M_y=2x,\\qquad N_x=2x.$$

They are equal, so the equation is exact.

**Step 3 — Integrate $M$ with respect to $x$**

$$F=\\int(2xy+3)dx=x^2y+3x+g(y).$$

**Step 4 — Differentiate with respect to $y$**

$$F_y=x^2+g'(y).$$

But $F_y=N=x^2+4y$. Hence:

$$g'(y)=4y\\quad\\Rightarrow\\quad g(y)=2y^2.$$

**Step 5 — Write the solution**

$$\\boxed{x^2y+3x+2y^2=C}.$$

## 6. A second example: why the extra function matters

Solve:

$$(y+2x)dx+(x+6y)dy=0.$$

We have $M_y=1$ and $N_x=1$, so the equation is exact.

Integrating $M$ with respect to $x$:

$$F=xy+x^2+g(y).$$

Differentiate with respect to $y$:

$$F_y=x+g'(y)=x+6y.$$

Thus $g'(y)=6y$ and $g(y)=3y^2$. The solution is:

$$\\boxed{xy+x^2+3y^2=C}.$$

## 7. Common mistakes

- Integrating $M$ with respect to $x$ but forgetting the additional function $g(y)$.
- Comparing $M_x$ with $N_y$ instead of comparing $M_y$ with $N_x$.
- Treating the constant of integration as an ordinary constant when it may depend on the other variable.
- Forgetting to check exactness before using this method.

## 8. Practice questions

1. Test whether $(3x^2+2y)dx+(2x+4y)dy=0$ is exact.
2. Solve $(2x+y)dx+(x+2y)dy=0$.
3. Test whether $(y^2+1)dx+2xy\,dy=0$ is exact.
4. For an exact equation, explain why the final answer is written as $F(x,y)=C$.

### Answer check

1. Yes: $M_y=2$ and $N_x=2$.
2. $x^2+xy+y^2=C$.
3. Yes: $M_y=2y$ and $N_x=2y$.
4. Because the original equation is $dF=0$, so $F$ remains constant along a solution curve.

## 9. Exam-style questions

**2 marks:** State the condition for exactness of $Mdx+Ndy=0$.

**3 marks:** Explain the role of the function $g(y)$ when integrating $M$ with respect to $x$.

**5 marks:** Solve an exact differential equation, showing the exactness test and every integration step.

## Quick revision

- Form: $Mdx+Ndy=0$.
- Exactness test: $M_y=N_x$.
- Find $F$ by integrating one coefficient and using the other to determine the missing function.
- Final solution: $F(x,y)=C$.
