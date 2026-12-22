# Lesson 41 — Bisection Method

## 1. What is the bisection method?

The bisection method is a numerical method for finding a root of

$$
f(x)=0.
$$

It repeatedly halves an interval that contains a root. At every step, it keeps the half-interval in which the function changes sign.

The method is reliable when the function is continuous and the initial interval has opposite signs at its endpoints.

## 2. Condition for using the method

Choose an interval \([a,b]\) such that

$$
\boxed{f(a)f(b)<0.}
$$

If \(f\) is continuous on \([a,b]\), this sign change guarantees at least one root inside the interval.

A sign change is a sufficient condition, not a necessary one. Some roots do not cause a sign change, such as a repeated root.

## 3. Bisection formula

The midpoint of the current interval is

$$
\boxed{c=\frac{a+b}{2}.}
$$

Now evaluate \(f(c)\).

- If \(f(c)=0\), the root has been found exactly.
- If \(f(a)f(c)<0\), keep \([a,c]\).
- Otherwise, keep \([c,b]\).

Repeat the process with the new interval.

## 4. Worked example

Find an approximate root of

$$
f(x)=x^3-x-2
$$

using the interval \([1,2]\).

### Step 1: Check the interval

$$
f(1)=1-1-2=-2,
$$

$$
f(2)=8-2-2=4.
$$

Therefore,

$$
f(1)f(2)=(-2)(4)<0.
$$

Since the function is continuous, a root lies between 1 and 2.

### Step 2: Calculate midpoints

First midpoint:

$$
c_1=\frac{1+2}{2}=1.5.
$$

$$
f(1.5)=1.5^3-1.5-2=-0.125.
$$

Both \(f(1)\) and \(f(1.5)\) are negative, so keep \([1.5,2]\).

Second midpoint:

$$
c_2=\frac{1.5+2}{2}=1.75.
$$

$$
f(1.75)=1.75^3-1.75-2=1.609375.
$$

The sign changes between 1.5 and 1.75, so keep \([1.5,1.75]\).

Third midpoint:

$$
c_3=\frac{1.5+1.75}{2}=1.625.
$$

$$
f(1.625)=1.625^3-1.625-2\approx0.666016.
$$

Keep \([1.5,1.625]\).

### Iteration table

| Iteration | \(a\) | \(b\) | Midpoint \(c\) | Sign of \(f(c)\) |
|---:|---:|---:|---:|---|
| 1 | 1.0000 | 2.0000 | 1.5000 | Negative |
| 2 | 1.5000 | 2.0000 | 1.7500 | Positive |
| 3 | 1.5000 | 1.7500 | 1.6250 | Positive |
| 4 | 1.5000 | 1.6250 | 1.5625 | Positive |
| 5 | 1.5000 | 1.5625 | 1.53125 | Negative |

The interval keeps shrinking around the root.

## 5. Error and stopping rule

After \(n\) bisections, the interval width is

$$
\boxed{\frac{b_0-a_0}{2^n},}
$$

where \(a_0,b_0\) are the original endpoints.

Since the midpoint is used as the approximation, its error is at most half the current interval width:

$$
\boxed{|c_n-\alpha|\leq\frac{b_0-a_0}{2^{n+1}}.}
$$

Here \(\alpha\) is the actual root.

Stop when the interval width or error bound is below the tolerance required by the question.

## 6. Advantages and limitations

**Advantages**
- Simple to understand and implement.
- Guaranteed to converge when the continuity and sign-change conditions hold.
- Does not require derivatives.

**Limitations**
- Convergence is relatively slow.
- A valid starting interval is needed.
- It may fail to detect a root if there is no sign change at the endpoints.

## 7. Common mistakes

1. Starting without checking the endpoint signs.
2. Keeping the wrong half-interval.
3. Using the old interval after an iteration.
4. Confusing interval width with midpoint error.
5. Claiming the method works without the continuity assumption.

## 8. Practice questions

1. What condition is normally checked at the initial endpoints?
2. Write the midpoint formula.
3. What theorem guarantees a root when a continuous function changes sign?
4. If the original interval has width 8, what is its width after three bisections?
5. Does bisection require the derivative of the function?

### Answer check

1. \(f(a)f(b)<0\).
2. \(c=(a+b)/2\).
3. The Intermediate Value Theorem.
4. \(8/2^3=1\).
5. No.

## 9. Quick revision

- Check continuity and opposite endpoint signs.
- Calculate the midpoint.
- Keep the half-interval with a sign change.
- Repeat until the required accuracy is reached.
- After \(n\) steps, the interval width is the original width divided by \(2^n\).

**Next:** the secant method, which uses two previous approximations and does not require a derivative.
