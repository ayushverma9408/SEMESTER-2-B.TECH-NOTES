# Lesson 08 — Lagrange's Linear Partial Differential Equation

## 1. Recognising the form

Lagrange's first-order linear PDE has the form:

$$P(x,y,z)p+Q(x,y,z)q=R(x,y,z),$$

where:

$$p=\\frac{\\partial z}{\\partial x},\\qquad
q=\\frac{\\partial z}{\\partial y}.$$

The standard method converts this PDE into a set of ordinary differential equations called the **auxiliary equations** or **characteristic equations**.

## 2. Auxiliary equations

Write:

$$\\boxed{\\frac{dx}{P}=\\frac{dy}{Q}=\\frac{dz}{R}}.$$

We seek two independent relations (first integrals) from these equations:

$$u(x,y,z)=C_1,\\qquad v(x,y,z)=C_2.$$

The general solution is then:

$$\\boxed{\\Phi(u,v)=0},$$

where $\\Phi$ is an arbitrary function.

## 3. Worked example 1

Solve:

$$xp+yq=z.$$

Identify $P=x$, $Q=y$, and $R=z$. The auxiliary equations are:

$$\\frac{dx}{x}=\\frac{dy}{y}=\\frac{dz}{z}.$$

Compare the first two:

$$\\frac{dx}{x}=\\frac{dy}{y}.$$

Integrating:

$$\\ln|x|=\\ln|y|+C
\\quad\\Rightarrow\\quad\\frac yx=C_1.$$

Now compare the first and third:

$$\\frac{dx}{x}=\\frac{dz}{z}.$$

Integrating:

$$\\ln|x|=\\ln|z|+C
\\quad\\Rightarrow\\quad\\frac zx=C_2.$$

The two independent first integrals are $y/x$ and $z/x$. Hence:

$$\\Phi\\left(\\frac yx,\\frac zx\\right)=0.$$

Equivalently, absorb the relation into an arbitrary function:

$$\\boxed{z=x\\,\\phi\\left(\\frac yx\\right)}.$$

This is the complete integral family on a region where $x\\ne0$.

## 4. Worked example 2

Solve:

$$p+q=0.$$

The auxiliary equations are:

$$\\frac{dx}{1}=\\frac{dy}{1}=\\frac{dz}{0}.$$

From $dx=dy$:

$$y-x=C_1.$$

Since $dz/0$ means $dz=0$ along a characteristic, $z=C_2$.

Therefore:

$$\\Phi(y-x,z)=0,$$

or:

$$\\boxed{z=\\phi(y-x)}.$$

## 5. How to find useful first integrals

Sometimes directly integrating pairs is not convenient. A useful technique is to choose multipliers $l,m,n$ so that:

$$lP+mQ+nR=0.$$

Then along a characteristic:

$$l\\,dx+m\\,dy+n\\,dz=0.$$

If this expression is an exact differential, integrate it to obtain a first integral. Find a second independent integral using another suitable multiplier combination or by comparing two auxiliary ratios.

Do not choose multipliers randomly: the goal is to create a simple integrable expression.

## 6. Verification

For the solution $z=x\\phi(y/x)$, let $u=y/x$. Then:

$$p=\\phi(u)-u\\phi'(u),\\qquad q=\\phi'(u).$$

Therefore:

$$xp+yq=x[\\phi-u\\phi']+y\\phi'.$$

Since $u=y/x$, the terms involving $\\phi'$ cancel and the result is $x\\phi(u)=z$. The solution satisfies the PDE.

## 7. Common mistakes

- Forgetting that $p$ and $q$ are partial derivatives of $z$.
- Writing the auxiliary equations in the wrong order or assigning the wrong coefficient.
- Finding only one first integral instead of two independent ones.
- Treating $dz/0$ as division by zero; it means $dz=0$ along the characteristic.
- Giving only a special solution instead of the arbitrary-function general solution.

## 8. Practice questions

1. Write the auxiliary equations for $2p+3q=6$.
2. Solve $p-q=0$.
3. Solve $xp-yq=0$.
4. State what is meant by two independent first integrals.

### Answer check

1. $dx/2=dy/3=dz/6$.
2. $z=\\phi(x+y)$.
3. Auxiliary equations: $dx/x=dy/(-y)=dz/0$. One obtains $xy=C_1$ and $z=C_2$, so $z=\\phi(xy)$.
4. They are two functionally independent relations that remain constant along the characteristic curves.

## 9. Exam-style questions

**2 marks:** State the standard form of Lagrange's linear PDE.

**3 marks:** Write the auxiliary equations and explain their role.

**5 marks:** Solve a first-order linear PDE using two independent first integrals.

## Quick revision

- PDE: $Pp+Qq=R$.
- Auxiliary equations: $dx/P=dy/Q=dz/R$.
- Find two independent first integrals.
- Combine them as an arbitrary relation $\\Phi(u,v)=0$.
