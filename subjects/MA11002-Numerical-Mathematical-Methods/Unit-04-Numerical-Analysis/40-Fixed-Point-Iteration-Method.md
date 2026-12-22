# Lesson 40 — Fixed-Point Iteration Method

## 1. Why do we need numerical root-finding methods?

Some equations are difficult or impossible to solve exactly using elementary algebra.

For example, an equation may contain trigonometric, exponential, or complicated polynomial terms. Numerical methods generate successive approximations to a root.

A root of

$$
f(x)=0
$$

is a value of \(x\) that makes the function equal to zero.

## 2. Convert the equation into fixed-point form

A fixed point is a value \(\alpha\) satisfying

$$
\boxed{\alpha=g(\alpha).}
$$

To use fixed-point iteration, rearrange the equation \(f(x)=0\) into

$$
x=g(x).
$$

Then generate a sequence:

$$
\boxed{x_{n+1}=g(x_n).}
$$

Here:
- \(x_0\) is the initial guess;
- \(x_1\) is the next approximation;
- \(x_2\) is obtained by applying \(g\) again;
- the process continues until the approximations are sufficiently close.

**Important:** An equation can often be rearranged in more than one way. Not every rearrangement gives a convergent iteration.

## 3. Worked example

Use fixed-point iteration to solve

$$
x^2+x-2=0
$$

starting with \(x_0=0.5\).

### Step 1: Rearrange into \(x=g(x)\)

From

$$
x^2+x-2=0,
$$

we get

$$
x(x+1)=2.
$$

One possible rearrangement is

$$
\boxed{x=\frac{2}{x+1}.}
$$

Thus,

$$
g(x)=\frac{2}{x+1}.
$$

### Step 2: Write the iteration formula

$$
\boxed{x_{n+1}=\frac{2}{x_n+1}.}
$$

### Step 3: Calculate successive approximations

Start with \(x_0=0.5\).

$$
x_1=\frac{2}{0.5+1}=1.333333.
$$

Next,

$$
x_2=\frac{2}{1.333333+1}\approx0.857143.
$$

Then,

$$
x_3=\frac{2}{0.857143+1}\approx1.076923.
$$

Continuing:

| Iteration \(n\) | Approximation \(x_n\) |
|---:|---:|
| 0 | 0.500000 |
| 1 | 1.333333 |
| 2 | 0.857143 |
| 3 | 1.076923 |
| 4 | 0.962963 |
| 5 | 1.018868 |
| 6 | 0.990741 |

The values approach \(1\). The exact equation factors as

$$
(x+2)(x-1)=0,
$$

so \(x=1\) is indeed a root approached by this iteration.

## 4. How do we decide when to stop?

A common stopping rule is

$$
\boxed{|x_{n+1}-x_n|<\varepsilon,}
$$

where \(\varepsilon\) is a small positive tolerance chosen for the required accuracy.

For example, if \(\varepsilon=0.0001\), stop when two consecutive approximations differ by less than \(0.0001\).

Some questions instead specify a maximum number of iterations or ask for a fixed number of decimal places. Follow the question's instruction.

## 5. Convergence condition

A useful local condition is

$$
\boxed{|g'(x)|<1}
$$

throughout an interval around the fixed point, together with a suitable mapping of that interval into itself.

At the fixed point \(\alpha\), the condition

$$
|g'(\alpha)|<1
$$

indicates local convergence for a sufficiently close starting value under the usual differentiability assumptions.

If \(|g'(\alpha)|>1\), the fixed point is generally locally repelling for this iteration.

This is why choosing the rearrangement \(x=g(x)\) matters.

## 6. Exam algorithm

1. Write the given equation as \(x=g(x)\).
2. State the iteration formula \(x_{n+1}=g(x_n)\).
3. Substitute the initial guess to calculate \(x_1\).
4. Use each new value to calculate the next.
5. Keep enough decimal places during intermediate calculations.
6. Stop according to the requested tolerance or iteration count.
7. State the approximate root clearly.

## 7. Common mistakes

1. Using \(x_n\) instead of \(x_{n+1}\) on the left side of the iteration formula.
2. Changing the rearrangement midway through the calculation.
3. Rounding too early and accumulating avoidable error.
4. Assuming every rearrangement converges.
5. Forgetting to state the final approximate root and stopping accuracy.

## 8. Practice questions

1. What is a fixed point?
2. Write the general fixed-point iteration formula.
3. Rearrange \(x^2-3=0\) into one possible form \(x=g(x)\).
4. If \(g(x)=\cos x\), write the iteration formula.
5. State a common local convergence condition.
6. What does \(\varepsilon\) represent in the stopping rule?

### Answer check

1. A value \(\alpha\) satisfying \(\alpha=g(\alpha)\).
2. \(x_{n+1}=g(x_n)\).
3. One possible form is \(x=\sqrt{3}\), so \(g(x)=\sqrt{3}\) for the positive root; another iterative rearrangement may also be chosen and must be checked for convergence.
4. \(x_{n+1}=\cos(x_n)\).
5. \(|g'(\alpha)|<1\), with the usual local assumptions.
6. The chosen tolerance or allowed difference between consecutive approximations.

## 9. Quick revision

- Convert \(f(x)=0\) into \(x=g(x)\).
- Iterate \(x_{n+1}=g(x_n)\).
- Start from the given initial guess.
- Check convergence; the rearrangement matters.
- Stop using the tolerance specified in the question.

**Next:** bisection and secant methods for numerical root-finding.
