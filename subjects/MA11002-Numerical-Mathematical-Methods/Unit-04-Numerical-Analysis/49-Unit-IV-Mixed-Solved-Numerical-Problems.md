# Lesson 49 — Mixed Solved Numerical Problems

This lesson helps you identify which numerical method a question is asking for and apply it without mixing formulas.

## 1. Finite differences

Given equally spaced values:

| \(x\) | 0 | 1 | 2 | 3 |
|---|---:|---:|---:|---:|
| \(y\) | 1 | 2 | 5 | 10 |

First differences are:

$$
\Delta y: 1,\ 3,\ 5
$$

Second differences are:

$$
\Delta^2y: 2,\ 2
$$

Since the second differences are constant, the data fit a quadratic polynomial.

## 2. Newton forward interpolation

Use this when the required \(x\) is near the beginning of an equally spaced table.

$$
y(x)=y_0+u\Delta y_0+
\frac{u(u-1)}{2!}\Delta^2y_0+\cdots
$$

where \(u=(x-x_0)/h\), and \(h\) is the common spacing.

For the table above, estimate \(y(0.5)\). Here \(u=0.5\), \(y_0=1\), \(\Delta y_0=1\), and \(\Delta^2y_0=2\).

$$
y(0.5)=1+0.5(1)+\frac{0.5(-0.5)}{2}(2)
$$

$$
\boxed{y(0.5)=1.25}
$$

## 3. Lagrange interpolation

Use Lagrange interpolation when the \(x\)-values are not equally spaced, or when you want a direct polynomial formula.

For points \((0,1),(1,2),(2,5)\):

$$
P(x)=1\frac{(x-1)(x-2)}{(0-1)(0-2)}
+2\frac{(x-0)(x-2)}{(1-0)(1-2)}
+5\frac{(x-0)(x-1)}{(2-0)(2-1)}
$$

Simplifying gives:

$$
P(x)=x^2+1
$$

Therefore \(P(0.5)=1.25\).

## 4. Root finding: bisection

Find a root of \(f(x)=x^2-2\) in \([1,2]\).

The endpoint values have opposite signs:

$$
f(1)=-1,\qquad f(2)=2
$$

First midpoint:

$$
m_1=\frac{1+2}{2}=1.5,\qquad f(1.5)=0.25
$$

The root is in \([1,1.5]\), because \(f(1)\) is negative and \(f(1.5)\) is positive.

Second midpoint:

$$
m_2=\frac{1+1.5}{2}=1.25
$$

Continue by keeping the half-interval with a sign change. Bisection is reliable when the function is continuous and the initial endpoint values have opposite signs.

## 5. Root finding: Newton–Raphson

For \(f(x)=x^2-2\), the derivative is \(f'(x)=2x\). The iteration is:

$$
x_{n+1}=x_n-\frac{x_n^2-2}{2x_n}
$$

Starting with \(x_0=1.5\):

$$
x_1=1.5-\frac{2.25-2}{3}
=1.4166667
$$

One more iteration:

$$
x_2=1.4166667-
\frac{(1.4166667)^2-2}{2(1.4166667)}
\approx1.4142157
$$

## 6. Linear systems: Jacobi and Gauss–Seidel

For a system, first isolate each variable. Then remember the update rule:

- Jacobi: use only values from the previous iteration.
- Gauss–Seidel: use newly computed values immediately.

For example:

$$
4x+y=9,\qquad x+3y=7
$$

Rearrange:

$$
x=\frac{9-y}{4},\qquad y=\frac{7-x}{3}
$$

With \(x^{(0)}=y^{(0)}=0\), one Jacobi iteration gives:

$$
x^{(1)}=2.25,\qquad y^{(1)}=2.333333
$$

One Gauss–Seidel iteration, calculating \(x\) first, gives:

$$
x^{(1)}=2.25,\qquad
y^{(1)}=\frac{7-2.25}{3}=1.583333
$$

The difference comes from the immediate reuse of the new \(x\).

## 7. Initial-value ODE methods

Consider:

$$
y'=x+y,\qquad y(0)=1,\qquad h=0.1
$$

### Picard

Start with \(y_0(x)=1\), then:

$$
y_1(x)=1+\int_0^x(t+1)\,dt
=1+x+\frac{x^2}{2}
$$

### Taylor

At the initial point:

$$
y'_0=1,\quad y''_0=2,\quad
y'''_0=2,\quad y''''_0=2
$$

The fourth-degree Taylor estimate is:

$$
y(0.1)\approx1+0.1+\frac{0.1^2(2)}{2!}
+\frac{0.1^3(2)}{3!}
+\frac{0.1^4(2)}{4!}
$$

$$
\boxed{y(0.1)\approx1.1103417}
$$

### RK4

The four increments are:

$$
k_1=0.1,\quad k_2=0.11,\quad
k_3=0.1105,\quad k_4=0.12105
$$

Thus:

$$
y_1=1+\frac{k_1+2k_2+2k_3+k_4}{6}
$$

$$
\boxed{y(0.1)\approx1.1103417}
$$

## 8. How to choose the method

| Clue in the question | Suitable method |
|---|---|
| Estimate a value from equally spaced data near the start | Newton forward |
| Estimate near the end of equally spaced data | Newton backward |
| Unequal \(x\)-values | Lagrange interpolation |
| Root in a sign-changing interval | Bisection |
| Root and derivative are available | Newton–Raphson |
| Simultaneous linear equations, old values only | Jacobi |
| Simultaneous linear equations, immediate updates | Gauss–Seidel |
| ODE; repeated integral substitutions requested | Picard |
| ODE; derivatives at the starting point requested | Taylor |
| ODE; four slopes \(k_1,k_2,k_3,k_4\) requested | RK4 |

## 9. Practice

1. Which interpolation formula is preferred for unequal intervals?
2. What condition makes a bisection interval valid for a continuous function?
3. Which method immediately reuses updated variables: Jacobi or Gauss–Seidel?
4. What does the \(h\) represent in RK4?
5. Why can Newton–Raphson fail with an unsuitable starting value?

### Answers

1. Lagrange interpolation.
2. The function values at the two endpoints must have opposite signs (or an endpoint is already a root).
3. Gauss–Seidel.
4. The step size in the independent variable.
5. The derivative may be zero or very small, or the iteration may move away from the desired root.

---

**Revision point:** Identify the data type and the required output first—interpolated value, root, linear-system solution, or ODE value—then select the method.
