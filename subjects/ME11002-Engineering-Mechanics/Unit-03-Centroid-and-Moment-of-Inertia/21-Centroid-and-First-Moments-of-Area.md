# Lesson 21 — Centroid and First Moments of Area

> **Goal:** Understand where the geometric centre of an area lies and calculate it using first moments.

## 1. What is a centroid?

The **centroid** is the geometric centre of a line, area or volume. For a uniform thin plate, its centroid is the balance point.

For a plane area, the centroid coordinates are written $(\bar x,\bar y)$:
- $\bar x$ is the horizontal coordinate of the centroid.
- $\bar y$ is the vertical coordinate of the centroid.

The centroid depends on geometry, not on the material's density. If the plate has uniform thickness and density, its centre of mass coincides with its area centroid.

## 2. First moment of area

Consider a small area element $dA$ at coordinates $(x,y)$.

Its first moment about the y-axis is $x\,dA$. Its first moment about the x-axis is $y\,dA$.

For the complete area:

$$Q_y=\int_A x\,dA,\qquad Q_x=\int_A y\,dA$$

The centroid is defined by:

$$\boxed{\bar x=\frac{\int_A x\,dA}{A}=\frac{Q_y}{A}}$$

$$\boxed{\bar y=\frac{\int_A y\,dA}{A}=\frac{Q_x}{A}}$$

Here $A=\int_A dA$ is the total area.

**Memory tip:** To find $\bar x$, use the first moment about the y-axis. To find $\bar y$, use the first moment about the x-axis.

## 3. Symmetry shortcuts

If an area has a vertical axis of symmetry, its centroid lies on that axis. If it has a horizontal axis of symmetry, its centroid lies on that axis.

A rectangle's centroid is at its geometric centre. A circle's centroid is at its centre.

Use symmetry before integration. It can eliminate half the work.

## 4. Standard centroid results

| Shape | Centroid location |
|---|---|
| Rectangle, width $b$, height $h$ | $b/2$ from either vertical side and $h/2$ from either horizontal side |
| Triangle, base $b$, height $h$ | $h/3$ above the base; equivalently $2h/3$ from the opposite vertex |
| Semicircle, radius $R$ | $4R/(3\pi)$ from its diameter along its symmetry axis |
| Quarter-circle, radius $R$ | $4R/(3\pi)$ from each straight bounding radius |
| Full circle | At its centre |

For the triangle, the centroid is the intersection of its medians.

## 5. Derivation — centroid of a triangle

Take a triangle with its base on the x-axis, base length $b$, and height $h$. Let the vertex be at height $h$.

At height $y$, the horizontal width of the triangle decreases linearly from $b$ at $y=0$ to zero at $y=h$:

$$w(y)=b\left(1-\frac yh\right)$$

A horizontal strip has area:

$$dA=w(y)\,dy=b\left(1-\frac yh\right)dy$$

Total area:

$$A=\int_0^h b\left(1-\frac yh\right)dy=\frac{bh}{2}$$

First moment about the x-axis:

$$Q_x=\int_0^h yb\left(1-\frac yh\right)dy=\frac{bh^2}{6}$$

Therefore:

$$\bar y=\frac{Q_x}{A}=\frac{bh^2/6}{bh/2}=\boxed{\frac h3}$$

## 6. Worked example — centroid of a right triangle

A right triangle has vertices $(0,0)$, $(6,0)$ and $(0,3)$, with dimensions in metres. Find its centroid.

For a triangle, the centroid coordinates are the averages of the three vertex coordinates:

$$\bar x=\frac{0+6+0}{3}=2\text{ m}$$

$$\bar y=\frac{0+0+3}{3}=1\text{ m}$$

**Answer:** $(\bar x,\bar y)=(2,1)$ m.

## 7. Worked example — semicircle

A semicircular area has radius $R=6$ cm, with its diameter on the x-axis and curved part above it.

By symmetry:

$$\bar x=0$$

The centroid lies on the vertical symmetry axis, at:

$$\bar y=\frac{4R}{3\pi}=\frac{24}{3\pi}=\frac8\pi$$

$$\boxed{\bar y\approx2.546\text{ cm}}$$

The centroid is closer to the diameter than to the top of the semicircle.

## 8. Continuous-area integration strategy

For a region bounded by $y=f(x)$ above the x-axis from $x=a$ to $x=b$, use a vertical strip:

$$dA=y\,dx$$

Then:

$$A=\int_a^b y\,dx$$

$$\bar x=\frac{1}{A}\int_a^b x y\,dx$$

$$\bar y=\frac{1}{A}\int_a^b \frac{y}{2}\,y\,dx
=\frac{1}{2A}\int_a^b y^2\,dx$$

The last expression uses the centroid of a thin vertical rectangular strip, which is at height $y/2$.

## 9. Common mistakes

- Mixing up first moments about the x- and y-axes.
- Measuring coordinates from different origins in the same calculation.
- Using a triangle's $h/3$ from the vertex instead of from the base.
- Applying a symmetry shortcut to a shape that is not symmetric.
- Confusing area centroid with centre of mass for a non-uniform plate.

## 10. Practice

1. A rectangle is 8 cm wide and 4 cm high. Find its centroid from its lower-left corner.  
   **Answer:** $(4,2)$ cm.

2. A triangle has base 9 cm and height 6 cm. How far is its centroid above the base?  
   **Answer:** $6/3=2$ cm.

3. A semicircle has radius 3 cm. Find the distance of its centroid from the diameter.  
   **Answer:** $4(3)/(3\pi)=4/\pi\approx1.273$ cm.

---
**Next:** Centroids of composite areas, including cut-outs and holes.
