# Lesson 79 — Quarter-Circle Lamina: Centroid and Centroidal Moments of Area

## 1. Geometry and symmetry

Consider a uniform quarter-circular lamina of radius $R$, occupying the first quadrant. The two straight sides lie along the positive x- and y-axes, and the curved boundary joins $(R,0)$ to $(0,R)$.

The shape is symmetric about the line $y=x$. Therefore,

$$
\\bar x=\\bar y.
$$

We will derive the centroid and the area moments of inertia about the centroidal axes parallel to the two straight sides.

## 2. Step 1 — area

The area is one quarter of a full circle:

$$
A=\\frac{\\pi R^2}{4}.
$$

## 3. Step 2 — centroid from first moments

Use polar coordinates:

$$
x=r\\cos\\theta,\\qquad y=r\\sin\\theta,
$$

where $0\\leq r\\leq R$ and $0\\leq\\theta\\leq\\pi/2$. The area element is $dA=r\\,dr\\,d\\theta$.

The first moment about the y-axis is

$$
\\int_A x\\,dA
=\\int_0^{\\pi/2}\\int_0^R
(r\\cos\\theta)r\\,dr\\,d\\theta.
$$

Separate the integrals:

$$
=\\left(\\int_0^{\\pi/2}\\cos\\theta\\,d\\theta\\right)
\\left(\\int_0^Rr^2\\,dr\\right)
=1\\cdot\\frac{R^3}{3}.
$$

Therefore,

$$
\\bar x=\\frac{R^3/3}{\\pi R^2/4}
=\\frac{4R}{3\\pi}.
$$

By symmetry, $\\bar y=\\bar x$. Thus,

$$
\\boxed{\\bar x=\\bar y=\\frac{4R}{3\\pi}}.
$$

The centroid lies on the 45° symmetry line.

## 4. Step 3 — second moment about the x-axis through the corner

The second moment about the x-axis is

$$
I_{x,O}=\\int_A y^2\\,dA.
$$

In polar coordinates:

$$
I_{x,O}
=\\int_0^{\\pi/2}\\int_0^R
(r\\sin\\theta)^2r\\,dr\\,d\\theta.
$$

$$
=\\left(\\int_0^{\\pi/2}\\sin^2\\theta\\,d\\theta\\right)
\\left(\\int_0^Rr^3\\,dr\\right).
$$

Using the standard integrals,

$$
I_{x,O}=\\frac{\\pi}{4}\\cdot\\frac{R^4}{4}
=\\frac{\\pi R^4}{16}.
$$

By symmetry,

$$
I_{y,O}=\\frac{\\pi R^4}{16}.
$$

These axes pass through the corner O, not through the centroid.

## 5. Step 4 — shift to centroidal axes

The parallel-axis theorem gives

$$
I_{x,G}=I_{x,O}-A\\bar y^2.
$$

Substitute $A=\\pi R^2/4$ and $\\bar y=4R/(3\\pi)$:

$$
I_{x,G}
=\\frac{\\pi R^4}{16}
-\\frac{\\pi R^2}{4}
\\left(\\frac{4R}{3\\pi}\\right)^2.
$$

Simplifying,

$$
\\boxed{
I_{x,G}=R^4\\left(\\frac{\\pi}{16}-\\frac{4}{9\\pi}\\right)
}.
$$

Similarly,

$$
\\boxed{
I_{y,G}=R^4\\left(\\frac{\\pi}{16}-\\frac{4}{9\\pi}\\right)
}.
$$

The equality is expected because the shape is symmetric about $y=x$.

## 6. Step 5 — numerical example

Let $R=100$ mm.

Centroid:

$$
\\bar x=\\bar y=\\frac{400}{3\\pi}
\\approx42.44\\text{ mm}.
$$

Centroidal moments:

$$
I_{x,G}=I_{y,G}
=100^4\\left(\\frac{\\pi}{16}-\\frac{4}{9\\pi}\\right).
$$

$$
\\boxed{I_{x,G}=I_{y,G}\\approx5.488\\times10^6\\text{ mm}^4}.
$$

Polar second moment about the centroid:

$$
J_G=I_{x,G}+I_{y,G}
$$

$$
\\boxed{J_G\\approx1.098\\times10^7\\text{ mm}^4}.
$$

## 7. A deeper check: product of inertia

About the corner axes,

$$
I_{xy,O}=\\int_A xy\\,dA.
$$

Using polar coordinates:

$$
I_{xy,O}
=\\int_0^{\\pi/2}\\int_0^R
r^2\\sin\\theta\\cos\\theta\\,r\\,dr\\,d\\theta
=\\frac{R^4}{8}.
$$

Shift to centroidal axes:

$$
I_{xy,G}=I_{xy,O}-A\\bar x\\bar y.
$$

Hence,

$$
I_{xy,G}
=R^4\\left(\\frac18-\\frac{4}{9\\pi}\\right).
$$

This is positive for the chosen x-y axes. The principal axes are rotated relative to these axes; the symmetry line $y=x$ is one principal direction.

## 8. Common exam traps

1. Using the full-circle area instead of one quarter.
2. Forgetting the polar area element $dA=r\\,dr\\,d\\theta$.
3. Confusing an axis through the corner with a centroidal axis.
4. Adding the parallel-axis term when shifting from the corner axis to the centroid; here it must be subtracted.
5. Assuming $I_{xy,G}=0$ merely because the shape has a symmetry line. It is zero only when axes are aligned with appropriate symmetry/principal directions.
6. Reporting area moments in mm² instead of mm⁴.

## 9. Challenge practice

### Problem A

For a quarter-circle of radius 60 mm, find the centroid coordinates.

**Answer check:** $\\bar x=\\bar y=4(60)/(3\\pi)\\approx25.46$ mm.

### Problem B

If the radius is doubled, by what factor does the centroidal area moment of inertia change?

**Answer:** It increases by $2^4=16$, because area moment of inertia scales with the fourth power of length.

### Problem C

Why are $I_{x,G}$ and $I_{y,G}$ equal?

**Answer:** The lamina is symmetric about the line $y=x$, which interchanges the x and y directions.

## 10. Exam workflow

**Sketch axes → use symmetry → calculate area → evaluate first moments → find centroid → calculate corner-axis MOI → apply the parallel-axis theorem → check units and symmetry.**
