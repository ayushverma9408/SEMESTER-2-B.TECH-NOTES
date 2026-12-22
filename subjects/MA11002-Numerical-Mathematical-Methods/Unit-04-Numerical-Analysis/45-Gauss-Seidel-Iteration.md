# Lesson 45 — Gauss–Seidel Iteration

## 1. Why do we need this method?

A system of simultaneous linear equations may contain several unknowns. For a large system, solving by elimination can become lengthy. **Gauss–Seidel iteration** finds approximate values by repeatedly improving one variable at a time.

It is closely related to the Gauss–Jacobi method (Lesson 44). The important difference is:

- **Jacobi:** every new value in an iteration uses only values from the previous iteration.
- **Gauss–Seidel:** as soon as a new value is calculated, it is used immediately in the remaining calculations of that same iteration.

That immediate reuse often makes Gauss–Seidel converge faster.

## 2. Rearrange the equations

Consider a system of three equations:

$$
a_1x+b_1y+c_1z=d_1
$$
$$
a_2x+b_2y+c_2z=d_2
$$
$$
a_3x+b_3y+c_3z=d_3
$$

Solve each equation for the variable on its diagonal:

$$
x=\frac{d_1-b_1y-c_1z}{a_1}
$$

$$
y=\frac{d_2-a_2x-c_2z}{b_2}
$$

$$
z=\frac{d_3-a_3x-b_3y}{c_3}
$$

Here, \(x,y,z\) are the unknowns; the letters \(a_i,b_i,c_i\) are coefficients; and \(d_i\) is the constant on the right side.

## 3. Gauss–Seidel update formula

If the starting approximation is \((x^{(0)},y^{(0)},z^{(0)})\), calculate:

$$
x^{(k+1)}=\frac{d_1-b_1y^{(k)}-c_1z^{(k)}}{a_1}
$$

Then use this newly calculated \(x^{(k+1)}\) to calculate:

$$
y^{(k+1)}=\frac{d_2-a_2x^{(k+1)}-c_2z^{(k)}}{b_2}
$$

Finally, use both new values:

$$
z^{(k+1)}=\frac{d_3-a_3x^{(k+1)}-b_3y^{(k+1)}}{c_3}
$$

The superscript \((k)\) means iteration number \(k\), not a power.

## 4. Worked example

Solve approximately:

$$
10x-y+2z=6
$$
$$
-x+11y-z=25
$$
$$
2x-y+10z=-11
$$

### Step 1: Make each variable the subject

$$
x=\frac{6+y-2z}{10}
$$

$$
y=\frac{25+x+z}{11}
$$

$$
z=\frac{-11-2x+y}{10}
$$

### Step 2: Choose starting values

Take:

$$
x^{(0)}=0,\quad y^{(0)}=0,\quad z^{(0)}=0
$$

### Step 3: First iteration

Calculate \(x\) first:

$$
x^{(1)}=\frac{6+0-2(0)}{10}=0.6
$$

Use this new \(x^{(1)}\) to calculate \(y\):

$$
y^{(1)}=\frac{25+0.6+0}{11}=2.327273
$$

Use both new values to calculate \(z\):

$$
z^{(1)}=\frac{-11-2(0.6)+2.327273}{10}
=-0.987273
$$

### Step 4: Second iteration

$$
x^{(2)}=\frac{6+2.327273-2(-0.987273)}{10}
=1.030182
$$

$$
y^{(2)}=\frac{25+1.030182-0.987273}{11}
=2.276628
$$

$$
z^{(2)}=\frac{-11-2(1.030182)+2.276628}{10}
=-1.078374
$$

Continue in exactly the same order.

### Iteration table

| Iteration \(k\) | \(x^{(k)}\) | \(y^{(k)}\) | \(z^{(k)}\) |
|---:|---:|---:|---:|
| 0 | 0.000000 | 0.000000 | 0.000000 |
| 1 | 0.600000 | 2.327273 | -0.987273 |
| 2 | 1.030182 | 2.276628 | -1.078374 |
| 3 | 1.043338 | 2.269542 | -1.081713 |
| 4 | 1.043297 | 2.269235 | -1.081736 |

The values are settling near:

$$
\boxed{x\approx1.0433,\quad y\approx2.2692,\quad z\approx-1.0817}
$$

## 5. When does the method converge?

A useful sufficient condition is **strict diagonal dominance**: in every equation, the absolute value of the diagonal coefficient is greater than the sum of the absolute values of the other coefficients in that row.

For example, in the first equation:

$$
|10|>|-1|+|2| \quad\Rightarrow\quad 10>3
$$

The other two rows also satisfy this condition:

$$
11>1+1,\qquad 10>2+1
$$

Therefore, this system is strictly diagonally dominant, which guarantees convergence of Gauss–Seidel iteration.

Diagonal dominance is a sufficient condition, not a necessary one. Some systems converge even without it.

## 6. How do we decide when to stop?

One common stopping rule is:

$$
\max\left(
|x^{(k+1)}-x^{(k)}|,
|y^{(k+1)}-y^{(k)}|,
|z^{(k+1)}-z^{(k)}|
\right)<\varepsilon
$$

Here, \(\varepsilon\) is the chosen tolerance, such as \(0.001\). Stop when the largest change between consecutive approximations is smaller than this tolerance. In practice, also check the residuals by substituting the approximate solution into the original equations.

## 7. Jacobi versus Gauss–Seidel

| Feature | Gauss–Jacobi | Gauss–Seidel |
|---|---|---|
| Values used | Only previous iteration | Latest available values |
| Update style | Simultaneous | Sequential |
| Storage | Usually needs old and new arrays | Can update one array in place |
| Convergence | Depends on the system | Often faster; still depends on the system |

## 8. Common mistakes

1. Using an old value of \(x\) while calculating the new \(y\).
2. Using an old value of \(y\) while calculating the new \(z\).
3. Changing the order of variables halfway through the calculation.
4. Rounding too early. Keep extra decimal places during iterations.
5. Assuming every system must converge.

## 9. Practice questions

1. State the main difference between Jacobi and Gauss–Seidel methods.
2. What is strict diagonal dominance?
3. For \(4x+y=9\) and \(x+3y=7\), write the Gauss–Seidel update equations.
4. Starting from \(x^{(0)}=0,y^{(0)}=0\), perform two Gauss–Seidel iterations for the system in Question 3.

### Quick answers

1. Gauss–Seidel immediately reuses newly calculated values; Jacobi uses only the previous iteration's values.
2. In each row, the absolute diagonal coefficient is greater than the sum of the absolute off-diagonal coefficients.
3. \(x=(9-y)/4\), then \(y=(7-x)/3\).
4. First iteration: \(x^{(1)}=2.25,\ y^{(1)}=1.583333\). Second iteration: \(x^{(2)}=1.854167,\ y^{(2)}=1.715278\).

---

**Revision point:** Calculate variables in a fixed order and reuse every newly computed value immediately. That is the defining idea of Gauss–Seidel iteration.
