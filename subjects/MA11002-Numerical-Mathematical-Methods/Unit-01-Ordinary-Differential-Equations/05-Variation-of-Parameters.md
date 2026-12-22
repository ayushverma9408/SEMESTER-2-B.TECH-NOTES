# Lesson 05 — Variation of Parameters

## 1. When do we use this method?

Variation of parameters is a method for solving a non-homogeneous linear differential equation when a suitable particular integral is not obvious.

For a second-order equation, first write it in standard form:

$$y''+P(x)y'+Q(x)y=R(x).$$

The complete solution is:

$$\\boxed{y=y_c+y_p}$$

Here $y_c$ is the complementary function (solution of the homogeneous equation), and $y_p$ is one particular solution.

The main idea: instead of using fixed constants in the complementary function, temporarily allow them to vary with $x$.

## 2. Formula

Suppose two linearly independent solutions of the homogeneous equation are $y_1$ and $y_2$. Then:

$$y_c=C_1y_1+C_2y_2.$$

Define the Wronskian:

$$W=y_1y_2'-y_2y_1'.$$

For the standard-form equation, variation of parameters gives:

$$u_1'=-\\frac{y_2R}{W},\\qquad u_2'=\\frac{y_1R}{W}.$$

Integrate:

$$u_1=-\\int\\frac{y_2R}{W}\\,dx,\\qquad
u_2=\\int\\frac{y_1R}{W}\\,dx.$$

Then:

$$\\boxed{y_p=u_1y_1+u_2y_2}.$$

**Important:** The equation must first be divided by the coefficient of $y''$ so that the coefficient of $R(x)$ matches the standard form.

## 3. Worked example

Solve:

$$y''-y=e^{2x}.$$

### Step 1 — Complementary function

The auxiliary equation is:

$$m^2-1=0\\quad\\Rightarrow\\quad m=1,-1.$$

Therefore:

$$y_c=C_1e^x+C_2e^{-x}.$$

Take $y_1=e^x$ and $y_2=e^{-x}$.

### Step 2 — Wronskian

$$W=y_1y_2'-y_2y_1'$$

$$=e^x(-e^{-x})-e^{-x}(e^x)=-2.$$

### Step 3 — Find the varying parameters

Here $R=e^{2x}$.

$$u_1'=-\\frac{e^{-x}e^{2x}}{-2}=\\frac12e^x$$

so choose $u_1=\\frac12e^x$.

Similarly,

$$u_2'=\\frac{e^xe^{2x}}{-2}=-\\frac12e^{3x}$$

so choose $u_2=-\\frac16e^{3x}$.

(Integration constants are not included in $u_1,u_2$, because their contribution is already part of $y_c$.)

### Step 4 — Particular integral

$$y_p=u_1y_1+u_2y_2$$

$$=\\frac12e^x(e^x)-\\frac16e^{3x}(e^{-x})$$

$$=\\left(\\frac12-\\frac16\\right)e^{2x}
=\\frac13e^{2x}.$$

### Final answer

$$\\boxed{y=C_1e^x+C_2e^{-x}+\\frac13e^{2x}}.$$

Check: differentiating the particular term twice and subtracting it gives $e^{2x}$.

## 4. A practical checklist

1. Put the ODE in standard form.
2. Solve the homogeneous equation.
3. Identify $y_1$ and $y_2$.
4. Calculate the Wronskian $W$.
5. Find $u_1'$ and $u_2'$.
6. Integrate to obtain $u_1,u_2$.
7. Form $y_p=u_1y_1+u_2y_2$.
8. Add the complementary function.

## 5. Common mistakes

- Forgetting to divide by the coefficient of $y''$.
- Reversing the order in the Wronskian.
- Losing the negative sign in $u_1'$.
- Adding new arbitrary constants to $u_1,u_2$ unnecessarily.
- Writing $y_p$ without multiplying each parameter by its corresponding homogeneous solution.

## 6. Practice questions

1. State the Wronskian for two solutions $y_1,y_2$.
2. For $y''+y=\\tan x$, identify $R(x)$ after checking standard form.
3. If $y_1=e^x$ and $y_2=e^{-x}$, calculate the Wronskian.
4. Explain why the equation should be in standard form before applying the formula.

### Answer check

1. $W=y_1y_2'-y_2y_1'$.
2. $R(x)=\\tan x$.
3. $W=-2$.
4. The formula uses the right-hand side after the coefficient of $y''$ has been made 1.

## 7. Exam-style questions

**2 marks:** Define the Wronskian.

**3 marks:** Write the variation-of-parameters formula for a second-order linear ODE in standard form.

**5 marks:** Solve a non-homogeneous second-order ODE using variation of parameters, showing the complementary function, Wronskian and both parameter integrals.

## Quick revision

$$y''+Py'+Qy=R$$

$$W=y_1y_2'-y_2y_1'$$

$$u_1'=-\\frac{y_2R}{W},\\qquad u_2'=\\frac{y_1R}{W}$$

$$y=y_c+u_1y_1+u_2y_2.$$
