# Lesson 75 — L-Section: Centroid and Centroidal Moments of Area

## 1. Geometry and reference axes

Consider an L-shaped plate formed from:

- a vertical rectangle 20 mm wide and 100 mm high;
- a horizontal rectangle 120 mm wide and 20 mm high;
- the 20 mm by 20 mm corner square counted in both rectangles.

Take the lower-left outer corner as the origin. The vertical leg lies along the left edge and the horizontal leg along the bottom edge.

The overlap square must be subtracted once. This avoids counting the same material twice.

## 2. Step 1 — signed-area table

| Part | Area \(A_i\) (mm²) | \(x_i\) (mm) | \(y_i\) (mm) |
|---|---:|---:|---:|
| Vertical rectangle | +2000 | 10 | 50 |
| Horizontal rectangle | +2400 | 60 | 10 |
| Overlap square | -400 | 10 | 10 |
| Total | 4000 | — | — |

Total area:

$$
A=2000+2400-400=4000\text{ mm}^2.
$$

## 3. Step 2 — centroid

The horizontal coordinate is

$$
\bar x=\frac{\sum A_ix_i}{\sum A_i}.
$$

$$
\bar x=
\frac{2000(10)+2400(60)-400(10)}{4000}.
$$

Therefore,

$$
\boxed{\bar x=40\text{ mm}}.
$$

Similarly,

$$
\bar y=
\frac{2000(50)+2400(10)-400(10)}{4000},
$$

so

$$
\boxed{\bar y=30\text{ mm}}.
$$

The centroid is measured from the outer lower-left corner, not from the inside corner of the L.

## 4. Step 3 — calculate \(I_x\) about the centroidal horizontal axis

Use the parallel-axis theorem for each signed component:

$$
I_x=\sum\left(I_{x,i}^{(c)}+A_i(y_i-\bar y)^2\right).
$$

### Vertical rectangle

Its own centroidal horizontal moment is

$$
I_{x,v}^{(c)}=\frac{bh^3}{12}
=\frac{20(100)^3}{12}
=1.6667\times10^6\text{ mm}^4.
$$

Its shift is \(50-30=20\) mm:

$$
I_{x,v}=1.6667\times10^6+2000(20)^2
=2.4667\times10^6.
$$

### Horizontal rectangle

$$
I_{x,h}^{(c)}=\frac{120(20)^3}{12}
=0.0800\times10^6\text{ mm}^4.
$$

Its shift is \(10-30=-20\) mm:

$$
I_{x,h}=0.0800\times10^6+2400(20)^2
=1.0400\times10^6.
$$

### Overlap square

$$
I_{x,o}^{(c)}=\frac{20(20)^3}{12}
=13333.3\text{ mm}^4.
$$

Its shifted contribution is

$$
I_{x,o}=13333.3+400(20)^2
=173333.3\text{ mm}^4.
$$

Subtract the overlap:

$$
I_x=2.4667\times10^6+1.0400\times10^6
-0.1733\times10^6.
$$

Thus,

$$
\boxed{I_x=3.3333\times10^6\text{ mm}^4}.
$$

## 5. Step 4 — calculate \(I_y\)

Use

$$
I_y=\sum\left(I_{y,i}^{(c)}+A_i(x_i-\bar x)^2\right).
$$

For the vertical rectangle:

$$
I_{y,v}^{(c)}=\frac{100(20)^3}{12}
=66666.7,
$$

$$
I_{y,v}=66666.7+2000(10-40)^2
=1.8667\times10^6.
$$

For the horizontal rectangle:

$$
I_{y,h}^{(c)}=\frac{20(120)^3}{12}
=2.8800\times10^6,
$$

$$
I_{y,h}=2.8800\times10^6+2400(60-40)^2
=3.8400\times10^6.
$$

For the overlap square:

$$
I_{y,o}^{(c)}=13333.3,
$$

$$
I_{y,o}=13333.3+400(10-40)^2
=373333.3.
$$

Therefore,

$$
I_y=1.8667\times10^6+3.8400\times10^6
-0.3733\times10^6,
$$

giving

$$
\boxed{I_y=5.3333\times10^6\text{ mm}^4}.
$$

## 6. Final results

| Property | Result |
|---|---:|
| Area | 4000 mm² |
| \(\bar x\) | 40 mm |
| \(\bar y\) | 30 mm |
| \(I_x\) | \(3.3333\times10^6\) mm⁴ |
| \(I_y\) | \(5.3333\times10^6\) mm⁴ |

The polar second moment about the centroid is

$$
J_G=I_x+I_y
=8.6667\times10^6\text{ mm}^4.
$$

## 7. Common exam traps

1. Counting the overlap square twice.
2. Subtracting the overlap area but forgetting to subtract its moment contribution.
3. Using the wrong rectangle formula: \(I_x=bh^3/12\), \(I_y=hb^3/12\).
4. Using distances from the origin instead of distances from the final centroid in the parallel-axis theorem.
5. Reporting area moments in mm² rather than mm⁴.

## 8. Challenge practice

### Problem A

If the vertical leg height is increased from 100 mm to 140 mm, which entries in the area table and centroid calculation must change?

**Answer:** The vertical rectangle's area and centroid coordinate change. Its centroidal MOI and parallel-axis distance also need recalculation.

### Problem B

Why can the overlap square be treated as negative area?

**Answer:** The two positive rectangles form a union that counts the overlap twice. Subtracting one copy leaves the actual L-shaped region.

### Problem C

Calculate the radius of gyration about the centroidal x-axis.

**Answer check:** \(k_x=\sqrt{I_x/A}\approx28.87\) mm.

## 9. Exam workflow

**Choose a reference origin → split into simple shapes → subtract overlaps → find centroid → calculate each own-centroid MOI → apply parallel-axis shifts → subtract overlap contribution → check dimensions.**
