# Lesson 46 — Picard's Method for Numerical Solution of ODEs

## 1. The problem

An initial-value problem (IVP) gives a differential equation and the value of the unknown function at a starting point:

$$
\frac{dy}{dx}=f(x,y),\qquad y(x_0)=y_0
$$

We want to find the solution \(y(x)\), or at least approximate its value near \(x_0\).

**Picard's method** converts the differential equation into an integral equation and then repeatedly substitutes an approximation into that integral.

## 2. Convert the differential equation into an integral equation

Start with:

$$
\frac{dy}{dx}=f(x,y)
$$

Integrate both sides from \(x_0\) to \(x\):

$$
\int_{x_0}^{x}\frac{dy}{dx}\,dx
=\int_{x_0}^{x}f(t,y(t))\,dt
$$

Using the initial condition \(y(x_0)=y_0\):

$$
\boxed{y(x)=y_0+\int_{x_0}^{x}f(t,y(t))\,dt}
$$

The letter \(t\) is only a temporary integration variable. It avoids confusing the integration variable with the upper limit \(x\).

## 3. Picard iteration formula

Begin with the simplest approximation:

$$
y_0(x)=y_0
$$

Then repeatedly calculate:

$$
\boxed{
y_{n+1}(x)=y_0+\int_{x_0}^{x}f(t,y_n(t))\,dt
}
$$

Here, \(y_n(x)\) means the \(n\)-th approximate function. Each new function is obtained by putting the previous function inside the integral.

## 4. Worked example

Use Picard's method for:

$$
\frac{dy}{dx}=x+y,\qquad y(0)=1
$$

### Step 1: Write the integral equation

$$
y(x)=1+\int_0^x(t+y(t))\,dt
$$

### Step 2: Choose the initial approximation

$$
y_0(x)=1
$$

### Step 3: Find the first approximation

Put \(y_0(t)=1\) into the integral:

$$
y_1(x)=1+\int_0^x(t+1)\,dt
$$

Integrating:

$$
\boxed{y_1(x)=1+x+\frac{x^2}{2}}
$$

### Step 4: Find the second approximation

Now put \(y_1(t)=1+t+t^2/2\) into the integral:

$$
y_2(x)=1+\int_0^x
\left(t+1+t+\frac{t^2}{2}\right)dt
$$

Combine like terms:

$$
y_2(x)=1+\int_0^x
\left(1+2t+\frac{t^2}{2}\right)dt
$$

Therefore:

$$
\boxed{y_2(x)=1+x+x^2+\frac{x^3}{6}}
$$

### Step 5: Find the third approximation

Substitute \(y_2(t)=1+t+t^2+t^3/6\):

$$
y_3(x)=1+\int_0^x
\left(1+2t+t^2+\frac{t^3}{6}\right)dt
$$

Hence:

$$
\boxed{
y_3(x)=1+x+x^2+\frac{x^3}{3}+\frac{x^4}{24}
}
$$

Each iteration gives a better approximation near the initial point under suitable conditions.

## 5. What do the approximations mean?

- \(y_0(x)\) is the starting guess.
- \(y_1(x)\) is obtained after one substitution into the integral.
- \(y_2(x)\) uses \(y_1(x)\), not \(y_0(x)\).
- \(y_3(x)\) uses \(y_2(x)\).

The method produces a sequence of functions, not just a sequence of numbers.

## 6. Conditions and convergence idea

Picard's existence and uniqueness theorem gives standard sufficient conditions: if \(f(x,y)\) is continuous in a suitable rectangle around the initial point and is Lipschitz continuous with respect to \(y\), then the IVP has a unique local solution and Picard iteration converges to it on a sufficiently small interval.

A commonly used sufficient Lipschitz condition is that the partial derivative \(\partial f/\partial y\) is continuous and bounded in that region.

Do not interpret this as a promise that every iteration converges for every equation and every interval.

## 7. Picard method: exam procedure

1. Write the IVP and identify \(x_0,y_0\).
2. Convert it into the integral equation.
3. Set the first approximation equal to the initial value: \(y_0(x)=y_0\).
4. Apply the recurrence formula to obtain \(y_1,y_2,\ldots\).
5. Show each integration clearly and state how many approximations were requested.

## 8. Common mistakes

- Forgetting the initial value \(y(x_0)=y_0\).
- Integrating with respect to \(x\) while also using \(x\) as the dummy variable inside the integrand. Use \(t\).
- Substituting the wrong iteration: \(y_{n+1}\) must use \(y_n\).
- Forgetting the constant of integration. The definite-integral form automatically handles the initial condition.
- Calling Picard iteration a one-step numerical method. It constructs successive approximate functions.

## 9. Practice questions

1. Convert \(dy/dx=x-y,\ y(0)=2\) into an integral equation.
2. Write the first Picard approximation for Question 1.
3. For \(dy/dx=y,\ y(0)=1\), find \(y_1(x)\) and \(y_2(x)\).
4. State the role of the initial condition in Picard's method.

### Quick answers

1. \(y(x)=2+\int_0^x(t-y(t))\,dt\).
2. Start with \(y_0(t)=2\), so \(y_1(x)=2+\int_0^x(t-2)\,dt=2-2x+x^2/2\).
3. \(y_0(x)=1,\ y_1(x)=1+x,\ y_2(x)=1+x+x^2/2\).
4. It supplies the starting value and fixes the constant in the integral equation.

---

**Revision point:** Picard's method means “guess, substitute into the integral, integrate, and repeat.”
