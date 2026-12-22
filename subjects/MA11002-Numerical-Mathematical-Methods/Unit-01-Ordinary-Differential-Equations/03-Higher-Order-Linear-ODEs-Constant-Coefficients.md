# Lesson 03 — Higher-Order Linear ODEs with Constant Coefficients

## 1. What does higher order mean?

A second-order differential equation contains a second derivative. A third-order equation contains a third derivative, and so on.

A linear differential equation with constant coefficients has the general form:

$$a_ny^{(n)}+a_{n-1}y^{(n-1)}+\\cdots+a_1y'+a_0y=X(x),$$

where the $a_i$ are constants and $X(x)$ is a known function.

If $X(x)=0$, the equation is **homogeneous**. Otherwise, it is **non-homogeneous**.

This lesson introduces the constant-coefficient method, including the complementary function and the standard particular-integral idea.

## 2. The auxiliary (characteristic) equation

For the homogeneous equation, try a solution of the form:

$$y=e^{mx}.$$

Its derivatives are multiples of the same exponential:

$$y'=me^{mx},\\qquad y''=m^2e^{mx}.$$

Substitution into the differential equation gives an algebraic equation in $m$, called the **auxiliary** or **characteristic equation**.

For example:

$$y''-5y'+6y=0$$

gives:

$$m^2-5m+6=0.$$

Factor:

$$(m-2)(m-3)=0.$$

The roots are $m=2,3$, so the complementary function is:

$$\\boxed{y_c=C_1e^{2x}+C_2e^{3x}}.$$

## 3. Three root patterns

For a second-order homogeneous equation:

### Case A — Two distinct real roots

If roots are $m_1$ and $m_2$, then:

$$y_c=C_1e^{m_1x}+C_2e^{m_2x}.$$

### Case B — A repeated real root

If the root $m$ occurs twice, then:

$$y_c=(C_1+C_2x)e^{mx}.$$

Example: $m^2-4m+4=0$ gives $m=2$ twice, so:

$$y_c=(C_1+C_2x)e^{2x}.$$

### Case C — Complex conjugate roots

If roots are $\\alpha\\pm i\\beta$, then the real-valued solution is:

$$y_c=e^{\\alpha x}(C_1\\cos\\beta x+C_2\\sin\\beta x).$$

Example: $m^2+4=0$ has roots $\\pm2i$, giving:

$$y_c=C_1\\cos2x+C_2\\sin2x.$$

## 4. Worked example: repeated root

Solve:

$$y''-6y'+9y=0.$$

Auxiliary equation:

$$m^2-6m+9=0=(m-3)^2.$$

There is a repeated root $m=3$. Therefore:

$$\\boxed{y=(C_1+C_2x)e^{3x}}.$$

## 5. Non-homogeneous equations: complementary function plus particular integral

For a non-homogeneous equation:

$$f(D)y=X(x),$$

where $D$ represents differentiation with respect to $x$, the general solution is:

$$\\boxed{y=y_c+y_p}.$$

- $y_c$ solves the associated homogeneous equation $f(D)y=0$.
- $y_p$ is any one particular solution of the full non-homogeneous equation.

For common right-hand sides, a trial form can be used and its coefficients determined by substitution. If the trial duplicates a term in $y_c$, multiply the trial by $x$ (and, if needed, a higher power of $x$).

### Worked example

Solve:

$$y''-3y'+2y=e^{3x}.$$

First solve the homogeneous equation:

$$m^2-3m+2=0=(m-1)(m-2).$$

Thus:

$$y_c=C_1e^x+C_2e^{2x}.$$

Since the right side is $e^{3x}$, try $y_p=Ae^{3x}$. Then $y_p'=3Ae^{3x}$ and $y_p''=9Ae^{3x}$.

Substitute:

$$(9A-9A+2A)e^{3x}=e^{3x}.$$

So $2A=1$ and $A=1/2$. Therefore:

$$\\boxed{y=C_1e^x+C_2e^{2x}+\\frac12e^{3x}}.$$

## 6. What if the trial duplicates a complementary term?

For example, if the right side is $e^x$ and $e^x$ is already in $y_c$, the trial $Ae^x$ cannot work. Use $Ax e^x$ instead. This adjustment avoids duplicating a homogeneous solution.

## 7. Common mistakes

- Forgetting the repeated-root factor $x$.
- Writing complex-root solutions with incorrect sine/cosine arguments.
- Giving only the complementary function for a non-homogeneous equation.
- Forgetting to substitute the particular trial back into the original equation.
- Losing one arbitrary constant in a second-order homogeneous solution.

## 8. Practice questions

1. Solve $y''-7y'+12y=0$.
2. Solve $y''+6y'+9y=0$.
3. Solve $y''+9y=0$.
4. Find the general solution of $y''-4y'+3y=e^{2x}$.

### Answer check

1. $y=C_1e^{3x}+C_2e^{4x}$.
2. $y=(C_1+C_2x)e^{-3x}$.
3. $y=C_1\\cos3x+C_2\\sin3x$.
4. $y_c=C_1e^x+C_2e^{3x}$ and $y_p=-e^{2x}$, so $y=C_1e^x+C_2e^{3x}-e^{2x}$.

## 9. Exam-style questions

**2 marks:** Define the auxiliary equation.

**3 marks:** Write the complementary function for distinct real, repeated real and complex conjugate roots.

**5 marks:** Solve a second-order constant-coefficient ODE, showing the characteristic equation and the construction of the general solution.

## Quick revision

- Try $y=e^{mx}$ for the homogeneous constant-coefficient equation.
- Distinct roots: separate exponentials.
- Repeated root: include a factor of $x$.
- Complex roots: use exponential times sine and cosine.
- Non-homogeneous general solution: $y=y_c+y_p$.
