# MA11002 — Unit III Question Bank: Laplace and Fourier Methods

**Course:** Numerical and Mathematical Methods for Differential Equations  
**Coverage:** Unit III only  
**Question provenance:** All questions are independently authored **ORIGINAL-PRACTICE** or **TEXTBOOK-STYLE** questions. They are aligned with the current syllabus and prescribed textbook chapter map, but are not copied textbook exercises or verified PYQs. No exact textbook exercise numbers are claimed.

[Central exam-preparation hub](README.md) · [MA11002 course guide](course-guides/MA11002.md) · [Textbook chapter map](MA11002-TEXTBOOK-CHAPTER-MAP.md) · [Unit I bank](MA11002-UNIT-I-QUESTION-BANK.md) · [Unit II bank](MA11002-UNIT-II-QUESTION-BANK.md)

---

## 1. Unit III syllabus checklist

- [ ] Laplace transform and inverse Laplace transform.
- [ ] Properties of Laplace transforms, including linearity, shifting and differentiation/integration properties as taught.
- [ ] Partial fractions and algebraic manipulation for inverse transforms.
- [ ] Convolution theorem.
- [ ] Solving initial-value ODEs using Laplace transforms.
- [ ] Fourier series of periodic functions.
- [ ] Even/odd symmetry and half-range sine/cosine series.
- [ ] Fourier integral representation.
- [ ] Fourier transform and inverse Fourier transform.
- [ ] Fourier sine and cosine transforms.
- [ ] Transform properties included in the course, such as scaling and shifting.

**Textbook route:** Kreyszig, *Advanced Engineering Mathematics*, 10th ed., Chapter 6 (Laplace transforms) and Chapter 11 (Fourier analysis); Grewal, *Higher Engineering Mathematics*, 44th ed., headings *Laplace Transforms*, *Fourier Series and Harmonic Analysis*, and *Fourier Transforms*. See the [textbook chapter map](MA11002-TEXTBOOK-CHAPTER-MAP.md).

> **Convention note:** Fourier transform definitions differ by factors of (2\pi) and sign in the exponential. Use the convention specified by your instructor. This bank states the convention wherever a transform calculation depends on it.

## 2. Formula and method sheet

### 2.1 Laplace transforms

For (t\geq0),
\[
\mathcal L\{f(t)\}=F(s)=\int_0^\infty e^{-st}f(t)\,dt.
\]

| Function | Laplace transform |
|---|---|
| (1) | (1/s) |
| (t^n), integer (n\geq0) | (n!/s^{n+1}) |
| (e^{at}) | (1/(s-a)) |
| (\sin bt) | (b/(s^2+b^2)) |
| (\cos bt) | (s/(s^2+b^2)) |
| (\sinh bt) | (b/(s^2-b^2)) |
| (\cosh bt) | (s/(s^2-b^2)) |

Useful properties:
\[
\mathcal L\{e^{at}f(t)\}=F(s-a),
\]
\[
\mathcal L\{f'(t)\}=sF(s)-f(0),
\]
\[
\mathcal L\{f''(t)\}=s^2F(s)-sf(0)-f'(0),
\]
\[
\mathcal L\{t f(t)\}=-F'(s).
\]

For the unit-step function (u(t-a)):
\[
\mathcal L\{u(t-a)f(t-a)\}=e^{-as}F(s).
\]
Use this shifted form only when it is part of the taught syllabus.

### 2.2 Convolution

\[
(f*g)(t)=\int_0^t f(\tau)g(t-\tau)\,d\tau,
\]
\[
\mathcal L\{f*g\}=F(s)G(s).
\]

### 2.3 Fourier series on ((-L,L))

For a (2L)-periodic function,
\[
f(x)\sim\frac{a_0}{2}+\sum_{n=1}^{\infty}
\left[a_n\cos\left(\frac{n\pi x}{L}\right)+
b_n\sin\left(\frac{n\pi x}{L}\right)\right],
\]
where
\[
a_0=\frac1L\int_{-L}^{L}f(x)\,dx,
\quad
a_n=\frac1L\int_{-L}^{L}f(x)\cos\left(\frac{n\pi x}{L}\right)\,dx,
\]
\[
b_n=\frac1L\int_{-L}^{L}f(x)\sin\left(\frac{n\pi x}{L}\right)\,dx.
\]

- Even function: all (b_n=0).
- Odd function: (a_0=a_n=0).
- Half-range series: extend a function on ((0,L)) evenly for a cosine series or oddly for a sine series.

## 3. Worked examples

### Example 1 — Direct Laplace transform

**Question (TEXTBOOK-STYLE):** Find
\[
\mathcal L\{3t^2-4\sin 2t+5e^{-t}\}.
\]

Use linearity and the standard transform pairs:
\[
\mathcal L\{3t^2\}=3\frac{2!}{s^3}=\frac6{s^3},
\]
\[
\mathcal L\{-4\sin2t\}=-4\frac2{s^2+4},
\qquad
\mathcal L\{5e^{-t}\}=\frac5{s+1}.
\]

**Answer:**
\[
\boxed{F(s)=\frac6{s^3}-\frac8{s^2+4}+\frac5{s+1}.}
\]

### Example 2 — Inverse Laplace transform using partial fractions

**Question (ORIGINAL-PRACTICE):** Find
\[
\mathcal L^{-1}\left\{\frac{2s+5}{(s+1)(s+2)}\right\}.
\]

Write
\[
\frac{2s+5}{(s+1)(s+2)}
=\frac{A}{s+1}+\frac{B}{s+2}.
\]
Then (A+B=2), (2A+B=5), giving (A=3), (B=-1).

**Answer:**
\[
\boxed{f(t)=3e^{-t}-e^{-2t}.}
\]

### Example 3 — Convolution theorem

**Question (ORIGINAL-PRACTICE):** Find
\[
\mathcal L^{-1}\left\{\frac{1}{s(s^2+1)}\right\}
\]
using convolution.

Since (1/s=\mathcal L\{1\}) and (1/(s^2+1)=\mathcal L\{\sin t\}),
\[
f(t)=\int_0^t 1\cdot\sin(t-\tau)\,d\tau
=\int_0^t\sin u\,du.
\]
Therefore
\[
\boxed{f(t)=1-\cos t.}
\]

### Example 4 — Solve an initial-value ODE by Laplace transform

**Question (ORIGINAL-PRACTICE):** Solve
\[
y''+3y'+2y=0,\qquad y(0)=1,\quad y'(0)=0.
\]

Let (Y(s)=\mathcal L\{y(t)\}). Transform the equation:
\[
(s^2Y-s)+3(sY-1)+2Y=0.
\]
Thus
\[
Y(s)(s^2+3s+2)=s+3,
\]
\[
Y(s)=\frac{s+3}{(s+1)(s+2)}
=\frac2{s+1}-\frac1{s+2}.
\]

**Answer:**
\[
\boxed{y(t)=2e^{-t}-e^{-2t}.}
\]

**Check:** (y(0)=1) and (y'(0)=-2+2=0).

### Example 5 — Fourier series of an odd function

**Question (ORIGINAL-PRACTICE):** Find the Fourier series of (f(x)=x) on ((-\pi,\pi)), extended periodically.

Since (f) is odd, (a_0=a_n=0). The sine coefficients are
\[
b_n=\frac1\pi\int_{-\pi}^{\pi}x\sin(nx)\,dx
=\frac2\pi\int_0^\pi x\sin(nx)\,dx.
\]
Integration by parts gives
\[
b_n=\frac{2(-1)^{n+1}}{n}.
\]

**Answer:**
\[
\boxed{x=2\sum_{n=1}^{\infty}\frac{(-1)^{n+1}}n\sin(nx),
\quad -\pi<x<\pi.}
\]

At a jump in the periodic extension, the Fourier series converges to the average of the left- and right-hand limits.

### Example 6 — Half-range sine series

**Question (ORIGINAL-PRACTICE):** Obtain the half-range sine series of (f(x)=x) on ((0,L)).

The sine coefficients are
\[
b_n=\frac2L\int_0^L x\sin\left(\frac{n\pi x}{L}\right)dx
=\frac{2L(-1)^{n+1}}{n\pi}.
\]

**Answer:**
\[
\boxed{x=\frac{2L}{\pi}\sum_{n=1}^{\infty}
\frac{(-1)^{n+1}}n\sin\left(\frac{n\pi x}{L}\right),
\quad 0<x<L.}
\]

### Example 7 — Fourier sine transform (stated convention)

Use the convention
\[
F_s(\alpha)=\int_0^\infty f(x)\sin(\alpha x)\,dx.
\]

**Question (ORIGINAL-PRACTICE):** Find the Fourier sine transform of (f(x)=e^{-ax}), (a>0).

Using the standard integral,
\[
F_s(\alpha)=\int_0^\infty e^{-ax}\sin(\alpha x)\,dx
=\boxed{\frac{\alpha}{a^2+\alpha^2}}.
\]

If your course uses a normalization factor such as (\sqrt{2/\pi}), include that factor consistently.

---

## 4. Practice set A — standard problems

### A1. Laplace transforms
1. **(ORIGINAL-PRACTICE)** Find (\mathcal L\{4t^3-2t+7\}).
2. **(ORIGINAL-PRACTICE)** Find (\mathcal L\{e^{3t}\sin 2t\}).
3. **(ORIGINAL-PRACTICE)** Find (\mathcal L\{t\cos 2t\}) using the differentiation property in the (s)-domain.
4. **(ORIGINAL-PRACTICE)** Find (\mathcal L\{\cosh 3t\}).

### A2. Inverse Laplace transforms
5. **(ORIGINAL-PRACTICE)** Find (\mathcal L^{-1}\{(3s+7)/((s+1)(s+3))\}).
6. **(ORIGINAL-PRACTICE)** Find (\mathcal L^{-1}\{1/(s^2(s+2))\}).
7. **(ORIGINAL-PRACTICE)** Find (\mathcal L^{-1}\{(s+2)/(s^2+4s+8)\}).
8. **(ORIGINAL-PRACTICE)** Find (\mathcal L^{-1}\{e^{-2s}/s^2\}) using the second shifting theorem.

### A3. Convolution and ODEs
9. **(ORIGINAL-PRACTICE)** Find (\mathcal L^{-1}\{1/(s^2(s^2+4))\}) using convolution or partial fractions.
10. **(ORIGINAL-PRACTICE)** Solve (y'+2y=4), (y(0)=0), using Laplace transforms.
11. **(ORIGINAL-PRACTICE)** Solve (y''+4y=0), (y(0)=0), (y'(0)=2), using Laplace transforms.
12. **(ORIGINAL-PRACTICE)** Solve (y''-y=0), (y(0)=2), (y'(0)=0), using Laplace transforms.

### A4. Fourier series
13. **(ORIGINAL-PRACTICE)** State which Fourier coefficients vanish when (f) is even.
14. **(ORIGINAL-PRACTICE)** Find the Fourier series of (f(x)=x^2) on ((-\pi,\pi)).
15. **(ORIGINAL-PRACTICE)** Find the half-range cosine series of (f(x)=x) on ((0,L)).
16. **(ORIGINAL-PRACTICE)** Explain the value to which a Fourier series converges at a jump discontinuity.

### A5. Fourier transforms
17. **(ORIGINAL-PRACTICE)** Using (F_s(\alpha)=\int_0^\infty f(x)\sin(\alpha x)dx), find the sine transform of (f(x)=1) in the usual convergent/improper-transform sense, or state why a generalized interpretation is needed.
18. **(ORIGINAL-PRACTICE)** Using (F_c(\alpha)=\int_0^\infty f(x)\cos(\alpha x)dx), find the cosine transform of (e^{-ax}), (a>0).
19. **(ORIGINAL-PRACTICE)** State the Fourier transform of (f(x-a)) in terms of (F(\omega)), using the convention (F(\omega)=\int_{-\infty}^{\infty}f(x)e^{-i\omega x}dx).
20. **(ORIGINAL-PRACTICE)** Explain the role of the inverse Fourier transform and why the transform convention must be stated.

## 5. Practice set B — mixed and challenging

21. **(TEXTBOOK-STYLE)** Find the inverse Laplace transform of (1/(s(s+1)^2)).
22. **(ORIGINAL-PRACTICE)** Use Laplace transforms to solve (y''+2y'+y=0), (y(0)=0), (y'(0)=1).
23. **(ORIGINAL-PRACTICE)** Find the Fourier series of the even function (f(x)=|x|) on ((-\pi,\pi)).
24. **(ORIGINAL-PRACTICE)** Derive the half-range sine coefficients for (f(x)=x(L-x)) on ((0,L)).
25. **(ORIGINAL-PRACTICE)** State and apply the convolution theorem to invert (1/(s^2(s^2+1))).
26. **(ORIGINAL-PRACTICE)** Explain the difference between the first shifting theorem in the (s)-domain and the second shifting theorem in the time domain, with one formula for each.

## 6. Answer key — practice sets A and B

| Q | Final answer / key result |
|---|---|
| 1 | (24/s^4-2/s^2+7/s) |
| 2 | (2/((s-3)^2+4)) |
| 3 | ((s^2-4)/(s^2+4)^2) |
| 4 | (s/(s^2-9)) |
| 5 | (2/(s+1)+1/(s+3)), hence (2e^{-t}+e^{-3t}) |
| 6 | (-1/4s+1/2s^2+1/4(s+2)), hence (-1/4+ t/2+e^{-2t}/4) |
| 7 | ((s+2)/((s+2)^2+4)), hence (e^{-2t}\cos2t) |
| 8 | ((t-2)u(t-2)) |
| 9 | (\frac18(1-\cos2t)) |
| 10 | (y=2(1-e^{-2t})) |
| 11 | (y=\sin2t) |
| 12 | (y=e^t+e^{-t}=2\cosh t) |
| 13 | (b_n=0) for all (n\); only cosine terms and the constant term may remain. |
| 14 | (x^2=\frac{\pi^2}{3}+4\sum_{n=1}^{\infty}\frac{(-1)^n}{n^2}\cos(nx)) |
| 15 | (x=\frac L2-\frac{4L}{\pi^2}\sum_{k=0}^{\infty}\frac{\cos((2k+1)\pi x/L)}{(2k+1)^2}) |
| 16 | The arithmetic mean of the left- and right-hand limits. |
| 17 | Not an ordinary convergent improper integral for all (\alpha); interpret distributionally or introduce a convergence factor if that treatment is included. |
| 18 | (a/(a^2+\alpha^2)) |
| 19 | (e^{-i\omega a}F(\omega)) |
| 20 | It reconstructs (f) from its spectrum; constants/signs depend on the declared convention. |
| 21 | (1/4-\frac14e^{-t}+\frac14te^{-t}) |
| 22 | (y=te^{-t}) |
| 23 | (\frac\pi2-\frac4\pi\sum_{k=0}^{\infty}\frac{\cos((2k+1)x)}{(2k+1)^2}) |
| 24 | (b_n=\frac2L\int_0^Lx(L-x)\sin(n\pi x/L)dx=\frac{4L^2(1-(-1)^n)}{n^3\pi^3}) |
| 25 | (1/(s^2(s^2+1))=1/s^2-1/(s^2+1)), so inverse is (t-\sin t). |
| 26 | First shift: (\mathcal L\{e^{at}f(t)\}=F(s-a)). Second shift: (\mathcal L\{u(t-a)f(t-a)\}=e^{-as}F(s)). |

## 7. Mini mock test — Unit III

**Suggested practice time:** 60 minutes. **Total:** 30 marks. Original practice test; not an official paper pattern.

### Section A — short response (3 × 2 = 6 marks)

1. State the Laplace transform of (f'(t)).
2. State the convolution theorem.
3. State the parity rule for Fourier coefficients of an odd function.

### Section B — worked problems (3 × 4 = 12 marks)

4. Find (\mathcal L\{t^2+2\sin3t\}).
5. Find (\mathcal L^{-1}\{(s+4)/((s+2)^2+9)\}).
6. Solve (y'+y=1), (y(0)=0), by Laplace transforms.

### Section C — long problems (2 × 6 = 12 marks)

7. Find the Fourier series of (f(x)=x) on ((-\pi,\pi)).
8. Find the half-range sine series of (f(x)=x) on ((0,L)).

### Mock test answer key

1. (sF(s)-f(0)).
2. (\mathcal L\{f*g\}=F(s)G(s)), with (f*g=\int_0^t f(\tau)g(t-\tau)d\tau).
3. For odd (f), (a_0=a_n=0); only sine coefficients may be nonzero.
4. (2/s^3+6/(s^2+9)).
5. (e^{-2t}\cos3t+\frac23e^{-2t}\sin3t).
6. (y=1-e^{-t}).
7. (2\sum_{n=1}^{\infty}(-1)^{n+1}\sin(nx)/n).
8. (\frac{2L}{\pi}\sum_{n=1}^{\infty}(-1)^{n+1}\sin(n\pi x/L)/n).

## 8. Common mistakes to avoid

1. Forgetting initial-condition terms when transforming derivatives.
2. Applying a shifting theorem without checking whether the shift is in time or in the (s)-domain.
3. Losing a sign while completing the square or decomposing partial fractions.
4. Using convolution without writing the integral limits correctly.
5. Solving an ODE in the transform domain but not applying every initial condition.
6. Calculating both sine and cosine coefficients when parity immediately makes half of them zero.
7. Missing the factor (1/L), (2/L), or the correct interval in Fourier coefficients.
8. Forgetting that a half-range sine/cosine series corresponds to an odd/even extension.
9. Quoting a Fourier transform without stating the convention and normalization.
10. Ignoring convergence behaviour at discontinuities.

## 9. Self-assessment tracker

| Skill | Not started | Learning | Can solve standard | Can solve mixed |
|---|---:|---:|---:|---:|
| Standard Laplace transforms | [ ] | [ ] | [ ] | [ ] |
| Laplace properties and shifting | [ ] | [ ] | [ ] | [ ] |
| Inverse transforms / partial fractions | [ ] | [ ] | [ ] | [ ] |
| Convolution theorem | [ ] | [ ] | [ ] | [ ] |
| ODEs by Laplace transform | [ ] | [ ] | [ ] | [ ] |
| Fourier series and symmetry | [ ] | [ ] | [ ] | [ ] |
| Half-range series | [ ] | [ ] | [ ] | [ ] |
| Fourier / sine / cosine transforms | [ ] | [ ] | [ ] | [ ] |

**Completion target:** solve the mini mock without notes, check all initial conditions, state your Fourier convention, and redo every incorrect problem from a blank page.
