# Lesson 12 — Non-Homogeneous Linear PDEs with Constant Coefficients

## 1. Standard form

A non-homogeneous linear PDE with constant coefficients has the form:

$$F(D,D')z=f(x,y),$$

where:

$$D=\\frac{\\partial}{\\partial x},
\\qquad D'=\\frac{\\partial}{\\partial y}.$$

Its complete solution is:

$$\\boxed{z=\\text{CF} + \\text{PI}}.$$

- **CF (complementary function):** solve $F(D,D')z=0$.
- **PI (particular integral):** find one solution of $F(D,D')z=f(x,y)$.

This is the same overall structure used for non-homogeneous linear ODEs.

## 2. Step 1 — Find the complementary function

Solve the homogeneous equation:

$$F(D,D')z=0.$$

Factor the operator and use the method from Lesson 11.

## 3. Step 2 — Find the particular integral

In operator notation:

$$\\text{PI}=\\frac{1}{F(D,D')}f(x,y).$$

This notation means: find a function which, when the operator $F(D,D')$ acts on it, produces $f(x,y)$.

A particularly useful rule applies when the right-hand side is an exponential:

$$f(x,y)=e^{ax+by}.$$

If $F(a,b)\\ne0$, then:

$$\\boxed{\\text{PI}=\\frac{e^{ax+by}}{F(a,b)}.}$$

Here $F(a,b)$ is obtained by replacing $D$ with $a$ and $D'$ with $b$ in the operator polynomial.

## 4. Worked example

Solve:

$$(D+D')z=e^{2x+3y}.$$

### Step 1 — Complementary function

Solve:

$$(D+D')z=0.$$

This is $z_x+z_y=0$, whose general solution is:

$$\\text{CF}=\\phi(y-x).$$

### Step 2 — Particular integral

Here $F(D,D')=D+D'$, so:

$$F(2,3)=2+3=5.$$

Since this is nonzero:

$$\\text{PI}=\\frac{e^{2x+3y}}{5}.$$

### Final answer

$$\\boxed{z=\\phi(y-x)+\\frac15e^{2x+3y}.}$$

### Verification

For the particular term:

$$D\\left(\\frac15e^{2x+3y}\\right)
=\\frac25e^{2x+3y},$$

$$D'\\left(\\frac15e^{2x+3y}\\right)
=\\frac35e^{2x+3y}.$$

Adding gives $e^{2x+3y}$. The complementary function contributes zero, so the answer satisfies the PDE.

## 5. What if $F(a,b)=0$?

The exponential shortcut cannot be used when $F(a,b)=0$, because it would require division by zero. This is a **resonant case**.

In such a problem, try a modified particular-integral form, often involving an extra factor of $x$ or $y$, and verify it by applying the operator. The exact trial depends on the factor of the operator and the right-hand side.

Do not apply the nonzero-denominator formula in this case.

## 6. Common mistakes

- Finding only the PI and forgetting the CF.
- Finding the CF but not checking the particular integral.
- Substituting $a,b$ into the wrong operator polynomial.
- Using $e^{ax+by}/F(a,b)$ when $F(a,b)=0$.
- Forgetting that the arbitrary function belongs to the CF.

## 7. Practice questions

1. State the standard form of a non-homogeneous constant-coefficient linear PDE.
2. For $F(D,D')=D^2+DD'$, calculate $F(2,3)$.
3. Find the PI for $(D+2D')z=e^{x+2y}$.
4. Why does the exponential PI rule fail when $F(a,b)=0$?

### Answer check

1. $F(D,D')z=f(x,y)$.
2. $F(2,3)=2^2+(2)(3)=10$.
3. $F(1,2)=1+4=5$, so PI $=e^{x+2y}/5$.
4. The rule would divide by zero; a different trial is needed.

## 8. Exam-style questions

**2 marks:** Define complementary function and particular integral.

**3 marks:** State the exponential rule for finding a particular integral and its condition.

**5 marks:** Solve a non-homogeneous constant-coefficient PDE by finding both CF and PI.

## Quick revision

$$F(D,D')z=f(x,y)$$

$$z=\\text{CF}+\\text{PI}$$

For $f=e^{ax+by}$ and $F(a,b)\\ne0$:

$$\\text{PI}=\\frac{e^{ax+by}}{F(a,b)}.$$
