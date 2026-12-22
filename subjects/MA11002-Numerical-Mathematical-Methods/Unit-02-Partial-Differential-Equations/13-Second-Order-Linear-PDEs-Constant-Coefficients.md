# Lesson 13 — Second-Order Linear PDEs with Constant Coefficients

## 1. General second-order PDE

For an unknown function $z=z(x,y)$, the most general linear second-order PDE with constant coefficients is:

$$az_{xx}+2bz_{xy}+cz_{yy}+dz_x+ez_y+fz=g(x,y),$$

where $a,b,c,d,e,f$ are constants.

The terms have these meanings:

- $z_x$ and $z_y$: first partial derivatives.
- $z_{xx}$ and $z_{yy}$: second partial derivatives in the same variable.
- $z_{xy}$: mixed second partial derivative.
- $g(x,y)$: the given right-hand side.

If $g(x,y)=0$, the equation is homogeneous. Otherwise, it is non-homogeneous.

## 2. Operator form

Use:

$$D=\\frac{\\partial}{\\partial x},\\qquad
D'=\\frac{\\partial}{\\partial y}.$$

Then:

$$z_{xx}=D^2z,\\quad z_{xy}=DD'z,\\quad z_{yy}=D'^2z.$$

So the PDE becomes:

$$\\boxed{F(D,D')z=g(x,y)}.$$

For example:

$$z_{xx}-4z_{xy}+3z_{yy}=0$$

can be written as:

$$(D^2-4DD'+3D'^2)z=0.$$

Factor the operator:

$$(D-D')(D-3D')z=0.$$

Using the distinct-factor rule from Lesson 11:

$$\\boxed{z=\\phi_1(y+x)+\\phi_2(y+3x).}$$

## 3. How to solve a constant-coefficient equation

A useful standard procedure is:

1. Convert the PDE into operator form.
2. Separate the highest-order part from lower-order terms if classification is required.
3. Factor the operator polynomial whenever possible.
4. For a homogeneous equation, find the complementary function.
5. For a non-homogeneous equation, add a particular integral.
6. Substitute the result into the original PDE to verify it.

## 4. Worked example

Solve:

$$(D^2-5DD'+6D'^2)z=0.$$

Factor:

$$D^2-5DD'+6D'^2=(D-2D')(D-3D').$$

The two factors are distinct. The corresponding arbitrary-function terms are:

- From $D-2D'$: $\phi_1(y+2x)$.
- From $D-3D'$: $\phi_2(y+3x)$.

Therefore:

$$\\boxed{z=\\phi_1(y+2x)+\\phi_2(y+3x).}$$

## 5. What if the operator does not factor easily?

For a second-order operator:

$$aD^2+2bDD'+cD'^2,$$

try a factorisation into two first-order factors. Algebraically, this is related to factoring:

$$am^2+2bmn+cn^2.$$

If the factors are repeated, use the repeated-factor rule. If the equation is non-homogeneous, the particular integral must also be found.

## 6. Common mistakes

- Omitting the factor $2$ in the mixed derivative term when matching the standard form.
- Treating $DD'$ as $D+D'$; it represents a mixed second derivative.
- Forgetting to add the particular integral in a non-homogeneous equation.
- Writing the wrong sign in the arbitrary-function argument.
- Assuming every quadratic operator has two distinct real linear factors.

## 7. Practice questions

1. Write $z_{xx}+6z_{xy}+8z_{yy}=0$ in operator form.
2. Factor $D^2-7DD'+12D'^2$.
3. Solve $(D-2D')(D-4D')z=0$.
4. State the difference between homogeneous and non-homogeneous linear PDEs.

### Answer check

1. $(D^2+6DD'+8D'^2)z=0$.
2. $(D-3D')(D-4D')$.
3. $z=\\phi_1(y+2x)+\\phi_2(y+4x)$.
4. The right-hand side is zero in a homogeneous equation and is a nonzero given function in a non-homogeneous equation.

## Exam-style questions

**2 marks:** Write the general linear second-order PDE with constant coefficients.

**3 marks:** Explain how operator notation converts a PDE into an algebraic factorisation problem.

**5 marks:** Solve a homogeneous second-order PDE by factorising its operator.

## Quick revision

$$az_{xx}+2bz_{xy}+cz_{yy}+dz_x+ez_y+fz=g(x,y)$$

$$F(D,D')z=g(x,y)$$

Remember: $D^2$ means two derivatives with respect to $x$; $DD'$ means one derivative with respect to each variable; $D'^2$ means two derivatives with respect to $y$.
