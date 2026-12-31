# MA11002 — Unit IV Question Bank: Numerical Methods

**Course:** Numerical and Mathematical Methods for Differential Equations  
**Coverage:** Unit IV only  
**Question provenance:** All questions are independently authored **ORIGINAL-PRACTICE** or **TEXTBOOK-STYLE** questions. They are aligned with the syllabus and prescribed textbook chapter map, but are not copied textbook exercises or verified PYQs. Exact textbook exercise numbers are not claimed.

[Central exam-preparation hub](README.md) · [MA11002 course guide](course-guides/MA11002.md) · [Textbook chapter map](MA11002-TEXTBOOK-CHAPTER-MAP.md) · [Unit I bank](MA11002-UNIT-I-QUESTION-BANK.md) · [Unit II bank](MA11002-UNIT-II-QUESTION-BANK.md) · [Unit III bank](MA11002-UNIT-III-QUESTION-BANK.md)

---

## 1. Unit IV syllabus checklist

- [ ] Finite differences and difference tables.
- [ ] Newton forward interpolation.
- [ ] Newton backward interpolation.
- [ ] Lagrange interpolation.
- [ ] Root-finding: fixed-point iteration, bisection, secant and Newton–Raphson.
- [ ] Iterative solution of linear systems by Gauss–Jacobi.
- [ ] Iterative solution of linear systems by Gauss–Seidel.
- [ ] Picard's method for initial-value ODEs.
- [ ] Taylor-series method for initial-value ODEs.
- [ ] Fourth-order Runge–Kutta (RK4).

**Textbook route:** Use the numerical-methods chapters and sections mapped in [MA11002-TEXTBOOK-CHAPTER-MAP.md](MA11002-TEXTBOOK-CHAPTER-MAP.md). Follow the notation, stopping tolerance, and rounding rules specified by your instructor.

## 2. Formula sheet

### 2.1 Finite differences and interpolation

For equally spaced values (x_i=x_0+ih):
\[
\Delta y_i=y_{i+1}-y_i,\qquad
\Delta^2y_i=\Delta y_{i+1}-\Delta y_i.
\]

Newton forward interpolation, with (p=(x-x_0)/h):
\[
f(x)=y_0+p\Delta y_0+
\frac{p(p-1)}{2!}\Delta^2y_0+
\frac{p(p-1)(p-2)}{3!}\Delta^3y_0+\cdots.
\]

Newton backward interpolation, with (p=(x-x_n)/h):
\[
f(x)=y_n+p\nabla y_n+
\frac{p(p+1)}{2!}\nabla^2y_n+
\frac{p(p+1)(p+2)}{3!}\nabla^3y_n+\cdots.
\]

Lagrange interpolation:
\[
P_n(x)=\sum_{i=0}^{n}y_i
\prod_{\substack{j=0\\j\ne i}}^{n}
\frac{x-x_j}{x_i-x_j}.
\]

Use forward interpolation near the beginning of an equally spaced table and backward interpolation near its end. Lagrange interpolation does not require equally spaced nodes.

### 2.2 Root-finding

- Fixed point: rewrite (f(x)=0) as (x=g(x)), then (x_{n+1}=g(x_n)).
- Bisection: if (f(a)f(b)<0), set (c=(a+b)/2) and retain the half-interval with a sign change.
- Secant:
\[
x_{n+1}=x_n-
f(x_n)\frac{x_n-x_{n-1}}{f(x_n)-f(x_{n-1})}.
\]
- Newton–Raphson:
\[
x_{n+1}=x_n-\frac{f(x_n)}{f'(x_n)}.
\]

Always state the stopping rule, such as (|x_{n+1}-x_n|<\varepsilon) or (|f(x_{n+1})|<\varepsilon), and use the rule prescribed in the question.

### 2.3 Linear-system iterations

For (A\mathbf{x}=\mathbf{b}), isolate each variable in its equation.

- **Jacobi:** every new component uses values from the previous iteration.
- **Gauss–Seidel:** use the newest available component immediately within the same iteration.

A sufficient convergence condition often taught is strict diagonal dominance by rows:
\[
|a_{ii}|>\sum_{j\ne i}|a_{ij}|.
\]
This is sufficient, not necessary.

### 2.4 Initial-value ODE methods

For (y'=f(x,y)), (y(x_0)=y_0):

**Picard iteration**
\[
y_{n+1}(x)=y_0+\int_{x_0}^{x}f(t,y_n(t))\,dt.
\]

**Taylor method**
\[
y(x+h)=y(x)+hy'(x)+\frac{h^2}{2!}y''(x)+
\frac{h^3}{3!}y'''(x)+\cdots.
\]

**RK4**
\[
\begin{aligned}
k_1&=hf(x_n,y_n),\\
k_2&=hf(x_n+h/2,y_n+k_1/2),\\
k_3&=hf(x_n+h/2,y_n+k_2/2),\\
k_4&=hf(x_n+h,y_n+k_3),\\
y_{n+1}&=y_n+\frac{k_1+2k_2+2k_3+k_4}{6}.
\end{aligned}
\]

---

## 3. Worked examples

### Example 1 — Newton forward interpolation

**Question (TEXTBOOK-STYLE):** Use the table to estimate (f(1.5)).

| (x) | 0 | 1 | 2 |
|---|---:|---:|---:|
| (y) | 1 | 2 | 5 |
| (Delta y) | 1 | 3 | |
| (Delta^2 y) | 2 | | |

Here (h=1), (x_0=0), so (p=1.5). Apply the forward formula:
\[
\begin{aligned}
f(1.5)&=1+1.5(1)+\frac{1.5(0.5)}{2}(2)\\
&=1+1.5+0.75.
\end{aligned}
\]

**Answer:** (oxed{f(1.5)=3.25}).

### Example 2 — Lagrange interpolation

**Question (ORIGINAL-PRACTICE):** Interpolate the points ((0,1),(1,2),(2,5)).

The interpolating polynomial is
\[
P_2(x)=1\frac{(x-1)(x-2)}{2}
-2x(x-2)+5\frac{x(x-1)}{2}.
\]
Simplifying:
\[
\boxed{P_2(x)=x^2+1.}
\]
Thus (P_2(1.5)=3.25), agreeing with Example 1.

### Example 3 — Bisection method

**Question (ORIGINAL-PRACTICE):** Perform three bisection steps for (f(x)=x^2-2) on ([1,2]).

Since (f(1)=-1) and (f(2)=2), a root is bracketed.

| Step | Interval before step | Midpoint | Sign of (f(c)) | New interval |
|---|---|---:|---|---|
| 1 | [1, 2] | 1.5 | negative | [1.5, 2] |
| 2 | [1.5, 2] | 1.75 | positive | [1.5, 1.75] |
| 3 | [1.5, 1.75] | 1.625 | positive | [1.5, 1.625] |

After three steps the root lies in ([1.5,1.625]). The midpoint of this final bracket is (1.5625), if a single estimate is requested.

### Example 4 — Newton–Raphson method

**Question (ORIGINAL-PRACTICE):** Apply two Newton–Raphson iterations to (f(x)=x^2-2), starting at (x_0=1.5).

\[
x_{n+1}=x_n-\frac{x_n^2-2}{2x_n}.
\]
\[
x_1=1.5-\frac{0.25}{3}=1.4166667,
\]
\[
x_2=1.4166667-\frac{(1.4166667)^2-2}{2(1.4166667)}
\approx1.4142157.
\]

**Answer:** (x\approx1.4142) after two iterations.

### Example 5 — Gauss–Jacobi iteration

**Question (ORIGINAL-PRACTICE):** Perform one Jacobi iteration from ((0,0,0)) for
\[
\begin{aligned}
10x-y+2z&=6,\\
-x+11y-z&=22,\\
2x-y+10z&=-10.
\end{aligned}
\]

Rearrange:
\[
x=\frac{6+y-2z}{10},\quad
y=\frac{22+x+z}{11},\quad
z=\frac{-10-2x+y}{10}.
\]
Using only the old values ((0,0,0)):
\[
x^{(1)}=0.6,\quad y^{(1)}=2,\quad z^{(1)}=-1.
\]

**Answer:** (oxed{(x^{(1)},y^{(1)},z^{(1)})=(0.6,2,-1)}).

### Example 6 — Gauss–Seidel iteration

Use the same system and initial vector. Update in the order (x,y,z), reusing the newest values:
\[
x^{(1)}=0.6,
\]
\[
y^{(1)}=\frac{22+0.6+0}{11}=2.054545\ldots,
\]
\[
z^{(1)}=\frac{-10-2(0.6)+2.054545\ldots}{10}
\approx-0.914545.
\]

**Answer:** (oxed{(0.6,2.054545,-0.914545)}) after one sweep.

### Example 7 — Picard iteration

**Question (ORIGINAL-PRACTICE):** For (y'=x+y, y(0)=1), take (y_0(x)=1) and find the first Picard approximation.

\[
y_1(x)=1+\int_0^x(t+y_0(t))dt
=1+\int_0^x(t+1)dt.
\]
Therefore
\[
\boxed{y_1(x)=1+x+\frac{x^2}{2}.}
\]

### Example 8 — Taylor method

For (y'=x+y, y(0)=1):
\[
y'(0)=1,\quad y''=1+y',\quad y''(0)=2,
\]
\[
y'''=1+y'',\quad y'''(0)=3.
\]
Thus the third-order Taylor approximation about (x=0) is
\[
\boxed{y(x)\approx1+x+x^2+\frac{x^3}{2}.}
\]
The derivatives must be generated by differentiating the ODE repeatedly; do not assume higher derivatives are constant.

### Example 9 — One RK4 step

**Question (ORIGINAL-PRACTICE):** Apply one RK4 step to (y'=y, y(0)=1), with (h=0.1).

\[
k_1=0.1,\quad k_2=0.105,\quad
k_3=0.10525,\quad k_4=0.110525.
\]
\[
y_1=1+\frac{0.1+2(0.105)+2(0.10525)+0.110525}{6}.
\]
**Answer:** (oxed{y(0.1)\approx1.105170833.})

---

## 4. Practice set A — standard questions

### A1. Finite differences and interpolation
1. **(ORIGINAL-PRACTICE)** Construct the forward difference table for (x=0,1,2,3) and (y=1,2,5,10).
2. **(ORIGINAL-PRACTICE)** Use Newton forward interpolation on the table in Q1 to estimate (f(1.5)).
3. **(ORIGINAL-PRACTICE)** Use Newton backward interpolation on the same table to estimate (f(2.5)).
4. **(ORIGINAL-PRACTICE)** Find the Lagrange interpolating polynomial through ((1,1),(2,4),(3,9)).

### A2. Root-finding
5. **(ORIGINAL-PRACTICE)** Perform four bisection steps for (x^3-x-1=0) on ([1,2]).
6. **(ORIGINAL-PRACTICE)** Perform two Newton–Raphson iterations for (x^2-3=0), starting from (x_0=2).
7. **(ORIGINAL-PRACTICE)** Perform two secant iterations for (x^2-2=0), starting from (x_0=1,x_1=2).
8. **(ORIGINAL-PRACTICE)** For (x=\cos x), write the fixed-point iteration and state a suitable convergence condition near a fixed point.

### A3. Linear systems
9. **(ORIGINAL-PRACTICE)** Perform one Jacobi iteration from zero for the system in Worked Example 5.
10. **(ORIGINAL-PRACTICE)** Perform one Gauss–Seidel sweep from zero for the same system.
11. **(ORIGINAL-PRACTICE)** Test whether the coefficient matrix in Worked Example 5 is strictly diagonally dominant by rows.
12. **(ORIGINAL-PRACTICE)** Explain why Jacobi and Gauss–Seidel generally produce different iterates after the first update.

### A4. Initial-value ODEs
13. **(ORIGINAL-PRACTICE)** Find the first Picard approximation for (y'=x-y, y(0)=1), using (y_0=1).
14. **(ORIGINAL-PRACTICE)** Obtain the second-order Taylor approximation for (y'=x+y, y(0)=1) about (x=0).
15. **(ORIGINAL-PRACTICE)** Perform one RK4 step for (y'=x+y, y(0)=1), with (h=0.1).
16. **(ORIGINAL-PRACTICE)** State the order of global error of the classical RK4 method.

## 5. Practice set B — mixed and challenging

17. **(TEXTBOOK-STYLE)** Given unequally spaced data, explain why direct Newton forward/backward interpolation is not suitable without modification and use Lagrange interpolation instead.
18. **(ORIGINAL-PRACTICE)** Compare bisection, secant and Newton–Raphson in terms of bracketing, derivative requirement and typical convergence behaviour.
19. **(ORIGINAL-PRACTICE)** Explain the effect of choosing a poor initial guess in Newton–Raphson and identify two safeguards or alternatives.
20. **(ORIGINAL-PRACTICE)** Perform two Jacobi and two Gauss–Seidel iterations for the system in Worked Example 5; retain at least six decimal places during calculation.
21. **(ORIGINAL-PRACTICE)** For (y'=y-x^2+1, y(0)=0.5), write the first Picard iterate using (y_0(x)=0.5).
22. **(ORIGINAL-PRACTICE)** For (y'=x+y, y(0)=1), derive the third-order Taylor polynomial at (x=0).
23. **(ORIGINAL-PRACTICE)** Carry out one RK4 step for (y'=x-y, y(0)=1, h=0.2).
24. **(ORIGINAL-PRACTICE)** Explain why a numerical answer should include the step size, initial value, iteration table and stopping criterion where applicable.

## 6. Answer key — practice sets A and B

| Q | Final answer / key result |
|---|---|
| 1 | (y:1,2,5,10; Delta y:1,3,5; Delta^2y:2,2; Delta^3y:0). |
| 2 | (f(1.5)=3.25). |
| 3 | (f(2.5)=7.25). |
| 4 | (P(x)=x^2). |
| 5 | Midpoints: (1.5,1.25,1.375,1.3125); final bracket ([1.3125,1.375]). |
| 6 | (x_1=1.75, x_2\approx1.7321429). |
| 7 | (x_2=4/3\approx1.333333, x_3\approx1.4). |
| 8 | (x_{n+1}=\cos x_n); a sufficient local condition is (|g'(x)|<1) in a neighbourhood of the fixed point. |
| 9 | ((0.6,2,-1)). |
| 10 | ((0.6,2.054545,-0.914545)), approximately. |
| 11 | Yes: (10>1+2, 11>1+1, 10>2+1). |
| 12 | Gauss–Seidel reuses newly updated values immediately; Jacobi uses only the previous iteration vector. |
| 13 | (y_1(x)=1+\int_0^x(t-1)dt=1-x+x^2/2). |
| 14 | (y(x)\approx1+x+x^2). |
| 15 | (y(0.1)\approx1.1103417). |
| 16 | Global error (O(h^4)) under the usual smoothness assumptions. |
| 17 | Newton forward/backward formulas assume equally spaced nodes; use Lagrange's basis polynomial for arbitrary distinct nodes. |
| 18 | Bisection brackets and is robust but linear; secant needs no derivative and is typically superlinear; Newton uses a derivative and is locally quadratic under suitable conditions. |
| 19 | It may diverge or converge to an unintended root; improve the initial guess, bracket the root first, or use a safeguarded method. |
| 20 | Use the iteration formulas in the formula sheet and preserve update order; the first Jacobi and Gauss–Seidel iterates are those in Examples 5 and 6. |
| 21 | (y_1(x)=0.5+\int_0^x(t- t^2+1-0.5)dt=0.5+0.5x+x^2/2-x^3/3). |
| 22 | (1+x+x^2+x^3/2). |
| 23 | One RK4 step gives approximately (y(0.2)\approx0.83516). |
| 24 | They make the computation reproducible and show the requested accuracy has actually been reached. |

## 7. Mini mock test — Unit IV

**Suggested practice time:** 60 minutes. **Total:** 30 marks. This is an original practice test, not an official paper pattern.

### Section A — short response (3 × 2 = 6 marks)

1. Write the Newton forward interpolation formula up to the second difference.
2. State the Newton–Raphson iteration formula.
3. Distinguish one key update rule between Jacobi and Gauss–Seidel.

### Section B — numerical problems (3 × 4 = 12 marks)

4. Use the data ((0,1),(1,2),(2,5)) to estimate (f(1.5)).
5. Perform two Newton–Raphson iterations for (x^2-2=0), starting from (x_0=1.5).
6. Perform one Gauss–Seidel sweep from zero for the system in Worked Example 5.

### Section C — long problems (2 × 6 = 12 marks)

7. For (y'=y, y(0)=1), perform one RK4 step with (h=0.1), showing all four (k)-values.
8. For (y'=x+y, y(0)=1), derive the first Picard approximation and the third-order Taylor approximation about (x=0).

### Mock test answer key

1. (f(x)=y_0+p\Delta y_0+\frac{p(p-1)}2\Delta^2y_0+\cdots), (p=(x-x_0)/h).
2. (x_{n+1}=x_n-f(x_n)/f'(x_n)).
3. Jacobi uses only old values; Gauss–Seidel uses the newest available values.
4. (3.25).
5. (x_1=1.4166667, x_2\approx1.4142157).
6. ((0.6,2.054545,-0.914545)), approximately.
7. (k_1=0.1,k_2=0.105,k_3=0.10525,k_4=0.110525); (y_1\approx1.105170833).
8. Picard: (y_1=1+x+x^2/2). Taylor: (y\approx1+x+x^2+x^3/2).

## 8. Common mistakes to avoid

1. Using forward/backward interpolation without checking equal spacing.
2. Calculating a difference table with inconsistent signs or row alignment.
3. Using the wrong (p) definition in the backward formula.
4. Forgetting that the secant method uses two previous iterates.
5. Applying Newton–Raphson when (f'(x_n)=0) or is very small without addressing the issue.
6. Claiming bisection convergence without maintaining a sign-changing bracket.
7. Rounding intermediate values too early.
8. Using old values for every Gauss–Seidel component (that is Jacobi).
9. Forgetting to state the update order for Gauss–Seidel.
10. In Picard iteration, substituting the wrong previous approximation inside the integral.
11. In Taylor's method, failing to compute higher derivatives from the differential equation.
12. In RK4, forgetting the factor (h) in each (k_i), or the weights (1,2,2,1).

## 9. Self-assessment tracker

| Skill | Not started | Learning | Can solve standard | Can solve mixed |
|---|---:|---:|---:|---:|
| Finite-difference tables | [ ] | [ ] | [ ] | [ ] |
| Newton forward interpolation | [ ] | [ ] | [ ] | [ ] |
| Newton backward interpolation | [ ] | [ ] | [ ] | [ ] |
| Lagrange interpolation | [ ] | [ ] | [ ] | [ ] |
| Fixed-point iteration | [ ] | [ ] | [ ] | [ ] |
| Bisection / secant | [ ] | [ ] | [ ] | [ ] |
| Newton–Raphson | [ ] | [ ] | [ ] | [ ] |
| Gauss–Jacobi / Gauss–Seidel | [ ] | [ ] | [ ] | [ ] |
| Picard / Taylor | [ ] | [ ] | [ ] | [ ] |
| RK4 | [ ] | [ ] | [ ] | [ ] |

**Completion target:** solve the mock test without notes, keep sufficient precision in iterative calculations, state a stopping criterion, and redo every incorrect question from a blank page.
