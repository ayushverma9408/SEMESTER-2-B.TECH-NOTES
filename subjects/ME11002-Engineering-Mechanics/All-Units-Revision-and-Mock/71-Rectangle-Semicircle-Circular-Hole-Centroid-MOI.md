# Lesson 71 — Composite Plate: Rectangle, Semicircle and Circular Hole

## 1. Why this geometry is useful

This problem combines three different area types:

- a rectangle;
- a semicircular extension;
- a circular hole.

The circular hole is treated as negative area. The semicircle requires a centroid offset from its straight diameter. For the second moment of area, every component must be shifted to the centroid of the **remaining** shape.

## 2. Geometry

A rectangle is 100 mm wide and 80 mm high, with lower-left corner at \((0,0)\).

A semicircle of radius 40 mm is attached to the rectangle's right vertical edge. Its vertical diameter lies on \(x=100\), and it extends to the right. A circular hole of radius 15 mm is centred at \((40,40)\).

Find the centroid and the centroidal moments of area \(I_x\) and \(I_y\) of the remaining plate.

The shape is symmetric about the horizontal line \(y=40\), so immediately:

$$
\boxed{\bar y=40\text{ mm}}.
$$

## 3. Step 1 — signed-area table

For a semicircle, the centroid lies a distance \(4r/(3\pi)\) from its straight diameter, measured towards the curved part.

| Component | Signed area (mm²) | \(x_i\) (mm) | \(y_i\) (mm) |
|---|---:|---:|---:|
| Rectangle | \(+8000\) | 50 | 40 |
| Semicircle | \(+800\pi\) | \(100+160/(3\pi)\) | 40 |
| Circular hole | \(-225\pi\) | 40 | 40 |

The semicircle centroid coordinate is

$$
x_s=100+\frac{4(40)}{3\pi}
=116.977\text{ mm}.
$$

Total area:

$$
A=8000+800\pi-225\pi
$$

$$
\boxed{A=9806.42\text{ mm}^2}.
$$

## 4. Step 2 — horizontal centroid coordinate

Use the signed first moment:

$$
\bar x=\frac{\sum A_ix_i}{\sum A_i}.
$$

Substitute:

$$
\bar x=
\frac{8000(50)+800\pi(116.977)-225\pi(40)}
{9806.416}.
$$

Therefore,

$$
\boxed{\bar x=67.886\text{ mm}}.
$$

The centroid lies to the right of the rectangle's centre because the semicircular extension adds area on the right. The hole pulls the centroid slightly towards its own centre.

## 5. Step 3 — centroidal moments of the components

### Rectangle

For width \(b=100\) mm and height \(h=80\) mm:

$$
I_{x,r}=\frac{bh^3}{12}
=\frac{100(80)^3}{12}
=4.2667\times10^6\text{ mm}^4,
$$

$$
I_{y,r}=\frac{hb^3}{12}
=\frac{80(100)^3}{12}
=6.6667\times10^6\text{ mm}^4.
$$

### Semicircle

For a semicircle of radius \(r\), its moment about the horizontal symmetry axis through its centroid is

$$
I_{x,s}=\frac{\pi r^4}{8}.
$$

For \(r=40\) mm:

$$
I_{x,s}=1.00531\times10^6\text{ mm}^4.
$$

About its vertical diameter, the semicircle has moment \(\pi r^4/8\). Shift this axis to the semicircle centroid using the parallel-axis theorem:

$$
I_{y,s}=\frac{\pi r^4}{8}
-\left(\frac{\pi r^2}{2}\right)
\left(\frac{4r}{3\pi}\right)^2.
$$

Thus,

$$
I_{y,s}\approx2.80978\times10^5\text{ mm}^4.
$$

### Circular hole

For a circular hole of radius 15 mm:

$$
I_{x,h}=I_{y,h}=\frac{\pi r^4}{4}
$$

$$
I_{x,h}=I_{y,h}=3.97608\times10^4\text{ mm}^4.
$$

Because it is a hole, both its area and its centroidal moment are subtracted.

## 6. Step 4 — moment of inertia about the final centroid

The parallel-axis theorem gives

$$
I_x=\sum\left(I_{x,i}+A_i(y_i-\bar y)^2\right).
$$

All component centroids lie on \(y=40\), and \(\bar y=40\). Hence there are no vertical shift terms:

$$
I_x=I_{x,r}+I_{x,s}-I_{x,h}.
$$

Therefore,

$$
\boxed{I_x=5.2322\times10^6\text{ mm}^4}.
$$

For the vertical centroidal axis:

$$
I_y=\sum\left(I_{y,i}+A_i(x_i-\bar x)^2\right).
$$

Use positive areas for the rectangle and semicircle, and negative area for the hole. Substitution gives

$$
\boxed{I_y=1.4974\times10^7\text{ mm}^4}.
$$

## 7. Checks and interpretation

- The centroid has \(\bar x=67.886\) mm, between the rectangle and semicircular extension.
- The horizontal centroid remains at 40 mm because the entire geometry is symmetric about that line.
- \(I_y>I_x\), which is reasonable for a shape whose overall horizontal spread exceeds its vertical spread.
- Both moments have units mm⁴.
- The hole's parallel-axis contribution is subtracted as well as its own centroidal moment.

## 8. Common exam traps

1. Using \(r/2\) as the semicircle centroid offset. The correct offset is \(4r/(3\pi)\).
2. Forgetting that the semicircle's vertical centroidal MOI requires an axis shift from its diameter.
3. Subtracting the hole area but adding its MOI.
4. Shifting the semicircle from the wrong reference axis.
5. Recomputing \(\bar y\) despite obvious horizontal symmetry.

## 9. Challenge practice

### Problem A

If the circular hole is moved to \((40,20)\) mm, is \(\bar y=40\) still valid?

**Answer:** No. The symmetry about \(y=40\) is broken, so both centroid coordinates must be recalculated.

### Problem B

What is the polar area moment about the composite centroid?

**Answer check:** \(J_G=I_x+I_y\approx2.0206\times10^7\text{ mm}^4\).

### Problem C

Why is the semicircle's \(I_y\) about its centroid smaller than \(\pi r^4/8\)?

**Answer:** The diameter axis is offset from the semicircle centroid. The parallel-axis theorem subtracts \(A d^2\) when moving from the diameter to the centroidal parallel axis.

## 10. Reliable workflow

Sketch → identify symmetry → signed-area table → centroid → component centroidal moments → parallel-axis shifts → subtract holes → physical and unit checks.
