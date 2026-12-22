# Lesson 09 — First-Order Nonlinear Partial Differential Equations

## 1. Recognising a first-order PDE

For an unknown function $z=z(x,y)$, use the short forms:

$$p=\\frac{\\partial z}{\\partial x},\\qquad q=\\frac{\\partial z}{\\partial y}.$$

A general first-order PDE can be written as:

$$F(x,y,z,p,q)=0.$$

It is called nonlinear when the equation is nonlinear in $p$, $q$, or the dependent variable and its derivatives. For example, $p^2+q^2=1$ and $pq=z$ are nonlinear first-order PDEs.

This lesson introduces the main forms and the idea of a **complete integral**. Charpit's method for constructing solutions is covered in the next lesson.

## 2. Complete integral

A complete integral is a solution containing two independent arbitrary constants, usually written $a$ and $b$:

$$z=\\Phi(x,y,a,b).$$

The constants are independent parameters. A complete integral is useful because different choices of $a,b$ give a family of solution surfaces.

A **singular solution**, when it exists, may be obtained as the envelope of the complete integral by eliminating $a,b$ from:

$$\\frac{\\partial z}{\\partial a}=0,\\qquad
\\frac{\\partial z}{\\partial b}=0,$$

together with the complete integral itself.

## 3. A useful nonlinear form: Clairaut-type PDE

A first-order PDE of the form

$$z=px+qy+f(p,q)$$

is a two-variable version of Clairaut's equation.

To obtain its complete integral, take $p=a$ and $q=b$ as constants. Then:

$$\\boxed{z=ax+by+f(a,b)}.$$

This is a two-parameter family of solutions.

### Worked example

Solve:

$$z=px+qy+p^2+q^2.$$

Put $p=a$ and $q=b$, where $a,b$ are constants. The complete integral is:

$$\\boxed{z=ax+by+a^2+b^2}.$$

To find the singular solution, differentiate with respect to the parameters:

$$\\frac{\\partial z}{\\partial a}=x+2a=0
\\quad\\Rightarrow\\quad a=-\\frac{x}{2},$$

$$\\frac{\\partial z}{\\partial b}=y+2b=0
\\quad\\Rightarrow\\quad b=-\\frac{y}{2}.$$

Substitute these values into the complete integral:

$$z=-\\frac{x^2}{2}-\\frac{y^2}{2}
+\\frac{x^2}{4}+\\frac{y^2}{4}.$$

Therefore the singular solution is:

$$\\boxed{z=-\\frac{x^2+y^2}{4}}.$$

## 4. Another common form

Consider:

$$p^2+q^2=1.$$

This is a first-order nonlinear PDE. Since it contains no explicit $x,y,z$, try constant values $p=a$ and $q=b$, subject to:

$$a^2+b^2=1.$$

Integrating $z_x=a$ and $z_y=b$ gives:

$$\\boxed{z=ax+by+c,\\qquad a^2+b^2=1.}$$

This gives a family of planes satisfying the PDE. The condition on $a,b$ means the two parameters are not fully independent; the example illustrates how the derivative relation constrains possible solutions.

## 5. How to choose a method

- If the PDE is $Pp+Qq=R$, it is Lagrange's linear PDE (Lesson 08).
- If it is $z=px+qy+f(p,q)$, try the Clairaut-type complete integral.
- For a general nonlinear first-order equation $F(x,y,z,p,q)=0$, Charpit's method is a systematic option.
- Always substitute a proposed solution back into the original PDE.

## 6. Common mistakes

- Calling every first-order PDE nonlinear.
- Treating $p$ and $q$ as constants without checking that the PDE has a form that permits this trial.
- Confusing a complete integral with a singular solution.
- Forgetting that a singular solution is obtained by an envelope condition, not by choosing arbitrary values of the constants.

## 7. Practice questions

1. Write the general form of a first-order PDE using $F$.
2. Is $p+q=z$ linear or nonlinear in the derivatives?
3. Is $p^2+q^2=1$ linear or nonlinear?
4. Find the complete integral of $z=px+qy+3p^2+q^2$ using $p=a$, $q=b$.
5. State the envelope conditions used to seek a singular solution.

### Answer check

1. $F(x,y,z,p,q)=0$.
2. Linear.
3. Nonlinear.
4. $z=ax+by+3a^2+b^2$.
5. Differentiate the complete integral with respect to each parameter and set both derivatives to zero.

## 8. Exam-style questions

**2 marks:** Define a complete integral of a first-order PDE.

**3 marks:** Distinguish between a complete integral and a singular solution.

**5 marks:** Find the complete integral and singular solution of a Clairaut-type PDE.

## Quick revision

- $p=z_x$ and $q=z_y$.
- General first-order PDE: $F(x,y,z,p,q)=0$.
- Clairaut type: $z=px+qy+f(p,q)$.
- Complete integral: $z=ax+by+f(a,b)$.
- Singular solution: use the envelope conditions in $a$ and $b$.
