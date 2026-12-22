# Lesson 50 — Unit IV Complete Revision

## 1. Unit map

Unit IV numerical analysis contains four broad groups:

1. **Interpolation:** estimate a missing function value from tabulated data.
2. **Root finding:** solve \(f(x)=0\).
3. **Linear systems:** solve several simultaneous equations approximately.
4. **Initial-value ODEs:** estimate the solution of a differential equation from initial data.

## 2. Interpolation

### Finite differences

For equally spaced data with spacing \(h\):

$$
\Delta y_i=y_{i+1}-y_i
$$

$$
\Delta^2y_i=\Delta y_{i+1}-\Delta y_i
$$

Higher differences are formed in the same way.

### Newton forward

Use near the beginning of an equally spaced table:

$$
y=y_0+u\Delta y_0+
\frac{u(u-1)}{2!}\Delta^2y_0+\cdots
$$

where \(u=(x-x_0)/h\).

### Newton backward

Use near the end of an equally spaced table:

$$
y=y_n+u\nabla y_n+
\frac{u(u+1)}{2!}\nabla^2y_n+\cdots
$$

where \(u=(x-x_n)/h\), and \(\nabla\) denotes backward differences.

### Lagrange

Use for distinct, possibly unequally spaced points:

$$
P(x)=\sum_{i=0}^{n}y_i
\prod_{\substack{j=0\\j\ne i}}^{n}
\frac{x-x_j}{x_i-x_j}
$$

Every denominator must be nonzero, so the \(x_i\) values must be distinct.

## 3. Root-finding methods

### Fixed-point iteration

Rewrite \(f(x)=0\) as \(x=g(x)\), then iterate:

$$
x_{n+1}=g(x_n)
$$

A common local convergence condition near a fixed point is \(|g'(x)|<1\).

### Bisection

$$
m=\frac{a+b}{2}
$$

Keep the half-interval where the continuous function changes sign. After \(n\) bisections, the interval width is:

$$
\frac{b-a}{2^n}
$$

The midpoint error is at most half that width.

### Secant

$$
x_{n+1}=x_n-
f(x_n)\frac{x_n-x_{n-1}}{f(x_n)-f(x_{n-1})}
$$

It uses two previous approximations and does not require an explicit derivative.

### Newton–Raphson

$$
x_{n+1}=x_n-\frac{f(x_n)}{f'(x_n)}
$$

It can converge rapidly near a simple root with a suitable starting value, but may fail if the derivative is zero or the starting value is unsuitable.

## 4. Simultaneous linear equations

For each equation, isolate its diagonal variable.

### Jacobi

Every new variable uses only values from iteration \(k\):

$$
x_i^{(k+1)}=
\frac{1}{a_{ii}}
\left(b_i-\sum_{j\ne i}a_{ij}x_j^{(k)}\right)
$$

### Gauss–Seidel

Use new values as soon as they are calculated:

$$
x_i^{(k+1)}=
\frac{1}{a_{ii}}
\left(
b_i-\sum_{j<i}a_{ij}x_j^{(k+1)}
-\sum_{j>i}a_{ij}x_j^{(k)}
\right)
$$

Strict diagonal dominance is a useful sufficient condition for convergence of both methods.

## 5. Numerical solution of IVPs

Given:

$$
y'=f(x,y),\qquad y(x_0)=y_0
$$

### Picard

$$
y_{n+1}(x)=y_0+\int_{x_0}^{x}f(t,y_n(t))\,dt
$$

Start with \(y_0(x)=y_0\). The subscript here labels an approximation function.

### Taylor

$$
y(x_0+h)=y_0+hy'_0+
\frac{h^2}{2!}y''_0+
\frac{h^3}{3!}y'''_0+\cdots
$$

Find derivatives by differentiating the ODE and evaluate them at the current point.

### RK4

$$
k_1=hf(x_n,y_n)
$$

$$
k_2=hf(x_n+h/2,y_n+k_1/2)
$$

$$
k_3=hf(x_n+h/2,y_n+k_2/2)
$$

$$
k_4=hf(x_n+h,y_n+k_3)
$$

$$
y_{n+1}=y_n+\frac{k_1+2k_2+2k_3+k_4}{6}
$$

## 6. High-value comparisons

| Methods | Main difference |
|---|---|
| Forward vs backward interpolation | Beginning vs end of equally spaced table |
| Newton vs Lagrange interpolation | Equal spacing formula vs general distinct nodes |
| Bisection vs Newton–Raphson | Bracketed and reliable vs often faster but sensitive |
| Secant vs Newton–Raphson | No derivative required vs derivative required |
| Jacobi vs Gauss–Seidel | Old values only vs immediate reuse |
| Picard vs Taylor | Integral iteration vs derivative expansion |
| Taylor vs RK4 | Higher derivatives vs four function evaluations |

## 7. Common exam errors

- Using forward differences near the end of a table without checking the location.
- Forgetting to calculate the common interval \(h\).
- Applying bisection without a sign change.
- Omitting the derivative in Newton–Raphson.
- Using old values in a Gauss–Seidel calculation.
- Confusing Picard's approximation functions with numerical values.
- Omitting factorials in Taylor's formula.
- Mixing RK4 conventions for the \(k_i\) values.

## 8. Self-check questions

1. What is the first forward difference?
2. What is the value of \(u\) in Newton forward interpolation?
3. Which root method guarantees a shrinking bracket under its usual assumptions?
4. Which root method uses two previous approximations?
5. What is a sufficient convergence condition for fixed-point iteration near a fixed point?
6. Which iterative linear-system method uses the latest available values?
7. What integral equation is used by Picard's method?
8. What does the fourth order of RK4 describe?

### Answers

1. \(\Delta y_i=y_{i+1}-y_i\).
2. \(u=(x-x_0)/h\).
3. Bisection.
4. Secant.
5. \(|g'(x)|<1\) in a suitable neighbourhood.
6. Gauss–Seidel.
7. \(y(x)=y_0+\int_{x_0}^{x}f(t,y(t))dt\).
8. Its global error is generally \(O(h^4)\) over a fixed interval under standard smoothness assumptions.

---

**Final checklist:** Can you build a difference table, choose an interpolation formula, carry out root iterations, update a linear system, and perform one RK4 step without looking at the notes? If yes, you have covered the central computational skills of Unit IV.
