# Lesson 10 — Charpit's Method

## 1. When is Charpit's method used?

Charpit's method is a systematic method for solving a first-order nonlinear PDE:

$$F(x,y,z,p,q)=0,$$

where:

$$p=z_x,\\qquad q=z_y.$$

It is especially useful when the equation is not directly of Lagrange's linear form or a simple Clairaut-type form.

The goal is to obtain a complete integral containing two independent constants.

## 2. Charpit's auxiliary equations

For a sufficiently smooth solution, Charpit's equations are:

$$\\boxed{
\\frac{dx}{F_p}
=\\frac{dy}{F_q}
=\\frac{dz}{pF_p+qF_q}
=\\frac{-dp}{F_x+pF_z}
=\\frac{-dq}{F_y+qF_z}
}$$

Here, for example, $F_p$ means the partial derivative of $F$ with respect to $p$.

**Notation reminder:** $F_x$ means differentiate $F$ with respect to $x$ while treating $y,z,p,q$ as independent; $F_p$ means differentiate with respect to $p$.

These equations form a system of characteristic relations. We compare suitable pairs and integrate to obtain the solution.

## 3. Worked example: solve $pq=1$

Given:

$$F(x,y,z,p,q)=pq-1=0.$$

Calculate the required derivatives:

$$F_p=q,\\quad F_q=p,\\quad
F_x=F_y=F_z=0.$$

Charpit's equations reduce to:

$$\\frac{dx}{q}=\\frac{dy}{p}
=\\frac{dz}{2pq}
=\\frac{-dp}{0}
=\\frac{-dq}{0}.$$

The last two relations tell us:

$$dp=0,\\qquad dq=0.$$

Therefore $p=a$ and $q=b$, where $a,b$ are constants. The original PDE requires:

$$ab=1\\quad\\Rightarrow\\quad b=\\frac1a.$$

Now integrate $z_x=a$ with respect to $x$:

$$z=ax+\\phi(y).$$

Use $z_y=q=1/a$:

$$\\phi'(y)=\\frac1a
\\quad\\Rightarrow\\quad\\phi(y)=\\frac ya+c.$$

Thus a complete integral is:

$$\\boxed{z=ax+\\frac ya+c,\\qquad a\\ne0.}$$

The expression satisfies the PDE because $p=a$ and $q=1/a$, so $pq=1$.

## 4. A reliable exam workflow

1. Write the PDE as $F(x,y,z,p,q)=0$.
2. Calculate $F_x,F_y,F_z,F_p,F_q$ carefully.
3. Substitute these derivatives into Charpit's equations.
4. Identify simple relations such as $dp=0$, $dq=0$, or a separable relation between $p$ and $q$.
5. Integrate to obtain relations involving $x,y,z,p,q$.
6. Use the original PDE to connect the constants.
7. Construct the complete integral.
8. Verify by calculating $z_x$ and $z_y$ and substituting into the original equation.

## 5. How Charpit relates to other methods

- **Lagrange's method:** for first-order linear PDEs $Pp+Qq=R$.
- **Clairaut-type method:** for $z=px+qy+f(p,q)$.
- **Charpit's method:** for more general first-order nonlinear PDEs.

Choose the simplest method that matches the structure of the equation.

## 6. Common mistakes

- Using Charpit's equations without first defining $F$.
- Confusing $F_p$ with $p$ itself.
- Missing the minus signs in the equations for $dp$ and $dq$.
- Forgetting to use the original PDE after integrating the characteristic relations.
- Not verifying the final expression in the original equation.

## 7. Practice questions

For each PDE, identify $F$ and calculate $F_p,F_q,F_x,F_y,F_z$.

1. $pq-x=0$.
2. $p^2+q^2-z=0$.
3. $pq-1=0$.

For question 3, use the worked example to write a complete integral.

### Answer check

1. $F_p=q$, $F_q=p$, $F_x=-1$, $F_y=0$, $F_z=0$.
2. $F_p=2p$, $F_q=2q$, $F_x=0$, $F_y=0$, $F_z=-1$.
3. $F_p=q$, $F_q=p$, and the other three derivatives are zero; a complete integral is $z=ax+y/a+c$.

## 8. Exam-style questions

**2 marks:** State Charpit's auxiliary equations.

**3 marks:** Explain the meaning of $F_p$ and $F_z$ in Charpit's method.

**5 marks:** Solve a first-order nonlinear PDE using Charpit's method, showing the derivatives of $F$ and the integration steps.

## Quick revision

For $F(x,y,z,p,q)=0$:

$$\\frac{dx}{F_p}
=\\frac{dy}{F_q}
=\\frac{dz}{pF_p+qF_q}
=\\frac{-dp}{F_x+pF_z}
=\\frac{-dq}{F_y+qF_z}.$$
