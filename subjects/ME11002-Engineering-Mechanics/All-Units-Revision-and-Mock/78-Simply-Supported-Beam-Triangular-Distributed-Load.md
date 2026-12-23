# Lesson 78 — Simply Supported Beam under a Triangular Distributed Load

## 1. What makes a triangular load different?

A uniformly distributed load has a constant intensity. A triangular load changes linearly along the beam, so its resultant does not act at the midpoint.

For a triangular load that rises from zero to maximum intensity $w_0$ over length $L$:

- resultant magnitude is the triangle's area, $W=\\frac12w_0L$;
- its line of action is at $2L/3$ from the zero-intensity end, or $L/3$ from the maximum-intensity end.

## 2. Worked problem

A simply supported beam AB has span 6 m. It carries a downward triangular distributed load that increases linearly from zero at A to 6 kN/m at B.

Determine:

1. the support reactions;
2. the shear-force function;
3. the bending-moment function;
4. the location and value of maximum bending moment.

Use positive sagging bending moment.

## 3. Step 1 — replace the triangular load by its resultant

The resultant is the area under the load-intensity diagram:

$$
W=\\frac12(6)(6)=18\\text{ kN}.
$$

It acts at

$$
x_W=\\frac23(6)=4\\text{ m from A}.
$$

This location is not at the midpoint. The load is heavier near B, so its resultant lies closer to B.

## 4. Step 2 — calculate reactions

Let the upward reactions be $R_A$ and $R_B$.

Vertical equilibrium:

$$
R_A+R_B=18. \\tag{1}
$$

Taking moments about A:

$$
6R_B-18(4)=0.
$$

Therefore,

$$
\\boxed{R_B=12\\text{ kN}},
\\qquad
\\boxed{R_A=6\\text{ kN}}.
$$

Check: the reactions add to 18 kN, the total applied load.

## 5. Step 3 — derive the load intensity at a general position

Let $x$ be measured from A. Since the intensity increases linearly from 0 to 6 kN/m over 6 m,

$$
w(x)=\\frac{6}{6}x=x\\text{ kN/m}.
$$

The downward load between A and a section at $x$ is the area of a smaller triangle:

$$
W_x=\\frac12x(x)=\\frac{x^2}{2}\\text{ kN}.
$$

Its centroid is $2x/3$ from A, so its distance from the section is $x/3$.

## 6. Step 4 — shear-force function

Using vertical equilibrium of the left segment:

$$
V(x)=R_A-W_x.
$$

Hence,

$$
\\boxed{V(x)=6-\\frac{x^2}{2}\\text{ kN}},
\\qquad 0\\leq x\\leq6.
$$

At A just to the right, $V(0^+)=+6$ kN.

At B just to the left,

$$
V(6^-)=6-\\frac{36}{2}=-12\\text{ kN}.
$$

The upward reaction at B produces a final jump of 12 kN, returning the shear to zero.

## 7. Step 5 — bending-moment function

Take moments about the cut section:

$$
M(x)=R_Ax-W_x\\left(\\frac{x}{3}\\right).
$$

Substitute $W_x=x^2/2$:

$$
M(x)=6x-\\frac{x^3}{6}.
$$

Therefore,

$$
\\boxed{M(x)=6x-\\frac{x^3}{6}\\text{ kN m}}.
$$

At A, $M(0)=0$. At B,

$$
M(6)=36-36=0,
$$

as required for simple supports.

## 8. Step 6 — locate maximum bending moment

A stationary bending moment occurs where

$$
\\frac{dM}{dx}=V(x)=0.
$$

Thus,

$$
6-\\frac{x^2}{2}=0
\\quad\\Rightarrow\\quad
x^2=12.
$$

The position inside the span is

$$
\\boxed{x=2\\sqrt3\\approx3.464\\text{ m from A}}.
$$

Substitute into the moment function. Since $x^2=12$,

$$
M_{\\max}=6x-\\frac{x(12)}{6}=4x.
$$

Therefore,

$$
\\boxed{M_{\\max}=8\\sqrt3\\approx13.856\\text{ kN m}}.
$$

The shear changes from positive to negative at this point, so the bending moment has a maximum there.

## 9. Shape of the diagrams

- Load-intensity diagram: straight line rising from zero to 6 kN/m.
- Shear-force diagram: curved quadratic function.
- Bending-moment diagram: cubic function.
- Bending moment is zero at both simple supports.

Do not draw a straight-line shear diagram for a triangular distributed load. The slope of the shear diagram changes with the load intensity.

## 10. Common exam traps

1. Placing the triangular resultant at $L/2$.
2. Using $L/3$ from the wrong end.
3. Treating the varying load as a constant load.
4. Forgetting that $dV/dx=-w(x)$ and $dM/dx=V(x)$ under the stated convention.
5. Finding a zero-shear point but not checking whether it is a maximum or minimum.
6. Forgetting the support reaction jump at B.

## 11. Challenge practice

### Problem A

The maximum intensity is increased to 9 kN/m while the span remains 6 m. Find the reactions and maximum bending moment.

**Answer check:** Total load = 27 kN; $R_A=9$ kN; $R_B=18$ kN; maximum moment = $18\\sqrt3\\approx31.18$ kN m.

### Problem B

If the triangular load is reversed, with maximum intensity at A and zero at B, where does the resultant act?

**Answer:** At $L/3$ from A, the maximum-intensity end.

### Problem C

Why is maximum bending moment not necessarily at midspan?

**Answer:** It occurs where shear is zero (or at a boundary/couple discontinuity), and the load distribution need not be symmetric.

## 12. Exam workflow

**Find triangular-load area → locate its centroid → calculate reactions → express the partial load as a function of x → derive V(x) → integrate or take moments for M(x) → set V=0 → check endpoints and signs.**
