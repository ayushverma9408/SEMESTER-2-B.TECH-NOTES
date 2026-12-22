# Lesson 44 — Gauss–Jacobi Iteration Method

## 1. What problem does the method solve?

The Gauss–Jacobi method is an iterative numerical method for solving a system of linear equations.

A general system can be written as

$$
\begin{aligned}
a_{11}x_1+a_{12}x_2+\cdots+a_{1n}x_n&=b_1,\\
a_{21}x_1+a_{22}x_2+\cdots+a_{2n}x_n&=b_2,\\
&\vdots\\
a_{n1}x_1+a_{n2}x_2+\cdots+a_{nn}x_n&=b_n.
\end{aligned}
$$

Instead of solving all equations by direct elimination, Jacobi iteration generates a sequence of approximate solution vectors.

## 2. Rearrange each equation

Rearrange the system so that each equation expresses one variable in terms of the others.

For a three-variable system, the form is

$$
\begin{aligned}
x&=g_1(y,z),\\
y&=g_2(x,z),\\
z&=g_3(x,y).
\end{aligned}
$$

The Jacobi rule uses **only values from the previous iteration** on the right-hand sides.

Thus,

$$
\begin{aligned}
x^{(k+1)}&=g_1(y^{(k)},z^{(k)}),\\
y^{(k+1)}&=g_2(x^{(k)},z^{(k)}),\\
z^{(k+1)}&=g_3(x^{(k)},y^{(k)}).
\end{aligned}
$$

The superscript \(k\) denotes the iteration number.

## 3. Worked example

Solve the system approximately using Gauss–Jacobi iteration:

$$
\begin{aligned}
10x-y+2z&=6,\\
-x+11y-z&=22,\\
2x-y+10z&=-10.
\end{aligned}
$$

Take the initial approximation

$$
x^{(0)}=0,\quad y^{(0)}=0,\quad z^{(0)}=0.
$$

### Step 1: Rearrange the equations

From the first equation,

$$
x=\frac{6+y-2z}{10}.
$$

From the second equation,

$$
y=\frac{22+x+z}{11}.
$$

From the third equation,

$$
z=\frac{-10-2x+y}{10}.
$$

### Step 2: Write Jacobi iteration equations

$$
\begin{aligned}
x^{(k+1)}&=\frac{6+y^{(k)}-2z^{(k)}}{10},\\
y^{(k+1)}&=\frac{22+x^{(k)}+z^{(k)}}{11},\\
z^{(k+1)}&=\frac{-10-2x^{(k)}+y^{(k)}}{10}.
\end{aligned}
$$

All three new values are calculated using the old values.

### Step 3: First iteration

Use \((x^{(0)},y^{(0)},z^{(0)})=(0,0,0)\):

$$
x^{(1)}=\frac{6}{10}=0.6,
$$

$$
y^{(1)}=\frac{22}{11}=2,
$$

$$
z^{(1)}=\frac{-10}{10}=-1.
$$

Therefore,

$$
(x^{(1)},y^{(1)},z^{(1)})=(0.6,2,-1).
$$

### Step 4: Second iteration

Use only the values from iteration 1:

$$
x^{(2)}=\frac{6+2-2(-1)}{10}=1,
$$

$$
y^{(2)}=\frac{22+0.6-1}{11}\approx1.963636,
$$

$$
z^{(2)}=\frac{-10-2(0.6)+2}{10}=-0.92.
$$

Thus,

$$
(x^{(2)},y^{(2)},z^{(2)})
\approx(1,1.963636,-0.92).
$$

### Iteration summary

| Iteration | \(x\) | \(y\) | \(z\) |
|---:|---:|---:|---:|
| 0 | 0.000000 | 0.000000 | 0.000000 |
| 1 | 0.600000 | 2.000000 | -1.000000 |
| 2 | 1.000000 | 1.963636 | -0.920000 |

Continue in the same way until the values change by less than the required tolerance.

## 4. Convergence condition

A common sufficient condition for convergence is **strict diagonal dominance** in every row:

$$
\boxed{
|a_{ii}|>\sum_{j\ne i}|a_{ij}|
}
$$

In words, the absolute value of each diagonal coefficient must be greater than the sum of the absolute values of the other coefficients in that row.

For the example:

- Row 1: \(10>1+2\).
- Row 2: \(11>1+1\).
- Row 3: \(10>2+1\).

So the coefficient matrix is strictly diagonally dominant, which guarantees convergence of Jacobi iteration for this system.

This is a sufficient condition; some systems can converge even when it is not satisfied.

## 5. Stopping rule

A common stopping rule is to check the largest change among the variables:

$$
\boxed{
\max\left(
|x^{(k+1)}-x^{(k)}|,
|y^{(k+1)}-y^{(k)}|,
|z^{(k+1)}-z^{(k)}|
\right)<\varepsilon.
}
$$

The tolerance \(\varepsilon\) is specified by the question or chosen according to the required accuracy.

You can also substitute the approximate values into the original equations and check the residuals.

## 6. Jacobi versus Gauss–Seidel

| Feature | Gauss–Jacobi | Gauss–Seidel |
|---|---|---|
| Values used during an iteration | Only previous iteration | Latest available values |
| Updates | All variables calculated from old vector | Variables updated one by one |
| Implementation | Straightforward and easy to parallelize | Uses new values immediately |
| Convergence | Depends on the system | Often faster, but still system-dependent |

**Important distinction:** In Jacobi, when calculating \(y^{(k+1)}\), use \(x^{(k)}\), not the newly calculated \(x^{(k+1)}\).

## 7. Common mistakes

1. Using a newly calculated variable in the same iteration.
2. Making a sign error while rearranging an equation.
3. Forgetting to write the initial approximation.
4. Rounding intermediate values too aggressively.
5. Claiming diagonal dominance is necessary; it is a sufficient convergence condition.

## 8. Practice questions

1. What type of equations does the Gauss–Jacobi method solve?
2. Which iteration's values are used on the right-hand side?
3. State the strict diagonal dominance condition.
4. What is the key difference between Jacobi and Gauss–Seidel?
5. For the row \(8x-2y+z=5\), does the diagonal coefficient satisfy strict diagonal dominance?

### Answer check

1. A system of simultaneous linear equations.
2. Only the previous iteration's values.
3. \(|a_{ii}|>\sum_{j\ne i}|a_{ij}|\) for every row.
4. Jacobi uses only old values; Gauss–Seidel uses newly updated values as soon as they are available.
5. Yes, because \(8>2+1\).

## 9. Quick revision

- Rearrange each equation to isolate one variable.
- Choose initial values.
- Calculate every new variable using only the previous iteration.
- Check convergence conditions and stopping tolerance.
- Do not accidentally turn Jacobi into Gauss–Seidel by using fresh values.

**Next:** Gauss–Seidel iteration, followed by numerical methods for ordinary differential equations.
