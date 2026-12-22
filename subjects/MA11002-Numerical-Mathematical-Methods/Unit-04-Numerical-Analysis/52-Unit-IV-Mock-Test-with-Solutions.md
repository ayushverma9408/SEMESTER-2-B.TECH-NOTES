# Lesson 52 — Unit IV Mock Test with Solutions

**Suggested time:** 90 minutes  
**Total marks:** 50

Attempt the questions before opening the solutions. Show iteration tables and intermediate calculations where needed.

## Section A — Short answers (5 × 2 = 10 marks)

1. Define the forward difference operator.
2. State when Newton backward interpolation is preferred.
3. Write the Newton–Raphson iteration formula.
4. State the main difference between Jacobi and Gauss–Seidel methods.
5. What is the order of the global error of RK4 over a fixed interval?

## Section B — Numerical problems (4 × 5 = 20 marks)

### Question 6 — Interpolation (5 marks)

For the data below, use Newton forward interpolation to estimate \(y(0.5)\).

| \(x\) | 0 | 1 | 2 |
|---|---:|---:|---:|
| \(y\) | 1 | 2 | 5 |

### Question 7 — Bisection (5 marks)

Perform two bisection iterations for \(f(x)=x^2-3\) on \([1,2]\). Give the two midpoints and the interval after each iteration.

### Question 8 — Gauss–Seidel (5 marks)

For the system:

$$
4x+y=9,\qquad x+3y=7
$$

use the starting values \(x^{(0)}=0,y^{(0)}=0\). Perform two Gauss–Seidel iterations, calculating \(x\) first.

### Question 9 — RK4 (5 marks)

For \(y'=x+y,\ y(0)=1\), perform one RK4 step with \(h=0.1\).

## Section C — Long answers (2 × 10 = 20 marks)

### Question 10 — Newton–Raphson (10 marks)

Use two Newton–Raphson iterations to approximate \(\sqrt{2}\), starting with \(x_0=1.5\). Show the formula and both iterates.

### Question 11 — Picard and Taylor (10 marks)

For \(y'=y,\ y(0)=1\):

a. Find the first two Picard approximations after the initial guess. (5 marks)

b. Write the Taylor expansion through the cubic term. (5 marks)

---

# Solutions and marking guide

## Section A

1. \(\Delta y_i=y_{i+1}-y_i\).
2. When the required point is near the end of an equally spaced data table.
3. \(x_{n+1}=x_n-f(x_n)/f'(x_n)\).
4. Jacobi uses only old iteration values; Gauss–Seidel immediately reuses newly calculated values.
5. \(O(h^4)\), under standard smoothness assumptions.

## Question 6 — Newton forward

The first differences are:

$$
\Delta y_0=2-1=1,\qquad
\Delta y_1=5-2=3
$$

The second difference is:

$$
\Delta^2y_0=3-1=2
$$

Here \(x_0=0\), \(h=1\), and:

$$
u=\frac{0.5-0}{1}=0.5
$$

Apply the formula:

$$
y=1+0.5(1)+
\frac{0.5(0.5-1)}{2}(2)
$$

$$
\boxed{y(0.5)=1.25}
$$

## Question 7 — Bisection

Initial interval: \([1,2]\).

$$
f(1)=-2,\qquad f(2)=1
$$

First midpoint:

$$
m_1=\frac{1+2}{2}=1.5
$$

$$
f(1.5)=2.25-3=-0.75
$$

The sign change is between \(1.5\) and \(2\), so the new interval is \([1.5,2]\).

Second midpoint:

$$
m_2=\frac{1.5+2}{2}=1.75
$$

$$
f(1.75)=3.0625-3=0.0625
$$

The sign change is now between \(1.5\) and \(1.75\).

**Answer:** Midpoints \(1.5,1.75\); final interval \([1.5,1.75]\).

## Question 8 — Gauss–Seidel

Rearrange:

$$
x=\frac{9-y}{4},\qquad
y=\frac{7-x}{3}
$$

Starting with \((0,0)\):

First iteration:

$$
x^{(1)}=\frac{9-0}{4}=2.25
$$

Use the new \(x^{(1)}\):

$$
y^{(1)}=\frac{7-2.25}{3}=1.583333
$$

Second iteration:

$$
x^{(2)}=\frac{9-1.583333}{4}=1.854167
$$

$$
y^{(2)}=\frac{7-1.854167}{3}=1.715278
$$

## Question 9 — RK4

Here \(f(x,y)=x+y\), \(h=0.1\), \(x_0=0\), \(y_0=1\).

$$
k_1=0.1(0+1)=0.1
$$

$$
k_2=0.1(0.05+1.05)=0.11
$$

$$
k_3=0.1(0.05+1.055)=0.1105
$$

$$
k_4=0.1(0.1+1.1105)=0.12105
$$

Therefore:

$$
y_1=1+\frac{0.1+2(0.11)+2(0.1105)+0.12105}{6}
$$

$$
\boxed{y(0.1)\approx1.1103417}
$$

## Question 10 — Newton–Raphson

To solve \(x^2-2=0\), take:

$$
f(x)=x^2-2,\qquad f'(x)=2x
$$

The iteration becomes:

$$
x_{n+1}=x_n-\frac{x_n^2-2}{2x_n}
$$

Starting with \(x_0=1.5\):

$$
x_1=1.5-\frac{1.5^2-2}{2(1.5)}
=1.4166667
$$

Second iteration:

$$
x_2=1.4166667-
\frac{(1.4166667)^2-2}{2(1.4166667)}
\approx1.4142157
$$

Thus:

$$
\boxed{\sqrt2\approx1.4142}
$$

## Question 11 — Picard and Taylor

### (a) Picard approximations

The integral equation is:

$$
y(x)=1+\int_0^x y(t)\,dt
$$

Start with \(y_0(x)=1\).

First approximation:

$$
y_1(x)=1+\int_0^x1\,dt
=\boxed{1+x}
$$

Second approximation:

$$
y_2(x)=1+\int_0^x(1+t)\,dt
=\boxed{1+x+\frac{x^2}{2}}
$$

### (b) Taylor expansion

Since \(y'=y\), repeated differentiation gives:

$$
y'=y,\quad y''=y,\quad y'''=y
$$

At \(x=0\), all three derivatives equal \(1\). Therefore:

$$
\boxed{
y(x)\approx1+x+\frac{x^2}{2!}+\frac{x^3}{3!}
}
$$

---

## Self-assessment

| Score | Interpretation |
|---:|---|
| 40–50 | Strong command of the unit |
| 30–39 | Good base; revise calculation steps |
| 20–29 | Revisit formulas and worked examples |
| Below 20 | Rebuild the unit method by method |

Use the score to decide what to revise; it is a practice indicator, not a prediction of an exam grade.
