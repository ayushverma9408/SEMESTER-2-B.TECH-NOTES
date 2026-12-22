# Lesson 43 — Newton–Raphson Method

## 1. What is the Newton–Raphson method?

Newton–Raphson is an iterative method for finding a root of

$$
f(x)=0.
$$

It starts with an initial approximation and repeatedly uses the tangent to the curve to obtain a better estimate.

The method can converge very quickly when the starting value is suitable and the function behaves well near the root.

## 2. Derivation of the formula

Suppose the current approximation is \(x_n\). The tangent line to \(y=f(x)\) at this point is

$$
y-f(x_n)=f'(x_n)(x-x_n).
$$

At the tangent's intersection with the \(x\)-axis, put \(y=0\):

$$
-f(x_n)=f'(x_n)(x_{n+1}-x_n).
$$

Solving for the next approximation gives

$$
\boxed{x_{n+1}=x_n-\frac{f(x_n)}{f'(x_n)}.}
$$

The derivative \(f'(x_n)\) must not be zero.

## 3. Worked example

Find an approximate value of \(\sqrt2\) by solving

$$
f(x)=x^2-2=0.
$$

Choose the initial approximation

$$
x_0=1.5.
$$

### Step 1: Differentiate

$$
f'(x)=2x.
$$

### Step 2: Write the iteration formula

$$
x_{n+1}=x_n-\frac{x_n^2-2}{2x_n}.
$$

### Step 3: Calculate the iterations

For \(x_0=1.5\),

$$
\begin{aligned}
x_1
&=1.5-\frac{1.5^2-2}{2(1.5)}\\
&=1.5-\frac{0.25}{3}\\
&=1.4166667.
\end{aligned}
$$

Next,

$$
x_2=1.4166667-
\frac{1.4166667^2-2}{2(1.4166667)}
\approx1.4142157.
$$

One more iteration gives approximately

$$
x_3\approx1.4142136.
$$

Hence,

$$
\boxed{\sqrt2\approx1.414214.}
$$

## 4. Stopping rule

A common stopping rule is

$$
|x_{n+1}-x_n|<\varepsilon.
$$

You may also check the residual

$$
|f(x_{n+1})|.
$$

A small change between successive approximations is useful, but it should not be confused with a proof that the answer is accurate in every situation. Use the tolerance and number of decimal places requested in the problem.

## 5. Geometric interpretation

At each iteration:

1. Start at \(x_n\) on the horizontal axis.
2. Move vertically to the curve \(y=f(x)\).
3. Draw the tangent at that point.
4. The tangent meets the horizontal axis at \(x_{n+1}\).
5. Repeat using the new approximation.

This tangent-line construction explains the iteration formula.

## 6. Convergence and limitations

Newton–Raphson often converges rapidly near a simple root, but it is sensitive to the initial guess.

Possible difficulties include:
- \(f'(x_n)=0\), making the formula undefined;
- a very small derivative, causing a very large step;
- an unsuitable starting value;
- oscillation or divergence.

A common local convergence result applies near a simple root when the function is sufficiently smooth and the initial guess is close enough.

## 7. Comparison of three root-finding methods

| Feature | Bisection | Secant | Newton–Raphson |
|---|---|---|---|
| Initial values | Two endpoints | Two guesses | One guess |
| Derivative needed | No | No | Yes |
| Uses | Midpoint | Secant line | Tangent line |
| Guaranteed convergence under standard conditions | Yes | No | No |
| Typical speed near a suitable root | Linear | Superlinear | Quadratic |

These speed descriptions are typical local behaviour, not guarantees for arbitrary starting values.

## 8. Common mistakes

1. Forgetting to differentiate the function.
2. Substituting \(f'(x_n)\) incorrectly.
3. Using \(x_{n+1}=x_n+f/f'\) instead of subtracting.
4. Rounding too early.
5. Ignoring a zero or very small derivative.
6. Failing to state the initial guess.

## 9. Practice questions

1. Write the Newton–Raphson iteration formula.
2. Which geometric object is used to obtain the next approximation?
3. How many initial guesses are normally needed?
4. What problem occurs if \(f'(x_n)=0\)?
5. Find the derivative of \(f(x)=x^3-4x+1\).

### Answer check

1. \(x_{n+1}=x_n-f(x_n)/f'(x_n)\).
2. The tangent line.
3. One.
4. The iteration formula is undefined.
5. \(f'(x)=3x^2-4\).

## 10. Quick revision

- Differentiate \(f(x)\).
- Start with \(x_0\).
- Apply \(x_{n+1}=x_n-f(x_n)/f'(x_n)\).
- Repeat until the required tolerance is reached.
- Check that the derivative is not zero or dangerously small.

**Next:** Gauss–Jacobi iteration for solving simultaneous linear equations.
