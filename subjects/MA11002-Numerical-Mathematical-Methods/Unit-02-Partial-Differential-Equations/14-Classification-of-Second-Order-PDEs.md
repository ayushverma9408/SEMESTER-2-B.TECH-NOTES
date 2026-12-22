# Lesson 14 — Classification of Second-Order PDEs

## 1. Why classify a second-order PDE?

Second-order PDEs describe different kinds of mathematical behaviour. Classification helps us identify the type of equation before solving it.

Consider the principal (highest-order) part:

$$Az_{xx}+2Bz_{xy}+Cz_{yy}.$$

For classification, focus on the coefficients $A,B,C$. Lower-order terms such as $z_x$, $z_y$ and $z$ do not affect this test.

## 2. The discriminant test

Calculate:

$$\\boxed{\\Delta=B^2-AC.}$$

Then classify the PDE at the point being considered:

| Condition | Type |
|---|---|
| $B^2-AC<0$ | Elliptic |
| $B^2-AC=0$ | Parabolic |
| $B^2-AC>0$ | Hyperbolic |

This convention uses the mixed term as $2Bz_{xy}$. If a question writes the mixed term as $Bz_{xy}$ instead, first rewrite it as $2(B/2)z_{xy}$ before applying the formula.

## 3. Example 1 — Laplace equation

Consider:

$$z_{xx}+z_{yy}=0.$$

Compare with $Az_{xx}+2Bz_{xy}+Cz_{yy}=0$:

$$A=1,\\quad B=0,\\quad C=1.$$

Therefore:

$$\\Delta=0^2-(1)(1)=-1<0.$$

So the equation is **elliptic**.

## 4. Example 2 — Heat equation

Consider the one-dimensional heat equation:

$$u_t-k u_{xx}=0,$$

where $k>0$ is a constant.

Use independent variables $x,t$ and compare the second-order part with:

$$Au_{xx}+2Bu_{xt}+Cu_{tt}.$$

The coefficients are $A=-k$, $B=0$, $C=0$. Hence:

$$\\Delta=0-(-k)(0)=0.$$

So the heat equation is **parabolic**.

## 5. Example 3 — Wave equation

Consider:

$$u_{tt}-c^2u_{xx}=0,$$

where $c>0$ is the wave speed.

With variables $x,t$, the coefficients are:

$$A=-c^2,\\quad B=0,\\quad C=1.$$

Thus:

$$\\Delta=0-(-c^2)(1)=c^2>0.$$

So the wave equation is **hyperbolic**.

## 6. Quick memory aid

- **Elliptic:** $\Delta<0$; example: Laplace equation.
- **Parabolic:** $\Delta=0$; example: heat equation.
- **Hyperbolic:** $\Delta>0$; example: wave equation.

The examples above are standard constant-coefficient equations. For variable coefficients, the classification can depend on the point $(x,y)$.

## 7. Common mistakes

- Using $B^2-4AC$ when the PDE is written with the mixed term $2Bz_{xy}$.
- Ignoring the sign of a coefficient, especially in the wave equation.
- Including lower-order terms in the discriminant.
- Calling an equation elliptic just because it contains second derivatives in two variables.

## 8. Practice questions

Classify each equation.

1. $z_{xx}+z_{yy}=0$.
2. $z_{xx}-z_{yy}=0$.
3. $z_{xx}+2z_{xy}+z_{yy}=0$.
4. $4z_{xx}+4z_{xy}+z_{yy}=0$.

### Answer check

1. $A=1,B=0,C=1$, so $\Delta=-1$: elliptic.
2. $A=1,B=0,C=-1$, so $\Delta=1$: hyperbolic.
3. $A=1,B=1,C=1$, so $\Delta=0$: parabolic.
4. $A=4,B=2,C=1$, so $\Delta=4-4=0$: parabolic.

## 9. Exam-style questions

**2 marks:** State the discriminant test for classifying a second-order PDE.

**3 marks:** Classify the Laplace, heat and wave equations, showing the coefficients.

**5 marks:** Classify a given second-order PDE and explain the convention used for the mixed derivative term.

## Quick revision

For:

$$Az_{xx}+2Bz_{xy}+Cz_{yy}+\\text{lower-order terms}=0,$$

calculate:

$$\\Delta=B^2-AC.$$

Negative: elliptic. Zero: parabolic. Positive: hyperbolic.
