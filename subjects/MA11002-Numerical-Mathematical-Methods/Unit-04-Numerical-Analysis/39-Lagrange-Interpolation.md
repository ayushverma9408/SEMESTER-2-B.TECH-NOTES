# Lesson 39 — Lagrange Interpolation

## 1. Why do we need Lagrange interpolation?

Newton's forward and backward interpolation formulas require equally spaced input values.

But real data may have unequal spacing. For example:

| \(x\) | \(y\) |
|---:|---:|
| 1 | 1 |
| 2 | 4 |
| 4 | 16 |

The gaps are \(1\) and \(2\), so the inputs are not equally spaced.

Lagrange interpolation constructs a polynomial through the given data points without requiring equal spacing.

## 2. Lagrange interpolation formula

Suppose we are given \(n+1\) distinct data points:

$$
(x_0,y_0),(x_1,y_1),\ldots,(x_n,y_n).
$$

The interpolating polynomial is

$$
\boxed{
P_n(x)=\sum_{i=0}^{n}y_iL_i(x)
}
$$

where the Lagrange basis polynomial is

$$
\boxed{
L_i(x)=
\prod_{\substack{j=0\\j\ne i}}^{n}
\frac{x-x_j}{x_i-x_j}.
}
$$

The product means multiply one factor for every index \(j\), except \(j=i\).

### Why does this formula work?

At \(x=x_i\):
- \(L_i(x_i)=1\);
- every other basis polynomial \(L_j(x_i)=0\), when \(j\ne i\).

Therefore,

$$
P_n(x_i)=y_i.
$$

So the polynomial passes through every supplied data point.

## 3. Formula for three data points

For three points \((x_0,y_0)\), \((x_1,y_1)\), and \((x_2,y_2)\), the polynomial is

$$
\begin{aligned}
P_2(x)=&
y_0\frac{(x-x_1)(x-x_2)}
{(x_0-x_1)(x_0-x_2)}\\
&+y_1\frac{(x-x_0)(x-x_2)}
{(x_1-x_0)(x_1-x_2)}\\
&+y_2\frac{(x-x_0)(x-x_1)}
{(x_2-x_0)(x_2-x_1)}.
\end{aligned}
$$

This is often the most useful form for a short numerical problem.

## 4. Worked example

Find the interpolating polynomial through

$$
(1,1),\quad(2,4),\quad(4,16),
$$

and estimate the value at \(x=3\).

### Step 1: Write the data

$$
(x_0,y_0)=(1,1),\quad
(x_1,y_1)=(2,4),\quad
(x_2,y_2)=(4,16).
$$

### Step 2: Calculate the basis polynomials

For the first point:

$$
L_0(x)=\frac{(x-2)(x-4)}{(1-2)(1-4)}
=\frac{(x-2)(x-4)}{3}.
$$

For the second point:

$$
L_1(x)=\frac{(x-1)(x-4)}{(2-1)(2-4)}
=-\frac{(x-1)(x-4)}{2}.
$$

For the third point:

$$
L_2(x)=\frac{(x-1)(x-2)}{(4-1)(4-2)}
=\frac{(x-1)(x-2)}{6}.
$$

### Step 3: Form the polynomial

$$
P_2(x)=L_0(x)+4L_1(x)+16L_2(x).
$$

Substituting,

$$
\begin{aligned}
P_2(x)=&
\frac{(x-2)(x-4)}{3}
-2(x-1)(x-4)\\
&+\frac{8}{3}(x-1)(x-2).
\end{aligned}
$$

On simplification,

$$
\boxed{P_2(x)=x^2.}
$$

### Step 4: Estimate at \(x=3\)

$$
P_2(3)=3^2.
$$

Hence,

$$
\boxed{f(3)=9.}
$$

## 5. Important properties

1. The data points must have distinct \(x\)-values; otherwise a denominator becomes zero.
2. Equal spacing is not required.
3. With \(n+1\) distinct points, the Lagrange formula gives a polynomial of degree at most \(n\).
4. The interpolating polynomial passes through all given points.
5. Interpolation estimates values inside the data range; estimating far outside it is extrapolation and can be less reliable.

## 6. Which interpolation formula should you choose?

| Data situation | Suitable method |
|---|---|
| Equally spaced; estimate near beginning | Newton forward |
| Equally spaced; estimate near end | Newton backward |
| Unequally spaced inputs | Lagrange interpolation |

## 7. Common mistakes

1. Forgetting to omit the \(j=i\) factor in the product.
2. Reversing a denominator such as \(x_i-x_j\) without also changing the numerator sign.
3. Using repeated \(x\)-values.
4. Assuming the points must be equally spaced.
5. Stopping before substituting the requested \(x\)-value.

## 8. Practice questions

1. Does Lagrange interpolation require equally spaced inputs?
2. How many data points are needed for a quadratic interpolating polynomial in the general case?
3. What is \(L_i(x_i)\)?
4. What is \(L_j(x_i)\) when \(j\ne i\)?
5. Can two data points determine a straight-line interpolant?

### Answer check

1. No.
2. Three distinct data points.
3. \(1\).
4. \(0\).
5. Yes, provided their \(x\)-values are distinct.

## 9. Quick revision

- Lagrange interpolation handles unequal spacing.
- Build one basis polynomial for each data point.
- Multiply each basis polynomial by its corresponding \(y_i\).
- Add the terms to obtain the interpolating polynomial.
- Distinct input values are required.

**Next:** numerical solution of equations, beginning with fixed-point iteration.
