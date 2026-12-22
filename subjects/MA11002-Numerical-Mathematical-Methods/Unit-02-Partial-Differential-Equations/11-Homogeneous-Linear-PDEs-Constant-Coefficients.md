# Lesson 11 — Homogeneous Linear PDEs with Constant Coefficients

## 1. Operator notation

For a function $z=z(x,y)$, define the differential operators:

$$D=\\frac{\\partial}{\\partial x},
\\qquad D'=\\frac{\\partial}{\\partial y}.$$

For example:

$$D^2z=z_{xx},\\qquad DD'z=z_{xy},
\\qquad D'^2z=z_{yy}.$$

A linear PDE with constant coefficients can be written compactly as:

$$F(D,D')z=0.$$

It is called homogeneous because the right-hand side is zero.

## 2. The trial solution and auxiliary equation

Try a solution of the form:

$$z=e^{mx+ny}.$$

Then:

$$Dz=mz,\\qquad D'z=nz.$$

Therefore the operator equation becomes an algebraic equation:

$$\\boxed{F(m,n)=0.}$$

This is called the auxiliary equation. Its factors help us construct the complementary function.

A common two-variable pattern is:

$$F(D,D')=(D-m_1D')(D-m_2D').$$

For distinct factors, the corresponding solution is:

$$\\boxed{z=\\phi_1(y+m_1x)+\\phi_2(y+m_2x).}$$

Each $\\phi_i$ is an arbitrary function.

## 3. Worked example 1 — Factorisation

Solve:

$$(D^2-D'^2)z=0.$$

Factor:

$$(D-D')(D+D')z=0.$$

The two factors correspond to $m=1$ and $m=-1$ in $D-mD'$.

Therefore:

$$\\boxed{z=\\phi_1(y+x)+\\phi_2(y-x).}$$

### Check

For $z=\\phi_1(y+x)$, we have $Dz=\\phi_1'$ and $D'z=\\phi_1'$, so $(D-D')z=0$.

For $z=\\phi_2(y-x)$, we have $Dz=-\\phi_2'$ and $D'z=\\phi_2'$, so $(D+D')z=0$.

Thus both parts satisfy the factored PDE.

## 4. Worked example 2 — Distinct real factors

Solve:

$$(D^2-3DD'+2D'^2)z=0.$$

Factor the operator:

$$(D-D')(D-2D')z=0.$$

The values are $m_1=1$ and $m_2=2$. Hence:

$$\\boxed{z=\\phi_1(y+x)+\\phi_2(y+2x).}$$

## 5. Repeated factors

If the auxiliary operator contains a repeated factor:

$$(D-mD')^2z=0,$$

the solution has the form:

$$\\boxed{z=\\phi_1(y+mx)+x\\phi_2(y+mx).}$$

The extra factor $x$ accounts for the repeated root, just as an ODE with a repeated characteristic root has an additional factor of $x$.

## 6. A note on the auxiliary polynomial

For a general operator such as:

$$F(D,D')=D^2+3DD'+2D'^2,$$

replace $D$ by $m$ and $D'$ by $n$:

$$F(m,n)=m^2+3mn+2n^2.$$

Factor this algebraic expression:

$$F(m,n)=(m+n)(m+2n).$$

The factors correspond to $D+D'$ and $D+2D'$. The resulting solution is:

$$z=\\phi_1(y-x)+\\phi_2(y-2x).$$

## 7. Common mistakes

- Treating $D'$ as an ordinary variable before forming the operator polynomial.
- Forgetting that $DD'z$ means a mixed partial derivative.
- Writing only one arbitrary function when the operator has two distinct linear factors.
- Using the wrong sign in the characteristic argument $y+mx$ for a factor $D-mD'$.
- Confusing a homogeneous equation with a homogeneous function.

## 8. Practice questions

1. Write $D^2z+2DD'z+D'^2z=0$ in operator form.
2. Factor $D^2-4D'^2$.
3. Solve $(D-D')(D-3D')z=0$.
4. State the solution pattern for a repeated factor $(D-2D')^2$.

### Answer check

1. $(D+D')^2z=0$.
2. $(D-2D')(D+2D')$.
3. $z=\\phi_1(y+x)+\\phi_2(y+3x)$.
4. $z=\\phi_1(y+2x)+x\\phi_2(y+2x)$.

## 9. Exam-style questions

**2 marks:** Define $D$ and $D'$.

**3 marks:** Explain how the auxiliary equation is obtained for a constant-coefficient linear PDE.

**5 marks:** Solve a homogeneous linear PDE by factorising its differential operator.

## Quick revision

- $D=\\partial/\\partial x$, $D'=\\partial/\\partial y$.
- Write the PDE as $F(D,D')z=0$.
- Form the auxiliary polynomial $F(m,n)=0$.
- Factor the operator and write one arbitrary-function term for each distinct linear factor.
