# MA11002 — Unit II Question Bank: Partial Differential Equations

**Course:** Numerical and Mathematical Methods for Differential Equations  
**Coverage:** Unit II only  
**Question provenance:** The questions below are independently authored **ORIGINAL-PRACTICE** or **TEXTBOOK-STYLE** questions. They align with the current syllabus and the prescribed textbook chapter map, but are not copied textbook exercises or verified PYQs. No textbook exercise numbers are claimed.

[Central exam-preparation hub](README.md) · [MA11002 course guide](course-guides/MA11002.md) · [Textbook chapter map](MA11002-TEXTBOOK-CHAPTER-MAP.md) · [Unit I question bank](MA11002-UNIT-I-QUESTION-BANK.md)

---

## 1. Unit II syllabus checklist

- [ ] Formation of PDEs by eliminating arbitrary constants.
- [ ] Formation of PDEs by eliminating arbitrary functions.
- [ ] Direct integration of first-order PDEs.
- [ ] Lagrange's linear first-order PDE and subsidiary equations.
- [ ] Nonlinear first-order PDEs and Charpit's method.
- [ ] Linear PDEs with constant coefficients.
- [ ] Classification and solution of second-order PDEs.
- [ ] Separation of variables, with boundary conditions where specified.

**Textbook route:** Kreyszig, *Advanced Engineering Mathematics*, 10th ed., Chapter 12; Grewal, *Higher Engineering Mathematics*, 44th ed., *Partial Differential Equations*. See the [MA11002 chapter map](MA11002-TEXTBOOK-CHAPTER-MAP.md). Follow the exact notation and sign convention used in class.

## 2. Notation and quick method map

Let \(z=z(x,y)\), \(p=\partial z/\partial x\), and \(q=\partial z/\partial y\).

| Form / clue | First method to consider |
|---|---|
| Arbitrary constants in \(z=f(x,y,a,b)\) | Differentiate and eliminate constants |
| Arbitrary function of a combination of variables | Differentiate and eliminate the arbitrary function |
| \(p=f(x,y)\) or \(q=f(x,y)\) | Integrate with respect to the corresponding variable, retaining an arbitrary function |
| \(Pp+Qq=R\) | Lagrange subsidiary equations |
| Nonlinear relation \(F(x,y,z,p,q)=0\) | Use the prescribed nonlinear method; Charpit for the relevant first-order form |
| \(F(D,D')z=f(x,y)\) with constant coefficients | Complementary function plus particular integral |
| \(A z_{xx}+2Bz_{xy}+Cz_{yy}+\cdots=0\) | Classify using \(B^2-AC\), then apply the taught solution method |

For the second-order form \(A z_{xx}+2Bz_{xy}+Cz_{yy}+\cdots=0\), the common classification convention is:
- \(B^2-AC>0\): hyperbolic;
- \(B^2-AC=0\): parabolic;
- \(B^2-AC<0\): elliptic.

If a text writes the mixed term as \(Bz_{xy}\) instead of \(2Bz_{xy}\), adjust the discriminant convention consistently.

## 3. Worked examples

### Example 1 — Form a PDE by eliminating arbitrary constants

**Question (TEXTBOOK-STYLE):** Form the PDE by eliminating \(a\) and \(b\) from
\[
z=ax+by+a^2+b^2.
\]

Differentiate:
\[
p=a,\qquad q=b.
\]
Substitute \(a=p\), \(b=q\) into the original relation:
\[
z=px+qy+p^2+q^2.
\]

**Answer:**
\[
\boxed{z=xp+yq+p^2+q^2.}
\]

This is a first-order PDE because it involves first partial derivatives and no higher derivatives.

### Example 2 — Form a PDE by eliminating an arbitrary function

**Question (ORIGINAL-PRACTICE):** Eliminate the arbitrary function from
\[
z=\phi(x+y).
\]

Differentiate partially:
\[
p=\phi'(x+y),\qquad q=\phi'(x+y).
\]

Eliminate \(\phi'\):
\[
\boxed{p-q=0.}
\]

### Example 3 — Direct integration

**Question (ORIGINAL-PRACTICE):** Solve
\[
\frac{\partial z}{\partial x}=x+y.
\]

Integrate with respect to \(x\), treating \(y\) as constant:
\[
z=\int(x+y)\,dx=\frac{x^2}{2}+xy+g(y),
\]
where \(g(y)\) is an arbitrary function.

**Answer:**
\[
\boxed{z=\frac{x^2}{2}+xy+g(y).}
\]

**Check:** Differentiating with respect to \(x\) recovers \(p=x+y\).

### Example 4 — Lagrange's linear PDE

**Question (ORIGINAL-PRACTICE):** Solve
\[
xp+yq=z.
\]

The subsidiary equations are
\[
\frac{dx}{x}=\frac{dy}{y}=\frac{dz}{z}.
\]
From the first pair, \(y/x=c_1\). From the first and third, \(z/x=c_2\).

The two independent first integrals can be combined into an arbitrary relation:
\[
\boxed{z=x\,F\!\left(\frac{y}{x}\right),}
\]
where \(F\) is arbitrary (on a suitable region).

**Check:** Put \(z=xF(y/x)\). Direct differentiation gives \(xp+yq=z\).

### Example 5 — Nonlinear first-order PDE: Charpit setup

**Question (TEXTBOOK-STYLE):** Find a complete integral of
\[
pq=1.
\]

Set \(F(x,y,z,p,q)=pq-1=0\). Charpit's equations are
\[
\frac{dx}{F_p}=\frac{dy}{F_q}
=\frac{dz}{pF_p+qF_q}
=\frac{-dp}{F_x+pF_z}
=\frac{-dq}{F_y+qF_z}.
\]
Here \(F_p=q\), \(F_q=p\), and \(F_x=F_y=F_z=0\), so \(dp=dq=0\). Thus \(p=a\), \(q=1/a\), where \(a\ne0\).

Integrate \(dz=p\,dx+q\,dy\):
\[
z=ax+\frac{y}{a}+b.
\]

**Complete integral:**
\[
\boxed{z=ax+\frac{y}{a}+b,\qquad a\ne0.}
\]

**Check:** \(p=a\), \(q=1/a\), so \(pq=1\). This is a two-parameter complete integral; it is not a claim that every possible solution is represented by a single choice of constants.

### Example 6 — Linear PDE with constant coefficients

**Question (ORIGINAL-PRACTICE):** Solve
\[
(D-D')z=0,
\]
where \(D=\partial/\partial x\) and \(D'=\partial/\partial y\).

The PDE is
\[
z_x-z_y=0.
\]
Its characteristic curves satisfy
\[
\frac{dy}{dx}=-1
\quad\Rightarrow\quad x+y=c.
\]
The solution is constant along these curves.

**Answer:**
\[
\boxed{z=F(x+y),}
\]
where \(F\) is arbitrary.

**Check:** \(z_x=F'(x+y)=z_y\).

### Example 7 — Classification of a second-order PDE

**Question (ORIGINAL-PRACTICE):** Classify
\[
u_{xx}+4u_{xy}+3u_{yy}=0.
\]

Compare with \(Au_{xx}+2Bu_{xy}+Cu_{yy}=0\):
\[
A=1,\quad 2B=4\Rightarrow B=2,\quad C=3.
\]
Therefore
\[
B^2-AC=2^2-(1)(3)=1>0.
\]

**Answer:** The equation is **hyperbolic**.

### Example 8 — Separation of variables for Laplace's equation in a rectangle

**Question (ORIGINAL-PRACTICE):** Solve
\[
u_{xx}+u_{yy}=0,\quad 0<x<L,\quad 0<y<H,
\]
with
\[
u(0,y)=u(L,y)=0,\quad u(x,0)=\sin\frac{\pi x}{L},\quad u(x,H)=0.
\]

Assume \(u=X(x)Y(y)\). Substitution gives
\[
\frac{X''}{X}=-\frac{Y''}{Y}=-\lambda.
\]
The side conditions \(X(0)=X(L)=0\) give the first sine mode
\[
X(x)=\sin\frac{\pi x}{L},\qquad \lambda=\left(\frac{\pi}{L}\right)^2.
\]
Then
\[
Y''-\left(\frac{\pi}{L}\right)^2Y=0.
\]
Using \(Y(H)=0\), choose
\[
Y(y)=C\sinh\left(\frac{\pi(H-y)}{L}\right).
\]
The condition \(u(x,0)=\sin(\pi x/L)\) sets
\[
C=\frac{1}{\sinh(\pi H/L)}.
\]

**Answer:**
\[
\boxed{
u(x,y)=\sin\left(\frac{\pi x}{L}\right)
\frac{\sinh\left(\frac{\pi(H-y)}{L}\right)}
{\sinh\left(\frac{\pi H}{L}\right)}.
}
\]

It satisfies all four boundary conditions and Laplace's equation.

---

## 4. Practice set A — standard questions

### A1. Formation of PDEs
1. **(ORIGINAL-PRACTICE)** Eliminate \(a,b\) from \(z=ax^2+by^2\).
2. **(ORIGINAL-PRACTICE)** Eliminate the arbitrary function from \(z=\phi(x^2+y^2)\).
3. **(ORIGINAL-PRACTICE)** Form a PDE by eliminating \(a\) from \(z=(x-a)^2+y^2\).

### A2. Direct integration
4. **(ORIGINAL-PRACTICE)** Solve \(z_x=2x+3y\).
5. **(ORIGINAL-PRACTICE)** Solve \(z_y=x\cos y\).
6. **(ORIGINAL-PRACTICE)** Solve \(z_{xy}=0\) by integrating successively.

### A3. Lagrange equations
7. **(ORIGINAL-PRACTICE)** Solve \(p+q=0\).
8. **(ORIGINAL-PRACTICE)** Solve \(xp-yq=0\).
9. **(ORIGINAL-PRACTICE)** Solve \(xp+yq=2z\).

### A4. Nonlinear first-order PDEs
10. **(ORIGINAL-PRACTICE)** Find a complete integral of \(p+q=pq\), or explain the parameter restrictions in your chosen Charpit/complete-integral approach.
11. **(ORIGINAL-PRACTICE)** For \(p^2+q^2=1\), obtain a two-parameter complete integral by taking constant values of \(p,q\) satisfying the relation.

### A5. Linear constant-coefficient PDEs and classification
12. **(ORIGINAL-PRACTICE)** Solve \((D+D')z=0\).
13. **(ORIGINAL-PRACTICE)** Classify \(u_{xx}-6u_{xy}+9u_{yy}=0\).
14. **(ORIGINAL-PRACTICE)** Classify \(4u_{xx}+u_{yy}=0\).
15. **(ORIGINAL-PRACTICE)** Classify \(u_{xx}-u_{yy}=0\).

### A6. Separation of variables
16. **(ORIGINAL-PRACTICE)** State the separated ODEs obtained by substituting \(u=X(x)Y(y)\) into \(u_{xx}+u_{yy}=0\).
17. **(ORIGINAL-PRACTICE)** For \(u_{xx}=u_t\), use \(u=X(x)T(t)\) and derive the two separated ODEs.
18. **(ORIGINAL-PRACTICE)** Explain why boundary conditions determine which separated eigenfunctions are admissible.

## 5. Practice set B — mixed and challenging

19. **(TEXTBOOK-STYLE)** Solve \(xp+yq=z\) and verify the result by differentiation.
20. **(ORIGINAL-PRACTICE)** Form a PDE by eliminating the arbitrary function from \(z=\phi(xy)\).
21. **(ORIGINAL-PRACTICE)** Solve \(z_x+2z_y=0\) using characteristics.
22. **(ORIGINAL-PRACTICE)** Explain the distinction between a general solution, a complete integral and a singular solution for a first-order nonlinear PDE, using the terminology adopted in class.
23. **(ORIGINAL-PRACTICE)** A second-order PDE is written as \(9u_{xx}+12u_{xy}+4u_{yy}=0\). Classify it and state the discriminant.
24. **(ORIGINAL-PRACTICE)** Set up, but do not solve, a separation-of-variables solution for the two-dimensional wave/heat/Laplace boundary-value problem specified by your instructor. State the boundary conditions needed to determine the constants/eigenvalues.

## 6. Answer key — practice sets A and B

| Q | Final answer / key result |
|---|---|
| 1 | \(z=x^2p/(2x)+y^2q/(2y)\) is not the clearest reduced form; directly, \(p=2ax, q=2by\), hence \(z=\frac{xp+yq}{2}\). |
| 2 | \(yp-xq=0\) (since \(p=2x\phi'\), \(q=2y\phi'\)). |
| 3 | \(p=2(x-a)\), \(q=2y\), so \(a=x-p/2\); substitute to obtain \(z=py-p^2/4+y^2\). |
| 4 | \(z=x^2+3xy+g(y)\). |
| 5 | \(z=x\sin y+g(x)\). |
| 6 | \(z=f(x)+g(y)\). |
| 7 | \(z=F(y-x)\). |
| 8 | \(z=F(xy)\). |
| 9 | \(z=x^2F(y/x)\) (on a region where the ratio is defined). |
| 10 | Complete integral \(z=ax+by+c\), where \(a+b=ab\) (choose parameters satisfying this relation). |
| 11 | \(z=ax+by+c\), with \(a^2+b^2=1\). |
| 12 | \(z=F(y-x)\). |
| 13 | Parabolic; \(B^2-AC=0\). |
| 14 | Elliptic; \(B^2-AC=0-4=-4<0\). |
| 15 | Hyperbolic; \(B^2-AC=0-(1)(-1)=1>0\). |
| 16 | \(X''/X=-Y''/Y=\lambda\), equivalently \(X''-\lambda X=0\), \(Y''+\lambda Y=0\) for this sign convention. |
| 17 | \(X''/X=T'/T=\lambda\), so \(X''-\lambda X=0\), \(T'-\lambda T=0\). |
| 18 | Boundary conditions select admissible eigenvalues and eigenfunctions and determine the coefficients. |
| 19 | \(z=xF(y/x)\). |
| 20 | \(yp-xq=0\). |
| 21 | \(z=F(2x-y)\). |
| 22 | Definitions depend on the course convention; explain parameter count and envelope construction, not merely labels. |
| 23 | Parabolic; \(A=9,B=6,C=4\), so \(B^2-AC=36-36=0\). |
| 24 | The correct setup depends on the actual PDE and boundary/initial data; show the product assumption and separated ODEs. |

## 7. Mini mock test — Unit II

**Suggested practice time:** 60 minutes. **Total:** 30 marks. This is an original practice test, not an official paper pattern.

### Section A — short response (3 × 2 = 6 marks)

1. Define \(p\) and \(q\) for \(z=z(x,y)\).
2. Write the subsidiary equations for \(Pp+Qq=R\).
3. State the discriminant test for classifying a second-order PDE written with mixed coefficient \(2B\).

### Section B — worked problems (3 × 4 = 12 marks)

4. Form a PDE by eliminating \(a,b\) from \(z=ax+by+a^2+b^2\).
5. Solve \(xp+yq=z\).
6. Classify \(u_{xx}+2u_{xy}+5u_{yy}=0\).

### Section C — long problems (2 × 6 = 12 marks)

7. Find a complete integral of \(pq=1\) using the Charpit setup.
8. Solve the rectangular Laplace boundary-value problem in Worked Example 8.

### Mock test answer key

1. \(p=z_x\), \(q=z_y\).
2. \(dx/P=dy/Q=dz/R\).
3. For \(Au_{xx}+2Bu_{xy}+Cu_{yy}+\cdots=0\), use \(B^2-AC\): positive hyperbolic, zero parabolic, negative elliptic.
4. \(z=xp+yq+p^2+q^2\).
5. \(z=xF(y/x)\).
6. \(A=1,B=1,C=5\), so \(B^2-AC=1-5=-4<0\): elliptic.
7. \(z=ax+y/a+b\), \(a\ne0\).
8. \(u=\sin(\pi x/L)\,\sinh(\pi(H-y)/L)/\sinh(\pi H/L)\).

## 8. Common mistakes to avoid

1. Eliminating constants before differentiating enough times to obtain the required independent relations.
2. Forgetting that integrating with respect to \(x\) introduces an arbitrary function of \(y\), not merely a constant.
3. Using only two subsidiary ratios without checking that the resulting first integrals are independent.
4. Confusing a complete integral with the full general solution of a nonlinear first-order PDE.
5. Writing Charpit's equations with inconsistent signs; derive them from the definition of \(F\) used in class.
6. Applying the constant-coefficient operator method without defining \(D\) and \(D'\).
7. Using the wrong coefficient for the mixed derivative when classifying a second-order PDE.
8. Forgetting to apply all boundary/initial conditions after separation of variables.
9. Omitting the separation constant or choosing its sign without considering the boundary conditions.
10. Claiming a solution satisfies a boundary-value problem without checking every boundary.

## 9. Self-assessment tracker

| Skill | Not started | Learning | Can solve standard | Can solve mixed |
|---|---:|---:|---:|---:|
| Formation by eliminating constants | [ ] | [ ] | [ ] | [ ] |
| Formation by eliminating functions | [ ] | [ ] | [ ] | [ ] |
| Direct integration | [ ] | [ ] | [ ] | [ ] |
| Lagrange PDE | [ ] | [ ] | [ ] | [ ] |
| Charpit / nonlinear first-order PDE | [ ] | [ ] | [ ] | [ ] |
| Constant-coefficient linear PDE | [ ] | [ ] | [ ] | [ ] |
| Classification of second-order PDEs | [ ] | [ ] | [ ] | [ ] |
| Separation of variables | [ ] | [ ] | [ ] | [ ] |

**Completion target:** complete the mini mock without notes, check every boundary condition in the separation problem, and redo every incorrect problem from a blank page.
