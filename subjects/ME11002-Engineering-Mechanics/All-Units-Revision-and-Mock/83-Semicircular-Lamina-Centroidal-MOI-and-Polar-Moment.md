# Lesson 83 — Semicircular Lamina: Centroidal MOI and Polar Moment

## 1. Geometry

Consider a uniform semicircular lamina of radius $R$, lying above its horizontal diameter. Put the origin at the centre of the full circle, with the x-axis along the diameter and the y-axis as the vertical symmetry axis.

By symmetry, the centroid lies on the y-axis:

$$
\\bar x=0.
$$

We will derive the centroid and the second moments of area about centroidal axes parallel to x and y.

## 2. Step 1 — area

The area is half the area of a full circle:

$$
A=\\frac{\\pi R^2}{2}.
$$

## 3. Step 2 — centroid

Use polar coordinates:

$$
x=r\\cos\\theta,\\qquad y=r\\sin\\theta,
$$

with $0\\leq r\\leq R$ and $0\\leq\\theta\\leq\\pi$.

The first moment about the x-axis is

$$
\\int_A y\\,dA
=\\int_0^\\pi\\int_0^R
(r\\sin\\theta)r\\,dr\\,d\\theta.
$$

Separate the integrals:

$$
=\\left(\\int_0^\\pi\\sin\\theta\\,d\\theta\\right)
\\left(\\int_0^Rr^2\\,dr\\right)
=2\\left(\\frac{R^3}{3}\\right).
$$

Therefore,

$$
\\bar y=\\frac{2R^3/3}{\\pi R^2/2}
=\\frac{4R}{3\\pi}.
$$

The centroid is

$$
\\boxed{\\bar x=0,\\qquad \\bar y=\\frac{4R}{3\\pi}}.
$$

## 4. Step 3 — second moment about the diameter

The second moment about the x-axis (the diameter) is

$$
I_{x,O}=\\int_A y^2\\,dA.
$$

In polar coordinates:

$$
I_{x,O}
=\\int_0^\\pi\\int_0^R
r^2\\sin^2\\theta\\,r\\,dr\\,d\\theta.
$$

The radial integral is $R^4/4$, and the angular integral is $\\pi/2$. Hence,

$$
\\boxed{I_{x,O}=\\frac{\\pi R^4}{8}}.
$$

## 5. Step 4 — centroidal horizontal moment

Use the parallel-axis theorem:

$$
I_{x,O}=I_{x,G}+A\\bar y^2.
$$

Thus,

$$
I_{x,G}=\\frac{\\pi R^4}{8}
-\\frac{\\pi R^2}{2}
\\left(\\frac{4R}{3\\pi}\\right)^2.
$$

Simplifying:

$$
\\boxed{
I_{x,G}=R^4\\left(\\frac\\pi8-\\frac{8}{9\\pi}\\right)
}.
$$

## 6. Step 5 — centroidal vertical moment

The vertical symmetry axis through the origin is also the centroidal vertical axis, because $\\bar x=0$.

A semicircle is exactly half a full circle, and the integrand $x^2$ is symmetric about the x-axis. Therefore,

$$
I_{y,G}=I_{y,O}=\\frac12\\left(\\frac{\\pi R^4}{4}\\right).
$$

Hence,

$$
\\boxed{I_{y,G}=\\frac{\\pi R^4}{8}}.
$$

## 7. Step 6 — numerical example

Let $R=75$ mm.

Centroid:

$$
\\bar y=\\frac{4(75)}{3\\pi}
\\approx31.831\\text{ mm}.
$$

Horizontal centroidal MOI:

$$
I_{x,G}=75^4\\left(\\frac\\pi8-\\frac{8}{9\\pi}\\right)
$$

$$
\\boxed{I_{x,G}\\approx3.473\\times10^6\\text{ mm}^4}.
$$

Vertical centroidal MOI:

$$
I_{y,G}=\\frac{\\pi(75)^4}{8}
$$

$$
\\boxed{I_{y,G}\\approx1.243\\times10^7\\text{ mm}^4}.
$$

Polar second moment about the centroid:

$$
J_G=I_{x,G}+I_{y,G}.
$$

$$
\\boxed{J_G\\approx1.590\\times10^7\\text{ mm}^4}.
$$

## 8. Why the two centroidal moments are different

The semicircle is symmetric about the vertical axis, but it is not symmetric about the horizontal centroidal axis. Its vertical spread and horizontal spread are therefore different.

A symmetry argument can establish $\\bar x=0$, but it does not imply $I_x=I_y$.

## 9. Common exam traps

1. Using the full-circle area rather than half.
2. Using the centroid formula for a quarter-circle instead of a semicircle.
3. Applying the parallel-axis theorem with the wrong sign.
4. Shifting $I_y$ even though its axis already passes through the centroid.
5. Assuming the two centroidal moments are equal.
6. Confusing polar second moment $J_G$ with mass moment of inertia.

## 10. Challenge practice

### Problem A

For a semicircle of radius 120 mm, find the centroid distance from its diameter.

**Answer check:** $\\bar y=160/\\pi\\approx50.93$ mm.

### Problem B

If the radius is tripled, by what factor do the area moments increase?

**Answer:** By $3^4=81$.

### Problem C

Why is $I_{y,G}$ half the full-circle value about the same vertical axis?

**Answer:** The integrand $x^2$ and the circular region are symmetric about the horizontal axis. The upper and lower semicircles contribute equal amounts to the full-circle integral.

## 11. Exam workflow

**Identify symmetry → calculate area → integrate the first moment → find centroid → calculate moments about convenient axes → shift only axes that need shifting → obtain the polar moment.**
