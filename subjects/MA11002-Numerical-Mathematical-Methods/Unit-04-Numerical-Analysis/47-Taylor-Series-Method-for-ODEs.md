# Lesson 47 — Taylor Series Method for Numerical Solution of ODEs

## 1. Basic idea

Suppose an initial-value problem is given:

$$
\frac{dy}{dx}=f(x,y),\qquad y(x_0)=y_0
$$

We want the value of \(y\) at a nearby point \(x_0+h\), where \(h\) is a small step size.

The Taylor series method approximates the solution by expanding it around the known point \(x_0\):

$$
\boxed{
y(x_0+h)=y(x_0)+hy'(x_0)
+\frac{h^2}{2!}y''(x_0)
+\frac{h^3}{3!}y'''(x_0)+\cdots
}
$$

The factorial notation means \(n!=n(n-1)\cdots2\cdot1\). For example, \(3!=6\).

## 2. How do we calculate the derivatives?

The differential equation gives the first derivative:

$$
y'=f(x,y)
$$

Differentiate both sides with respect to \(x\) to obtain the second derivative. Because \(y\) depends on \(x\), use the chain rule:

$$
y''=\frac{d}{dx}f(x,y)
=f_x+f_y\,y'
$$

Here, \(f_x\) means the partial derivative of \(f\) with respect to \(x\), keeping \(y\) fixed; \(f_y\) means the partial derivative with respect to \(y\), keeping \(x\) fixed.

Differentiate again to obtain \(y'''\), and continue if a higher-order Taylor formula is required.

## 3. General Taylor approximation

Keeping terms up to the fourth derivative gives:

$$
y(x_0+h)\approx y_0
+hy'_0+\frac{h^2}{2!}y''_0
+\frac{h^3}{3!}y'''_0
+\frac{h^4}{4!}y''''_0
$$

The subscript \(0\) means that the derivative is evaluated at the known starting point \(x=x_0,\ y=y_0\).

## 4. Worked example

Use the Taylor series method up to the fourth-degree term to estimate \(y(0.1)\) for:

$$
\frac{dy}{dx}=x+y,\qquad y(0)=1
$$

Here \(x_0=0\), \(y_0=1\), and \(h=0.1\).

### Step 1: First derivative

From the differential equation:

$$
y'=x+y
$$

At \(x=0,y=1\):

$$
y'_0=0+1=1
$$

### Step 2: Second derivative

Differentiate \(y'=x+y\):

$$
y''=1+y'
$$

At the starting point:

$$
y''_0=1+1=2
$$

### Step 3: Third derivative

Differentiate \(y''=1+y'\):

$$
y'''=y''
$$

Therefore:

$$
y'''_0=2
$$

### Step 4: Fourth derivative

Differentiate once more:

$$
y''''=y'''
$$

Therefore:

$$
y''''_0=2
$$

### Step 5: Substitute into the Taylor formula

$$
\begin{aligned}
y(0.1)\approx{}&1+0.1(1)
+\frac{(0.1)^2}{2}(2)\\
&+\frac{(0.1)^3}{6}(2)
+\frac{(0.1)^4}{24}(2)
\end{aligned}
$$

Calculate each term:

$$
y(0.1)\approx
1+0.1+0.01+0.000333333+0.000008333
$$

Thus:

$$
\boxed{y(0.1)\approx1.1103417}
$$

This is the fourth-degree Taylor approximation.

## 5. Why does the step size matter?

A Taylor polynomial is most reliable near the point where it is expanded. If the step \(h\) is small, the omitted higher-order terms are often smaller.

For a long interval, we can use repeated steps:

1. Find an approximation at the next point.
2. Treat that point and its approximate solution as the new starting data.
3. Recalculate the derivatives there.
4. Take the next step.

The accuracy depends on the smoothness of the solution, the step size, and how many terms are retained.

## 6. Advantages and limitations

**Advantages**
- The formula follows directly from the Taylor expansion.
- Accuracy can be improved by retaining more terms.
- It is useful when derivatives can be calculated conveniently.

**Limitations**
- Higher derivatives can become lengthy.
- Differentiation errors can affect the final result.
- For complicated systems, methods such as Runge–Kutta are often more convenient.

## 7. Exam-writing procedure

1. Write the given differential equation and initial condition.
2. Calculate \(y'\) from the equation.
3. Differentiate repeatedly to obtain the required derivatives.
4. Evaluate every derivative at the initial point.
5. Substitute into the Taylor formula using the given \(h\).
6. Keep sufficient decimal places and state the final approximation.

## 8. Common mistakes

- Forgetting that \(y\) is a function of \(x\) when differentiating.
- Evaluating derivatives at the wrong point.
- Using \(h^n/n\) instead of \(h^n/n!\).
- Mixing the value \(y_0\) with the function notation \(y_0(x)\) used in Picard iteration.
- Rounding intermediate values too early.

## 9. Practice questions

1. State the Taylor expansion of \(y(x_0+h)\) up to the third-degree term.
2. If \(y'=2x+y\), find \(y''\) in terms of \(x,y,y'\).
3. For \(y'=y,\ y(0)=2\), find \(y'_0,y''_0,y'''_0\).
4. Explain why a smaller step size can improve a local Taylor approximation.

### Quick answers

1. \(y(x_0+h)\approx y_0+hy'_0+h^2y''_0/2!+h^3y'''_0/3!\).
2. \(y''=2+y'\).
3. All three derivatives equal \(2\) at the initial point.
4. The expansion is local; for a smooth solution, reducing \(|h|\) generally reduces the size of the neglected higher-order terms.

---

**Revision point:** Taylor's method uses derivatives at the current known point to estimate the solution a short distance ahead.
