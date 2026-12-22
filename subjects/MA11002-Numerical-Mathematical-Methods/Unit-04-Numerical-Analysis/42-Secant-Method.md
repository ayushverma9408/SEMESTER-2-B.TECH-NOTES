# Lesson 42 — Secant Method

## 1. What is the secant method?

The secant method is a numerical method for solving

$$
f(x)=0.
$$

It uses two previous approximations to construct a straight line (a secant) through the corresponding points on the graph. The point where this line crosses the \(x\)-axis becomes the next approximation.

Unlike Newton–Raphson, the secant method does not require an explicit derivative.

## 2. Deriving the iteration formula

Suppose the two current approximations are \(x_{n-1}\) and \(x_n\).

The corresponding points are

$$
(x_{n-1},f(x_{n-1})),\qquad
(x_n,f(x_n)).
$$

The slope of the secant line is

$$
m=\frac{f(x_n)-f(x_{n-1})}{x_n-x_{n-1}}.
$$

At the point where this line meets the \(x\)-axis, the function value on the line is zero. Using the point-slope equation and solving for the intercept gives

$$
\boxed{
x_{n+1}=x_n-
\frac{f(x_n)(x_n-x_{n-1})}
{f(x_n)-f(x_{n-1})}.
}
$$

The denominator must not be zero.

## 3. Worked example

Use the secant method to approximate a root of

$$
f(x)=x^2-2
$$

starting with

$$
x_0=1,\qquad x_1=2.
$$

### Step 1: Calculate function values

$$
f(1)=-1,\qquad f(2)=2.
$$

### Step 2: Find the next approximation

Use

$$
x_2=x_1-
\frac{f(x_1)(x_1-x_0)}
{f(x_1)-f(x_0)}.
$$

Substitute:

$$
x_2=2-\frac{2(2-1)}{2-(-1)}
=2-\frac23.
$$

Therefore,

$$
x_2=1.333333.
$$

### Step 3: Continue

Using \(x_1=2\) and \(x_2=1.333333\),

$$
x_3\approx1.4.
$$

Using \(x_2=1.333333\) and \(x_3=1.4\),

$$
x_4\approx1.414634.
$$

Further iterations approach

$$
\sqrt2\approx1.414214.
$$

### Iteration table

| \(n\) | \(x_n\) |
|---:|---:|
| 0 | 1.000000 |
| 1 | 2.000000 |
| 2 | 1.333333 |
| 3 | 1.400000 |
| 4 | 1.414634 |
| 5 | 1.414211 |

Small differences in the final digits can occur if intermediate values are rounded.

## 4. Stopping rule

A common stopping condition is

$$
|x_{n+1}-x_n|<\varepsilon,
$$

where \(\varepsilon\) is the required tolerance.

You may also check whether \(|f(x_{n+1})|\) is sufficiently small. Always follow the stopping condition stated in the question.

## 5. Secant method versus bisection

| Feature | Bisection | Secant |
|---|---|---|
| Starting information | Interval endpoints | Two initial approximations |
| Derivative required | No | No |
| Sign change required initially | Yes, for the standard guarantee | Not necessarily |
| Main idea | Repeatedly halve an interval | Use a secant-line intercept |
| Convergence guarantee | Guaranteed under continuity and sign change | Not guaranteed for every starting pair |

The secant method is often faster, but it can behave poorly for unsuitable starting values.

## 6. Common mistakes

1. Reversing the order of terms in only part of the formula.
2. Using the same approximation twice.
3. Forgetting to update the pair of previous approximations.
4. Dividing by zero when the two function values are equal.
5. Assuming the secant method always converges.

## 7. Practice questions

1. How many initial approximations does the secant method need?
2. Does it require calculating \(f'(x)\)?
3. Write the secant iteration formula.
4. What happens if \(f(x_n)-f(x_{n-1})=0\)?
5. State one difference between bisection and secant methods.

### Answer check

1. Two.
2. No.
3. \(x_{n+1}=x_n-\dfrac{f(x_n)(x_n-x_{n-1})}{f(x_n)-f(x_{n-1})}\).
4. The iteration formula is undefined; a different pair or method is needed.
5. Bisection keeps a sign-changing interval; secant uses a line through two approximate points.

## 8. Quick revision

- Start with two approximations.
- Draw the secant through their graph points.
- Use its \(x\)-intercept as the next approximation.
- No derivative is needed.
- Convergence is not guaranteed for every starting pair.

**Next:** Newton–Raphson, which uses the tangent line and the derivative.
