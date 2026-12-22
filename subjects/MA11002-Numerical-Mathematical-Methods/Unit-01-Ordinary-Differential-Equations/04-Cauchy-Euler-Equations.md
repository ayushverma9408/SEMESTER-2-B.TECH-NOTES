# Lesson 04 — Cauchy–Euler Differential Equations

## 1. Recognising the pattern

A second-order Cauchy–Euler (also called equidimensional) equation has the form:

$$ax^2y''+bxy'+cy=0,$$

where $a,b,c$ are constants and $x\\ne0$.

Unlike a constant-coefficient equation, the coefficients of $y''$ and $y'$ contain powers of $x$. The special structure suggests trying a power function:

$$\\boxed{y=x^m}.$$

This trial works because differentiating a power reduces its exponent in a predictable way.

## 2. Deriving the auxiliary equation

Let $y=x^m$. Then:

$$y'=mx^{m-1},$$

$$y''=m(m-1)x^{m-2}.$$

Substitute into:

$$ax^2y''+bxy'+cy=0.$$

We obtain:

$$a m(m-1)x^m+bm x^m+cx^m=0.$$

For $x\\ne0$, divide by $x^m$:

$$\\boxed{am(m-1)+bm+c=0}.$$

This is the auxiliary equation.

## 3. Root cases

The solution depends on the roots of the auxiliary equation.

### Case A — Distinct real roots

If roots are $m_1$ and $m_2$:

$$y=C_1x^{m_1}+C_2x^{m_2}.$$

### Case B — Repeated real root

If $m$ is repeated:

$$y=x^m(C_1+C_2\\ln|x|).$$

### Case C — Complex roots

If roots are $m=\\alpha\\pm i\\beta$, a real-valued solution on an interval not crossing zero is:

$$y=|x|^\\alpha\\left[C_1\\cos(\\beta\\ln|x|)+C_2\\sin(\\beta\\ln|x|)\\right].$$

For the common case $x>0$, write $\\ln x$ and $x^\\alpha$ instead of absolute values.

## 4. Worked example 1 — Distinct roots

Solve:

$$x^2y''-2xy'-4y=0,\\qquad x>0.$$

Assume $y=x^m$. The auxiliary equation is:

$$m(m-1)-2m-4=0.$$

Simplify:

$$m^2-3m-4=0=(m-4)(m+1).$$

Roots are 4 and $-1$. Thus:

$$\\boxed{y=C_1x^4+C_2x^{-1}}.$$

## 5. Worked example 2 — Repeated root

Solve:

$$x^2y''-3xy'+4y=0,\\qquad x>0.$$

Auxiliary equation:

$$m(m-1)-3m+4=0$$
$$m^2-4m+4=0=(m-2)^2.$$

The root 2 is repeated. Therefore:

$$\\boxed{y=x^2(C_1+C_2\\ln x)}.$$

## 6. Worked example 3 — Complex roots

Solve:

$$x^2y''+xy'+4y=0,\\qquad x>0.$$

Auxiliary equation:

$$m(m-1)+m+4=0$$
$$m^2+4=0.$$

Roots are $m=\\pm2i$, so $\\alpha=0$ and $\\beta=2$. Hence:

$$\\boxed{y=C_1\\cos(2\\ln x)+C_2\\sin(2\\ln x)}.$$

## 7. Connection with constant-coefficient equations

The substitution $t=\\ln x$ (for $x>0$) converts a Cauchy–Euler equation into a constant-coefficient equation in $t$. This explains why the same three root patterns appear, with logarithms taking the role of the extra factor in the repeated-root case.

You can solve the standard Cauchy–Euler form directly using $y=x^m$ without performing this substitution.

## 8. Common mistakes

- Trying $y=e^{mx}$ instead of $y=x^m$ in the direct method.
- Forgetting the factor $m(m-1)$ in the second derivative.
- Using $x^m(C_1+C_2x)$ for a repeated root instead of the logarithm.
- Forgetting the logarithm inside sine and cosine for complex roots.
- Ignoring the domain: formulas are considered on an interval that does not cross $x=0$.

## 9. Practice questions

1. Solve $x^2y''-5xy'+6y=0$, for $x>0$.
2. Solve $x^2y''-xy'+y=0$, for $x>0$.
3. Solve $x^2y''+3xy'+5y=0$, for $x>0$.
4. Explain why the trial $y=x^m$ is suitable for this equation.

### Answer check

1. Auxiliary roots 2 and 3; $y=C_1x^2+C_2x^3$.
2. Repeated root 1; $y=x(C_1+C_2\\ln x)$.
3. Roots $-1\\pm2i$; $y=x^{-1}[C_1\\cos(2\\ln x)+C_2\\sin(2\\ln x)]$.
4. Each derivative produces a power of $x$ that, after multiplication by its matching coefficient, has the same factor $x^m$.

## 10. Exam-style questions

**2 marks:** Write the standard form of a second-order Cauchy–Euler equation.

**3 marks:** Derive its auxiliary equation using the trial solution $y=x^m$.

**5 marks:** Solve a Cauchy–Euler equation and explain the complementary solution for the relevant root case.

## Quick revision

- Standard form: $ax^2y''+bxy'+cy=0$.
- Trial: $y=x^m$.
- Auxiliary equation: $am(m-1)+bm+c=0$.
- Distinct roots: two powers.
- Repeated root: add $\\ln|x|$.
- Complex roots: trigonometric functions of $\\ln|x|$.
