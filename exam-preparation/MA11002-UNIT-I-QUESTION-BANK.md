# MA11002 — Unit I Question Bank: Ordinary Differential Equations

**Course:** Numerical and Mathematical Methods for Differential Equations  
**Coverage:** Unit I only  
**Question provenance:** All questions in this file are independently authored **ORIGINAL-PRACTICE** or **TEXTBOOK-STYLE** questions. They are aligned with the prescribed textbook chapter map, but are not copied textbook exercises and are not verified PYQs. No textbook exercise numbers are claimed.

[Back to central exam-preparation hub](README.md) · [MA11002 course guide](course-guides/MA11002.md) · [Textbook chapter map](MA11002-TEXTBOOK-CHAPTER-MAP.md)

---

## 1. Unit I syllabus checklist

Tick each item only when you can identify the method, complete a problem without notes, and verify the answer.

- [ ] First-order exact differential equations: test for exactness and find the potential function.
- [ ] First-order equations solved using integrating factors, including linear equations.
- [ ] Higher-order linear ODEs with constant coefficients: auxiliary equation and complementary function.
- [ ] Particular integral for standard right-hand sides (as covered in class).
- [ ] Cauchy–Euler (equidimensional) differential equations.
- [ ] Variation of parameters.
- [ ] Verification by substitution or by checking the differential operator.

**Textbook route:** Kreyszig, *Advanced Engineering Mathematics*, 10th ed., Chapters 1–3; Grewal, *Higher Engineering Mathematics*, 44th ed., headings *Differential Equations of First Order* and *Linear Differential Equations*. Use the [chapter map](MA11002-TEXTBOOK-CHAPTER-MAP.md) for the complete crosswalk.

## 2. Method-recognition warm-up

For each equation, name the most suitable method before attempting to solve it.

1. \((2xy+3)\,dx+(x^2+4y)\,dy=0\).
2. \(\frac{dy}{dx}+2y=e^{-x}\).
3. \(y''-5y'+6y=0\).
4. \(x^2y''-3xy'+4y=0\), for \(x>0\).
5. \(y''+y=\sec x\), on an interval where \(\cos x\ne0\).

**Answers:** 1. Exact equation; 2. First-order linear integrating factor; 3. Constant-coefficient homogeneous linear ODE; 4. Cauchy–Euler; 5. Variation of parameters (after solving the associated homogeneous equation).

## 3. Worked examples

### Example 1 — Exact first-order equation

**Question (TEXTBOOK-STYLE):** Solve
\[
(2xy+3)\,dx+(x^2+4y)\,dy=0.
\]

**Step 1: Identify** \(M=2xy+3\), \(N=x^2+4y\).

**Step 2: Test exactness.**
\[
\frac{\partial M}{\partial y}=2x,
\qquad
\frac{\partial N}{\partial x}=2x.
\]
The derivatives agree, so the equation is exact.

**Step 3: Find a potential function** \(F\) with \(F_x=M\).
\[
F=\int(2xy+3)\,dx=x^2y+3x+g(y).
\]
Differentiate with respect to \(y\):
\[
F_y=x^2+g'(y)=x^2+4y,
\]
so \(g'(y)=4y\) and \(g(y)=2y^2\).

**Answer:**
\[
\boxed{x^2y+3x+2y^2=C.}
\]

**Check:** Differentiating this implicit solution gives the original differential equation.

### Example 2 — First-order linear equation by integrating factor

**Question (TEXTBOOK-STYLE):** Solve
\[
\frac{dy}{dx}+2y=e^{-x}.
\]

The standard form is \(y'+P(x)y=Q(x)\), with \(P=2\).

**Step 1: Integrating factor**
\[
\mu(x)=e^{\int 2\,dx}=e^{2x}.
\]

**Step 2: Multiply the equation by the integrating factor**
\[
e^{2x}y'+2e^{2x}y=e^x
\quad\Rightarrow\quad
\frac{d}{dx}(e^{2x}y)=e^x.
\]

**Step 3: Integrate**
\[
e^{2x}y=e^x+C.
\]

**Answer:**
\[
\boxed{y=e^{-x}+Ce^{-2x}.}
\]

**Check:** Substitution gives \(y'+2y=e^{-x}\).

### Example 3 — Constant-coefficient ODE: complementary function and particular integral

**Question (ORIGINAL-PRACTICE):** Solve
\[
y''-3y'+2y=e^{3x}.
\]

**Step 1: Complementary function (CF).** The auxiliary equation is
\[
m^2-3m+2=0
\quad\Rightarrow\quad(m-1)(m-2)=0.
\]
Thus
\[
y_c=C_1e^x+C_2e^{2x}.
\]

**Step 2: Particular integral (PI).** For a right-hand side \(e^{ax}\), try \(y_p=Ae^{ax}\), provided the corresponding operator value is nonzero. Here
\[
A=\frac{1}{3^2-3(3)+2}=\frac{1}{2}.
\]
So \(y_p=\frac12e^{3x}\).

**Answer:**
\[
\boxed{y=C_1e^x+C_2e^{2x}+\frac12e^{3x}.}
\]

**Check:** Applying \(D^2-3D+2\) to \(\frac12e^{3x}\) gives \(e^{3x}\).

### Example 4 — Cauchy–Euler equation

**Question (ORIGINAL-PRACTICE):** Solve
\[
x^2y''-3xy'+4y=0,\qquad x>0.
\]

For a Cauchy–Euler equation, try \(y=x^m\). Then
\[
y'=mx^{m-1},\qquad y''=m(m-1)x^{m-2}.
\]
Substitution gives
\[
m(m-1)-3m+4=0
\quad\Rightarrow\quad
m^2-4m+4=(m-2)^2=0.
\]
There is a repeated root \(m=2\). Therefore
\[
\boxed{y=x^2(C_1+C_2\ln x),\qquad x>0.}
\]

**Check:** A repeated root in a Cauchy–Euler equation gives the pair \(x^m\) and \(x^m\ln x\).

### Example 5 — Variation of parameters

**Question (ORIGINAL-PRACTICE):** Solve
\[
y''+y=\sec x
\]
on an interval where \(\cos x\ne0\).

The associated homogeneous equation has independent solutions
\[
y_1=\cos x,\qquad y_2=\sin x.
\]
The Wronskian is
\[
W=y_1y_2'-y_1'y_2=\cos^2x+\sin^2x=1.
\]
For \(y''+P(x)y'+Q(x)y=R(x)\), variation of parameters gives
\[
u_1'=-\frac{y_2R}{W},\qquad u_2'=\frac{y_1R}{W}.
\]
Here
\[
u_1'=-\sin x\sec x=-\tan x,
\qquad
u_2'=\cos x\sec x=1.
\]
Integrating,
\[
u_1=\ln|\cos x|,\qquad u_2=x.
\]
Hence
\[
y_p=u_1y_1+u_2y_2
=\cos x\ln|\cos x|+x\sin x.
\]

**Answer:**
\[
\boxed{y=C_1\cos x+C_2\sin x+\cos x\ln|\cos x|+x\sin x.}
\]

**Check:** Differentiating the particular integral twice and adding it to \(y_p\) gives \(\sec x\). The interval must not cross a point where \(\cos x=0\).

---

## 4. Practice set A — standard problems

Try each without looking at the answer key.

### A1. Exact equations
1. **(ORIGINAL-PRACTICE)** Solve \((3x^2y+2x)\,dx+(x^3+2y)\,dy=0\).
2. **(ORIGINAL-PRACTICE)** Test whether \((y+2x)\,dx+(x+3y^2)\,dy=0\) is exact. If exact, solve it.

### A2. Integrating factors and first-order linear equations
3. **(ORIGINAL-PRACTICE)** Solve \(y'-y=e^{2x}\).
4. **(ORIGINAL-PRACTICE)** Solve \(xy'+2y=x^2\), for \(x>0\).
5. **(ORIGINAL-PRACTICE)** Solve \(y'+\frac{1}{x}y=x^2\), for \(x>0\).

### A3. Constant-coefficient equations
6. **(ORIGINAL-PRACTICE)** Solve \(y''-7y'+12y=0\).
7. **(ORIGINAL-PRACTICE)** Solve \(y''-4y'+4y=0\).
8. **(ORIGINAL-PRACTICE)** Solve \(y''+4y=0\).
9. **(ORIGINAL-PRACTICE)** Solve \(y''-y'-2y=e^{3x}\).
10. **(ORIGINAL-PRACTICE)** Solve \(y''+y=\sin 2x\).

### A4. Cauchy–Euler equations
11. **(ORIGINAL-PRACTICE)** Solve \(x^2y''-2xy'-4y=0\), for \(x>0\).
12. **(ORIGINAL-PRACTICE)** Solve \(x^2y''+xy'+9y=0\), for \(x>0\).
13. **(ORIGINAL-PRACTICE)** Solve \(x^2y''-xy'=x^2\), for \(x>0\).

### A5. Variation of parameters
14. **(ORIGINAL-PRACTICE)** Use variation of parameters to solve \(y''+y=\csc x\) on an interval where \(\sin x\ne0\).
15. **(ORIGINAL-PRACTICE)** Use variation of parameters to solve \(y''-y=e^{2x}\).

## 5. Practice set B — mixed and challenging

16. **(TEXTBOOK-STYLE)** Solve \((e^x y+2x)\,dx+(e^x+2y)\,dy=0\). First test exactness.
17. **(ORIGINAL-PRACTICE)** Solve \(y''-2y'+y=xe^x\). State clearly how you handle resonance.
18. **(ORIGINAL-PRACTICE)** Solve \(x^2y''-3xy'+4y=x^2\), for \(x>0\).
19. **(ORIGINAL-PRACTICE)** A second-order linear ODE has characteristic roots \(2\pm3i\). Write its real-valued complementary function and explain why both terms are needed.
20. **(ORIGINAL-PRACTICE)** For \(y''+p(x)y'+q(x)y=r(x)\), explain the role of the Wronskian in variation of parameters. State what you should check before applying the formula.

## 6. Answer key — practice sets A and B

Answers are provided for checking. Show your own working before consulting them.

| Q | Final answer / key result |
|---|---|
| 1 | \(x^3y+x^2+y^2=C\) |
| 2 | Exact; \(xy+x^2+y^3=C\) |
| 3 | \(y=e^{2x}+Ce^x\) |
| 4 | \(y=\frac{x^2}{4}+\frac{C}{x^2}\) |
| 5 | \(y=\frac{x^3}{4}+\frac{C}{x}\) |
| 6 | \(y=C_1e^{3x}+C_2e^{4x}\) |
| 7 | \(y=(C_1+C_2x)e^{2x}\) |
| 8 | \(y=C_1\cos2x+C_2\sin2x\) |
| 9 | \(y=C_1e^{2x}+C_2e^{-x}+\frac14e^{3x}\) |
| 10 | \(y=C_1\cos x+C_2\sin x-\frac13\sin2x\) |
| 11 | \(y=C_1x^4+C_2x^{-1}\) |
| 12 | \(y=C_1\cos(3\ln x)+C_2\sin(3\ln x)\) |
| 13 | \(y=C_1+C_2x^2+\frac{x^2}{2}\ln x-\frac{3x^2}{4}\) |
| 14 | \(y=C_1\cos x+C_2\sin x-x\cos x+\sin x\ln|\sin x|\) |
| 15 | \(y=C_1e^x+C_2e^{-x}+\frac13e^{2x}\) |
| 16 | \(e^xy+ x^2+y^2=C\) |
| 17 | \(y=e^x\left(C_1+C_2x+\frac{x^3}{6}\right)\) |
| 18 | \(y=C_1x^2+C_2x^2\ln x+\frac{x^2}{2}(\ln x)^2\) |
| 19 | \(y=e^{2x}(C_1\cos3x+C_2\sin3x)\) |
| 20 | \(W=y_1y_2'-y_1'y_2\) must be nonzero on the interval; use a fundamental pair of solutions to the homogeneous equation and write the ODE in standard form first. |

**Important correction check for Q16:** With \(M=e^xy+2x\), \(N=e^x+2y\), the potential function is \(F=e^xy+x^2+y^2\), so the listed implicit answer is consistent.

## 7. Mini mock test — Unit I

**Suggested practice time:** 60 minutes. **Total:** 30 marks. This is an original practice test, not an official paper pattern.

### Section A — short response (3 × 2 = 6 marks)

1. State the condition for \(M(x,y)dx+N(x,y)dy=0\) to be exact, in a suitable simply connected region.
2. Write the integrating factor for \(y'+P(x)y=Q(x)\).
3. State the trial form for a Cauchy–Euler homogeneous equation and the repeated-root solution form.

### Section B — worked problems (3 × 4 = 12 marks)

4. Solve \(y'+3y=6e^x\).
5. Solve \(y''-6y'+9y=0\).
6. Solve \(x^2y''+xy'-y=0\), for \(x>0\).

### Section C — long problems (2 × 6 = 12 marks)

7. Solve \(y''-y= e^{2x}\) using the complementary-function and particular-integral method.
8. Use variation of parameters to solve \(y''+y=\sec x\), on an interval where \(\cos x\ne0\).

### Mock test answer key

1. \(M_y=N_x\) (with the usual regularity/domain conditions).
2. \(\mu(x)=e^{\int P(x)dx}\).
3. Try \(y=x^m\); for a repeated root \(m\), use \(x^m(C_1+C_2\ln x)\) on \(x>0\).
4. \(y=\frac32e^x+Ce^{-3x}\).
5. \(y=(C_1+C_2x)e^{3x}\).
6. \(y=C_1x+C_2x^{-1}\).
7. \(y=C_1e^x+C_2e^{-x}+\frac13e^{2x}\).
8. \(y=C_1\cos x+C_2\sin x+\cos x\ln|\cos x|+x\sin x\).

## 8. Marking and presentation checklist

These are general self-assessment criteria, not an official MA11002 marking scheme.

- **2 marks:** correct method condition/formula and a precise statement.
- **3–4 marks:** correct classification, method setup, essential working and final answer.
- **5–6 marks:** correct method, complete algebra/integration, constants and a check where appropriate.
- For a longer problem: show the auxiliary equation, roots, CF, PI method and final general solution separately.
- For variation of parameters: show the homogeneous pair, Wronskian, both parameter derivatives, integrations and assembled solution.
- For Cauchy–Euler: show the substitution and indicial/auxiliary equation; state the interval if logarithms occur.

## 9. Common mistakes to eliminate

1. Declaring an equation exact without comparing both cross-partial derivatives.
2. Forgetting the arbitrary function of the variable not integrated in the first step of the exact-equation method.
3. Using the wrong sign in the integrating-factor product derivative.
4. Losing a root or mishandling repeated/complex roots in the auxiliary equation.
5. Applying the exponential trial for a PI when it duplicates a complementary-function term, without the required resonance adjustment.
6. Treating a Cauchy–Euler equation as a constant-coefficient equation in \(x\).
7. Forgetting the logarithmic factor for repeated Cauchy–Euler roots.
8. Applying variation of parameters before finding a fundamental pair and Wronskian.
9. Omitting the interval restriction when a coefficient such as \(\sec x\) or \(\csc x\) is present.
10. Giving only the final expression when the question asks to solve; show the method.

## 10. Self-assessment tracker

| Skill | Not started | Learning | Can solve standard | Can solve mixed |
|---|---:|---:|---:|---:|
| Exact equations | [ ] | [ ] | [ ] | [ ] |
| First-order linear / integrating factor | [ ] | [ ] | [ ] | [ ] |
| Constant-coefficient homogeneous ODEs | [ ] | [ ] | [ ] | [ ] |
| Particular integrals | [ ] | [ ] | [ ] | [ ] |
| Cauchy–Euler | [ ] | [ ] | [ ] | [ ] |
| Variation of parameters | [ ] | [ ] | [ ] | [ ] |

**Completion target:** solve the mini mock without notes, then redo every incorrect question from a blank page. Add exact textbook exercise numbers only after checking the relevant edition in your own copy.
