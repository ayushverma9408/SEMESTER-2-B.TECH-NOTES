# Lesson 67 — Composite Area with Circular and Triangular Cut-outs

## 1. The signed-area method

A composite-section problem with holes is easiest when each removed part is treated as a **negative area**.

For each component, record:

- signed area \(A_i\);
- centroid coordinates \((x_i,y_i)\);
- centroidal second moments \(I_{x,i}\) and \(I_{y,i}\).

Then

$$
\bar{x}=\frac{\sum A_ix_i}{\sum A_i},
\qquad
\bar{y}=\frac{\sum A_iy_i}{\sum A_i}.
$$

For second moments about the centroidal axes of the complete section, use the parallel-axis theorem:

$$
I_x=\sum\left(I_{x,i}+A_i(y_i-\bar y)^2\right),
$$

$$
I_y=\sum\left(I_{y,i}+A_i(x_i-\bar x)^2\right).
$$

For a hole, its area and its own centroidal moment are both subtracted. The squared distance remains positive; the signed area carries the subtraction.

## 2. Geometry

A rectangular plate is 200 mm wide and 120 mm high, with its lower-left corner at the origin.

Two portions are removed:

1. A circular hole of radius 20 mm centred at \((50,60)\) mm.
2. A right-triangular cut-out with vertices \((140,120)\), \((200,120)\) and \((200,60)\) mm.

Find the centroid and the centroidal area moments of inertia \(I_x\) and \(I_y\) of the remaining area.

## 3. Step 1 — component areas and centroids

Use the rectangle as positive area and the two cut-outs as negative areas.

| Component | Signed area (mm²) | \(x_i\) (mm) | \(y_i\) (mm) |
|---|---:|---:|---:|
| Rectangle | \(+24000\) | 100 | 60 |
| Circular hole | \(-400\pi\) | 50 | 60 |
| Triangular hole | \(-1800\) | 180 | 100 |

The triangle centroid is the average of its three vertex coordinates:

$$
x_t=\frac{140+200+200}{3}=180\text{ mm},
$$

$$
y_t=\frac{120+120+60}{3}=100\text{ mm}.
$$

Total remaining area:

$$
A=24000-400\pi-1800
$$

$$
\boxed{A=20943.36\text{ mm}^2}.
$$

## 4. Step 2 — centroid

The first moment about the y-axis is

$$
\sum A_ix_i
=24000(100)-400\pi(50)-1800(180).
$$

Therefore,

$$
\boxed{\bar{x}=96.124\text{ mm}}.
$$

Similarly,

$$
\sum A_iy_i
=24000(60)-400\pi(60)-1800(100),
$$

giving

$$
\boxed{\bar{y}=56.562\text{ mm}}.
$$

The centroid shifts left because the triangular cut-out removes more area on the right. The circular hole is centred on the rectangle's horizontal midline, so it does not shift the vertical coordinate by itself.

## 5. Step 3 — each component's centroidal moments

### Rectangle

For width \(b=200\) mm and height \(h=120\) mm:

$$
I_{x,r}=\frac{bh^3}{12}
=\frac{200(120)^3}{12}
=28.8\times10^6\text{ mm}^4,
$$

$$
I_{y,r}=\frac{hb^3}{12}
=\frac{120(200)^3}{12}
=80.0\times10^6\text{ mm}^4.
$$

### Circular hole

For radius \(r=20\) mm, about either centroidal diameter:

$$
I_{x,c}=I_{y,c}=\frac{\pi r^4}{4}
=40000\pi
=125663.71\text{ mm}^4.
$$

### Triangular hole

The right triangle has base \(b=60\) mm and height \(h=60\) mm. About its own centroidal axes parallel to its horizontal and vertical legs:

$$
I_{x,t}=\frac{bh^3}{36}
=360000\text{ mm}^4,
$$

$$
I_{y,t}=\frac{hb^3}{36}
=360000\text{ mm}^4.
$$

## 6. Step 4 — shift every component to the final centroid

For the x-axis:

$$
I_x=\sum\left(I_{x,i}+A_i(y_i-\bar y)^2\right).
$$

Substituting the rectangle, circular hole and triangular hole with their signed areas gives

$$
I_x\approx 25,186,812\text{ mm}^4.
$$

Thus,

$$
\boxed{I_x=2.519\times10^7\text{ mm}^4}.
$$

For the y-axis:

$$
I_y=\sum\left(I_{y,i}+A_i(x_i-\bar x)^2\right),
$$

which gives

$$
\boxed{I_y=6.454\times10^7\text{ mm}^4}.
$$

The values are rounded to three significant figures.

## 7. Independent checks

- The remaining area is positive and smaller than the original rectangle.
- The centroid lies inside the remaining plate and shifts away from the large triangular cut-out.
- \(I_y>I_x\), which is reasonable because the original rectangle is much wider than it is tall.
- The units of area are mm²; the units of area moment of inertia are mm⁴.
- A hole is subtracted twice in the MOI calculation: once through its own centroidal moment and once through its parallel-axis contribution.

## 8. Common mistakes

1. Using the rectangle's centroid as the final centroid.
2. Forgetting that the triangular hole has a centroid at the average of its vertices.
3. Subtracting the cut-out area but adding its moment of inertia.
4. Using \(A_i(x_i-\bar x)^2\) in the formula for \(I_x\). The x-axis moment uses **vertical** distances.
5. Confusing area moment of inertia with mass moment of inertia.

## 9. Practice

### Problem A

If the circular hole is moved from \((50,60)\) to \((50,40)\) mm without changing its radius, which centroid coordinate changes?

**Answer:** Both \(\bar{x}\) and \(\bar{y}\) remain affected by the hole's location; \(\bar{y}\) changes because the hole's vertical first moment changes, while \(\bar{x}\) does not change because its x-coordinate remains 50 mm.

### Problem B

Why is the triangle's centroidal moment \(bh^3/36\), rather than \(bh^3/12\)?

**Answer:** \(bh^3/12\) is the moment about the base axis. The centroidal axis is parallel to the base but shifted, so the parallel-axis theorem gives the smaller centroidal value \(bh^3/36\).

### Problem C

State the correct units for the polar area moment \(J_O\).

**Answer:** mm⁴, because \(J_O=I_x+I_y\).

## 10. Exam workflow

Draw the geometry and axes → make a signed-area table → calculate the centroid → calculate each component's centroidal MOI → shift each component to the final centroid → subtract holes → check magnitude, direction and units.
