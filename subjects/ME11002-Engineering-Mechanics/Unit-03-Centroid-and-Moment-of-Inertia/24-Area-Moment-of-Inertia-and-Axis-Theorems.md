# Lesson 24 — Area Moment of Inertia and Axis Theorems

> **Goal:** Understand how area is distributed relative to an axis and calculate second moments of area for common sections.

## 1. What is area moment of inertia?

The **second moment of area** (often called area moment of inertia) measures how strongly a plane area is distributed away from a chosen axis.

For a small area element $dA$ at perpendicular distance $y$ from the x-axis:

$$dI_x=y^2\,dA$$

For the whole area:

$$\boxed{I_x=\int_A y^2\,dA}$$

Similarly, about the y-axis:

$$\boxed{I_y=\int_A x^2\,dA}$$

The square makes material farther from the axis contribute much more strongly.

**Important:** This is a geometric property of an area. It is not mass moment of inertia, which uses mass and is used in rotational dynamics.

## 2. Units

If dimensions are in millimetres, area moment of inertia has units of mm⁴. If dimensions are in metres, the unit is m⁴.

Never report area moment of inertia in mm² or kg m².

## 3. Rectangle about its centroidal axes

Consider a rectangle of width $b$ and height $h$, centred at the origin.

For the horizontal centroidal x-axis:

$$I_x=\int_A y^2\,dA$$

Use a horizontal strip of width $b$ and thickness $dy$:

$$I_x=b\int_{-h/2}^{h/2}y^2\,dy$$

$$I_x=b\left[\frac{y^3}{3}\right]_{-h/2}^{h/2}$$

Therefore:

$$\boxed{I_x=\frac{bh^3}{12}}$$

By symmetry, about the vertical centroidal y-axis:

$$\boxed{I_y=\frac{hb^3}{12}}$$

Notice that the dimension perpendicular to the axis is cubed.

## 4. Rectangle about its base

Using a horizontal strip from $y=0$ to $h$:

$$I_{\text{base}}=b\int_0^h y^2\,dy$$

$$\boxed{I_{\text{base}}=\frac{bh^3}{3}}$$

This is four times the centroidal value:

$$\frac{bh^3/3}{bh^3/12}=4$$

## 5. Parallel-axis theorem

If an axis is parallel to a centroidal axis and is at perpendicular distance $d$, then:

$$\boxed{I=I_G+Ad^2}$$

where:
- $I$ is the second moment about the shifted axis.
- $I_G$ is the second moment about the parallel centroidal axis.
- $A$ is the area.
- $d$ is the distance between the axes.

The theorem applies to parallel axes, not to axes at arbitrary angles.

### Worked example

A rectangle is 100 mm wide and 200 mm high. Find its second moment of area about its bottom edge.

Centroidal horizontal-axis value:

$$I_G=\frac{bh^3}{12}=\frac{100(200)^3}{12}$$

Area:

$$A=100(200)=20000\text{ mm}^2$$

Distance from centroid to base:

$$d=100\text{ mm}$$

Using the parallel-axis theorem:

$$I_{\text{base}}=I_G+Ad^2$$

$$=\frac{100(200)^3}{12}+20000(100)^2$$

$$\boxed{I_{\text{base}}=1.3333\times10^8\text{ mm}^4}$$

This agrees with $bh^3/3$.

## 6. Perpendicular-axis theorem

For a plane lamina in the xy-plane, let the z-axis pass through the same point and be perpendicular to the plane.

Then:

$$\boxed{I_z=I_x+I_y}$$

This theorem applies to a **plane area** and mutually perpendicular axes through the same point. It is not a general rule for arbitrary three-dimensional bodies.

## 7. Polar moment of area

The polar second moment about a point O is:

$$\boxed{J_O=\int_A r^2\,dA}$$

where $r$ is the distance of the area element from O.

For perpendicular x- and y-axes through O:

$$\boxed{J_O=I_x+I_y}$$

For a solid circular area of radius $R$, about its centre:

$$I_x=I_y=\frac{\pi R^4}{4}$$

Therefore:

$$\boxed{J_O=\frac{\pi R^4}{2}}$$

For a circular annulus with outer radius $R$ and inner radius $r$:

$$\boxed{J_O=\frac{\pi}{2}(R^4-r^4)}$$

## 8. Centroidal second moment of a triangle

For a triangle of base $b$ and height $h$, the second moment about its base is:

$$I_{\text{base}}=\frac{bh^3}{12}$$

Its area is $A=bh/2$, and its centroid is at distance $h/3$ from the base.

Using the parallel-axis theorem:

$$I_G=I_{\text{base}}-A\left(\frac h3\right)^2$$

$$=\frac{bh^3}{12}-\frac{bh}{2}\frac{h^2}{9}$$

$$\boxed{I_G=\frac{bh^3}{36}}$$

This is about the horizontal centroidal axis parallel to the base.

## 9. Composite areas and holes

For a composite section, calculate each component's second moment about the required axis:

$$I=\sum_i\left(I_{G_i}+A_i d_i^2\right)$$

For a hole, subtract its contribution:

$$I_{\text{net}}=I_{\text{outer}}-I_{\text{hole}}$$

Use the same reference axis and the correct centroid-to-axis distance for each component.

## 10. Worked example — circular section

A solid circular section has diameter 40 mm. Find its centroidal area moment of inertia about a diameter and its polar moment about the centre.

Radius:

$$R=20\text{ mm}$$

Area moment about a diameter:

$$I_x=\frac{\pi R^4}{4}=\frac{\pi(20)^4}{4}$$

$$\boxed{I_x=40000\pi\text{ mm}^4\approx125664\text{ mm}^4}$$

By symmetry $I_y=I_x$, so:

$$J_O=I_x+I_y=80000\pi\text{ mm}^4$$

## 11. Common exam traps

- Cubing the wrong dimension in a rectangle formula.
- Using $I=I_G+Ad^2$ when the axes are not parallel.
- Applying the perpendicular-axis theorem to a three-dimensional body.
- Forgetting to subtract a hole.
- Mixing area moment of inertia with mass moment of inertia.
- Using mm² instead of mm⁴.
- Measuring $d$ from an edge rather than from the centroidal axis.

## 12. Practice

1. A rectangle has $b=60$ mm and $h=120$ mm. Find $I_x$ about its centroidal horizontal axis.  
   **Answer:** $60(120)^3/12=8.64\times10^6$ mm⁴.

2. For the same rectangle, find $I_x$ about its base.  
   **Answer:** $60(120)^3/3=3.456\times10^7$ mm⁴.

3. A circle has radius 10 mm. Find its polar second moment at the centre.  
   **Answer:** $\pi(10)^4/2=5000\pi$ mm⁴.

4. State the parallel-axis theorem.  
   **Answer:** $I=I_G+Ad^2$, for parallel axes.

---
**Next:** Unit III integrated centroid and moment-of-inertia problems, followed by a challenging mock test.
