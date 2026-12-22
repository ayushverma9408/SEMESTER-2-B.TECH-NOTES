# Lesson 15 — Separation of Variables for PDEs

## 1. The central idea

Separation of variables is a method for solving certain PDEs by assuming that the solution can be written as a product of functions, each depending on only one independent variable.

For two variables $x$ and $t$, try:

$$u(x,t)=X(x)T(t).$$

Here $X$ depends only on $x$, and $T$ depends only on $t$.

This assumption converts one PDE into separate ordinary differential equations.

## 2. Worked example — One-dimensional heat equation

Consider:

$$u_t=k u_{xx},\\qquad k>0.$$

Assume:

$$u(x,t)=X(x)T(t).$$

Calculate the derivatives:

$$u_t=XT',\\qquad u_{xx}=X''T.$$

Substitute into the PDE:

$$XT'=kX''T.$$

Divide by $kXT$ (for a nonzero separated solution):

$$\\frac{T'}{kT}=\\frac{X''}{X}.$$

The left side depends only on $t$, while the right side depends only on $x$. They must therefore equal a constant. Choose the separation constant as $-\\lambda$:

$$\\frac{T'}{kT}=\\frac{X''}{X}=-\\lambda.$$

This gives two ODEs:

$$\\boxed{X''+\\lambda X=0}$$

and

$$\\boxed{T'+k\\lambda T=0.}$$

## 3. Solve the two ODEs

For $\lambda>0$, write $\lambda=\mu^2$. Then:

$$X''+\\mu^2X=0.$$

Its general solution is:

$$X(x)=A\\cos(\\mu x)+B\\sin(\\mu x).$$

The time equation is:

$$T'+k\\mu^2T=0,$$

so:

$$T(t)=Ce^{-k\\mu^2t}.$$

Combining the factors:

$$u(x,t)=\\left[A\\cos(\\mu x)+B\\sin(\\mu x)\\right]Ce^{-k\\mu^2t}.$$

Constants can be absorbed into the spatial coefficients. Boundary and initial conditions determine which values of $\mu$ and which coefficients are allowed.

## 4. What boundary conditions do

Suppose a rod has fixed zero temperature at both ends:

$$u(0,t)=0,\\qquad u(L,t)=0.$$

Since $u=XT$, these conditions require:

$$X(0)=0,\\qquad X(L)=0.$$

Using $X=A\\cos(\\mu x)+B\\sin(\\mu x)$:

- $X(0)=0$ gives $A=0$.
- $X(L)=0$ gives $B\\sin(\\mu L)=0$.

For a nonzero solution, $B$ cannot be zero. Therefore:

$$\\sin(\\mu L)=0
\\quad\\Rightarrow\\quad \\mu L=n\\pi.$$

Hence:

$$\\boxed{\\mu_n=\\frac{n\\pi}{L},\\qquad n=1,2,3,\\ldots}$$

The separated modes are:

$$u_n(x,t)=B_n\\sin\\left(\\frac{n\\pi x}{L}\\right)
e^{-k(n\\pi/L)^2t}.$$

A general solution satisfying these boundary conditions is formed by adding the modes:

$$u(x,t)=\\sum_{n=1}^{\\infty}
B_n\\sin\\left(\\frac{n\\pi x}{L}\\right)
e^{-k(n\\pi/L)^2t}.$$

The coefficients $B_n$ are determined by the initial temperature distribution using a Fourier sine series.

## 5. General workflow

1. Assume a product solution, such as $u=XT$.
2. Calculate the required partial derivatives.
3. Substitute into the PDE.
4. Divide to separate the independent-variable expressions.
5. Set both expressions equal to a separation constant.
6. Solve the resulting ODEs.
7. Apply boundary conditions to find allowed constants or eigenvalues.
8. Apply initial conditions to determine the remaining coefficients.

## 6. Common mistakes

- Assuming $u=X+T$ when the chosen method requires a product.
- Differentiating $X(x)T(t)$ with respect to the wrong variable.
- Forgetting that the separation constant is chosen by convention; a negative sign is often convenient.
- Applying boundary conditions before obtaining the separated ODEs.
- Stopping after finding a separated mode when the initial condition requires a series of modes.

## 7. Practice questions

1. If $u=XT$, write $u_t$ and $u_{xx}$.
2. Separate $u_t=ku_{xx}$ using $u=XT$.
3. Write the two ODEs when the separation constant is $-\\lambda$.
4. For fixed zero endpoint values on $0<x<L$, state the allowed positive values of $\mu$.

### Answer check

1. $u_t=XT'$ and $u_{xx}=X''T$.
2. $T'/(kT)=X''/X$.
3. $T'+k\\lambda T=0$ and $X''+\\lambda X=0$.
4. $\mu_n=n\\pi/L$, for $n=1,2,3,\\ldots$.

## 8. Exam-style questions

**2 marks:** State the product assumption used in separation of variables.

**3 marks:** Separate the one-dimensional heat equation into two ODEs.

**5 marks:** Solve the heat equation by separation of variables and apply fixed-end boundary conditions.

## Quick revision

For $u_t=ku_{xx}$, assume $u=XT$:

$$\\frac{T'}{kT}=\\frac{X''}{X}=-\\lambda.$$

Therefore:

$$X''+\\lambda X=0,\\qquad T'+k\\lambda T=0.$$
