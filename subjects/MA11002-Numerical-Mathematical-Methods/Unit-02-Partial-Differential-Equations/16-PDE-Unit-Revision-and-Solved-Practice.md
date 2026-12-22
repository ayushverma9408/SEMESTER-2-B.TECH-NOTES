# Lesson 16 — PDE Unit Revision and Solved Practice

This lesson consolidates the main methods in Unit II. Use it after studying Lessons 06–15.

## 1. Method-selection map

| PDE structure | First method to consider |
|---|---|
| Arbitrary constants/functions must be eliminated | Formation of a PDE |
| One derivative can be integrated directly | Direct integration |
| $Pp+Qq=R$ | Lagrange's method |
| General first-order nonlinear $F(x,y,z,p,q)=0$ | Charpit's method |
| $F(D,D')z=0$ | Homogeneous operator method |
| $F(D,D')z=f(x,y)$ | CF + PI |
| Second-order PDE classification requested | Discriminant $B^2-AC$ |
| Heat/wave-type PDE with suitable conditions | Separation of variables |

Here $p=z_x$, $q=z_y$, $D=\\partial/\\partial x$ and $D'=\\partial/\\partial y$.

## 2. Formula sheet

### Lagrange's linear PDE

$$Pp+Qq=R$$

Auxiliary equations:

$$\\frac{dx}{P}=\\frac{dy}{Q}=\\frac{dz}{R}.$$

### Charpit's method

For $F(x,y,z,p,q)=0$:

$$\\frac{dx}{F_p}
=\\frac{dy}{F_q}
=\\frac{dz}{pF_p+qF_q}
=\\frac{-dp}{F_x+pF_z}
=\\frac{-dq}{F_y+qF_z}.$$

### Constant-coefficient linear PDE

$$F(D,D')z=f(x,y).$$

For a non-homogeneous equation:

$$z=\\mathrm{CF}+\\mathrm{PI}.$$

For $f=e^{ax+by}$ and $F(a,b)\\ne0$:

$$\\mathrm{PI}=\\frac{e^{ax+by}}{F(a,b)}.$$

### Classification

For principal part:

$$Az_{xx}+2Bz_{xy}+Cz_{yy},$$

use:

$$\\Delta=B^2-AC.$$

- $\Delta<0$: elliptic.
- $\Delta=0$: parabolic.
- $\Delta>0$: hyperbolic.

### Separation of variables

Try:

$$u(x,t)=X(x)T(t).$$

For $u_t=ku_{xx}$:

$$X''+\\lambda X=0,\\qquad T'+k\\lambda T=0.$$

## 3. Solved practice problems

### Problem 1 — Identify the method

Solve the classification question for:

$$z_{xx}-4z_{xy}+3z_{yy}=0.$$

**Solution:** The operator is:

$$D^2-4DD'+3D'^2=(D-D')(D-3D').$$

The factors are distinct. Hence:

$$\\boxed{z=\\phi_1(y+x)+\\phi_2(y+3x).}$$

### Problem 2 — Find a particular integral

Find the PI of:

$$(2D+3D')z=e^{x+2y}.$$

**Solution:** Here $F(D,D')=2D+3D'$.

$$F(1,2)=2(1)+3(2)=8.$$

Since the denominator is nonzero:

$$\\boxed{\\mathrm{PI}=\\frac18e^{x+2y}.}$$

### Problem 3 — Classify a PDE

Classify:

$$3z_{xx}+4z_{xy}+2z_{yy}=0.$$

Compare the mixed term with $2Bz_{xy}$:

$$A=3,\\quad 2B=4\\Rightarrow B=2,\\quad C=2.$$

Then:

$$\\Delta=B^2-AC=2^2-(3)(2)=-2.$$

Therefore the PDE is **elliptic**.

### Problem 4 — Separate a heat equation

Given $u_t=ku_{xx}$, assume $u=XT$.

Then:

$$XT'=kX''T.$$

Divide by $kXT$:

$$\\frac{T'}{kT}=\\frac{X''}{X}=-\\lambda.$$

Thus:

$$X''+\\lambda X=0,\\qquad T'+k\\lambda T=0.$$

## 4. Practice set

Try these without looking at the answer check.

1. Write the auxiliary equations for $Pp+Qq=R$.
2. State the five ratios in Charpit's method.
3. Factor $D^2-9D'^2$.
4. Solve $(D-D')(D-4D')z=0$.
5. Find the PI of $(D+3D')z=e^{2x+y}$.
6. Classify $2z_{xx}+4z_{xy}+5z_{yy}=0$.
7. State the product assumption in separation of variables.
8. For fixed zero endpoints on $0<x<L$, state the positive spatial frequencies for the heat equation.

### Answer check

1. $dx/P=dy/Q=dz/R$.
2. Use the full Charpit system in the formula sheet.
3. $(D-3D')(D+3D')$.
4. $z=\\phi_1(y+x)+\\phi_2(y+4x)$.
5. $F(2,1)=2+3=5$, so PI $=e^{2x+y}/5$.
6. $A=2,B=2,C=5$, so $\\Delta=4-10=-6$: elliptic.
7. $u(x,t)=X(x)T(t)$.
8. $\\mu_n=n\\pi/L$, $n=1,2,3,\\ldots$.

## 5. Frequent exam errors

- Not defining $p,q,D,D'$ before using them.
- Applying Lagrange's method to a nonlinear equation without checking its form.
- Losing a sign in Charpit's auxiliary equations.
- Forgetting the arbitrary functions in the complementary function.
- Using the exponential PI shortcut when its denominator is zero.
- Misreading the mixed-term coefficient during classification.
- Forgetting to apply boundary conditions in separation of variables.

## 6. Unit II self-check

You are ready to move on when you can:

- Form a PDE by eliminating arbitrary constants or functions.
- Integrate simple PDEs directly.
- Solve standard Lagrange equations using auxiliary equations.
- Recognise nonlinear first-order PDEs and write Charpit's system.
- Factor homogeneous constant-coefficient operators.
- Find CF and PI for standard non-homogeneous equations.
- Classify second-order PDEs using the discriminant.
- Separate a standard heat equation and apply fixed-end boundary conditions.

## 7. Suggested revision order

1. Revisit Lessons 06–08 for formation, direct integration and Lagrange.
2. Practise Lessons 09–10 for nonlinear first-order PDEs and Charpit.
3. Revise Lessons 11–13 for constant-coefficient operators.
4. Memorise and practise the classification test in Lesson 14.
5. Work through the separation steps in Lesson 15.
6. Attempt this lesson's practice set under timed conditions.

**End of Unit II — Partial Differential Equations.**
