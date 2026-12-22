# Lesson 48 — Fourth-Order Runge–Kutta (RK4) Method

## 1. Why use Runge–Kutta?

For an initial-value problem,

$$
\frac{dy}{dx}=f(x,y),\qquad y(x_0)=y_0
$$

Euler's method uses only the slope at the beginning of a step. This can give a relatively large error.

The fourth-order Runge–Kutta method (RK4) samples the slope four times within a step and combines those slopes using a weighted average. It is accurate for many ordinary differential equations without requiring us to calculate second, third, and fourth derivatives.

## 2. RK4 formula

Let \(h\) be the step size. Define:

$$
k_1=hf(x_n,y_n)
$$

$$
k_2=h f\left(x_n+\frac h2,\ y_n+\frac{k_1}{2}\right)
$$

$$
k_3=h f\left(x_n+\frac h2,\ y_n+\frac{k_2}{2}\right)
$$

$$
k_4=h f(x_n+h,\ y_n+k_3)
$$

Then update:

$$
\boxed{
y_{n+1}=y_n+\frac{k_1+2k_2+2k_3+k_4}{6}
}
$$

and:

$$
x_{n+1}=x_n+h
$$

**Important:** In these formulas, each \(k_i\) includes the factor \(h\). Some textbooks define slopes without multiplying by \(h\); do not mix the two conventions.

## 3. What do the four values represent?

- \(k_1\): slope estimate at the beginning of the interval, multiplied by \(h\).
- \(k_2\): estimate near the midpoint, using \(k_1\).
- \(k_3\): another midpoint estimate, now using \(k_2\).
- \(k_4\): estimate at the end of the interval, using \(k_3\).

The weights \(1,2,2,1\) give extra importance to the two midpoint estimates. Dividing by \(6\) makes the weights add to one.

## 4. Worked example

Use one RK4 step with \(h=0.1\) to estimate \(y(0.1)\) for:

$$
\frac{dy}{dx}=x+y,\qquad y(0)=1
$$

Here:

$$
f(x,y)=x+y,\quad x_0=0,\quad y_0=1,\quad h=0.1
$$

### Step 1: Calculate \(k_1\)

$$
k_1=0.1f(0,1)
=0.1(0+1)
=\boxed{0.1}
$$

### Step 2: Calculate \(k_2\)

$$
\begin{aligned}
k_2
&=0.1f\left(0.05,1+\frac{0.1}{2}\right)\\
&=0.1f(0.05,1.05)\\
&=0.1(1.10)
=\boxed{0.11}
\end{aligned}
$$

### Step 3: Calculate \(k_3\)

$$
\begin{aligned}
k_3
&=0.1f\left(0.05,1+\frac{0.11}{2}\right)\\
&=0.1f(0.05,1.055)\\
&=0.1(1.105)
=\boxed{0.1105}
\end{aligned}
$$

### Step 4: Calculate \(k_4\)

$$
\begin{aligned}
k_4
&=0.1f(0.1,1+0.1105)\\
&=0.1f(0.1,1.1105)\\
&=0.1(1.2105)
=\boxed{0.12105}
\end{aligned}
$$

### Step 5: Calculate the next value

$$
\begin{aligned}
y_1
&=1+\frac{0.1+2(0.11)+2(0.1105)+0.12105}{6}\\
&=1+\frac{0.66205}{6}\\
&=\boxed{1.1103417}
\end{aligned}
$$

Since \(x_1=x_0+h=0.1\):

$$
\boxed{y(0.1)\approx1.1103417}
$$

## 5. Order and error

RK4 is called a fourth-order method because its local truncation error per step is of order \(O(h^5)\). Over a fixed interval, under standard smoothness assumptions, its accumulated global error is of order \(O(h^4)\).

In simple terms, reducing the step size usually improves accuracy substantially, although it also increases the number of steps.

## 6. Taylor method versus RK4

| Feature | Taylor series method | RK4 |
|---|---|---|
| Main requirement | Higher derivatives | Function evaluations |
| Derivative work | May be lengthy | No repeated symbolic differentiation |
| Accuracy | Depends on retained Taylor terms | Fourth order |
| Typical use | When derivatives are easy to obtain | General-purpose IVP calculations |

## 7. Exam procedure

For each step:

1. Identify \(f(x,y)\), \(x_n\), \(y_n\), and \(h\).
2. Calculate \(k_1\).
3. Use \(k_1\) to calculate \(k_2\).
4. Use \(k_2\) to calculate \(k_3\).
5. Use \(k_3\) to calculate \(k_4\).
6. Substitute all four values into the weighted-average formula.
7. Update \(x\) and repeat if more steps are needed.

## 8. Common mistakes

- Forgetting the factor \(h\) in one or more \(k\)-values.
- Using \(k_1\) instead of \(k_2\) in the formula for \(k_3\).
- Using \(y_n+k_4\) instead of \(y_n+k_3\) when calculating \(k_4\).
- Forgetting the weights \(1,2,2,1\).
- Reporting \(y_{n+1}\) at the wrong \(x\)-coordinate.

## 9. Practice questions

1. Write all four RK4 intermediate formulas.
2. What is the weight pattern used in the final average?
3. For \(y'=x-y\), \(x_0=0\), \(y_0=1\), \(h=0.2\), calculate \(k_1\).
4. Why is RK4 often preferred to a Taylor method for a complicated \(f(x,y)\)?

### Quick answers

1. Use the four formulas in Section 2.
2. \(1:2:2:1\), with the weighted sum divided by \(6\).
3. \(k_1=0.2(0-1)=-0.2\).
4. RK4 needs function evaluations, whereas a Taylor method may require cumbersome higher derivatives.

---

**Revision point:** RK4 combines four slope estimates in the ratio \(1:2:2:1\). Always state which \(k\)-value convention you are using.
