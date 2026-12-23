# Lesson 26 — Composite Sections and Parallel-Axis Applications

> **Goal:** Calculate area moments of inertia of built-up sections by shifting each component's centroidal value to a common axis.

## 1. Why composite-section calculations are different

A composite section may contain several rectangles, triangles or circles. Their individual centroidal moments are usually known, but the required axis may not pass through each component's centroid.

For each component:

$$I_{\text{about required axis}}=I_{G_i}+A_id_i^2$$

Here:
- $I_{G_i}$ is the component's moment of area about its own centroidal axis parallel to the required axis.
- $A_i$ is its area.
- $d_i$ is the perpendicular distance between those parallel axes.

Then add the contributions:

$$\boxed{I=\sum_i(I_{G_i}+A_id_i^2)}$$

For holes, subtract their contributions.

## 2. Common centroidal formulas

| Shape | Axis | Centroidal second moment |
|---|---|---|
| Rectangle $b\times h$ | Horizontal through centroid | $bh^3/12$ |
| Rectangle $b\times h$ | Vertical through centroid | $hb^3/12$ |
| Triangle, base $b$, height $h$ | Horizontal through centroid, parallel to base | $bh^3/36$ |
| Circle, radius $R$ | Any centroidal diameter | $\pi R^4/4$ |
| Semicircle, radius $R$ | Horizontal centroidal axis parallel to diameter | $\pi R^4/8- A(4R/3\pi)^2$, where $A=\pi R^2/2$ |

The perpendicular dimension is the one that gets cubed for a rectangle.

## 3. Worked example — T-section about its horizontal centroidal axis

Use the T-section from Lesson 25:
- Web: 20 mm wide and 100 mm high.
- Flange: 120 mm wide and 20 mm thick, on top of the web.
- Overall height: 120 mm.
- Centroid height from the bottom: $\bar y=82.727$ mm.

### Step 1: Web contribution

Web area:

$$A_w=20(100)=2000\text{ mm}^2$$

Web centroid height: $y_w=50$ mm.

Distance to the overall centroid:

$$d_w=82.727-50=32.727\text{ mm}$$

Web's own centroidal moment:

$$I_{Gw}=\frac{20(100)^3}{12}=1,666,666.67\text{ mm}^4$$

Shifted contribution:

$$I_w=I_{Gw}+A_wd_w^2$$

$$I_w\approx1,666,666.67+2000(32.7273)^2$$

$$I_w\approx3,808,815\text{ mm}^4$$

### Step 2: Flange contribution

Flange area:

$$A_f=120(20)=2400\text{ mm}^2$$

Flange centroid height: $y_f=110$ mm.

$$d_f=110-82.727=27.273\text{ mm}$$

Own centroidal moment:

$$I_{Gf}=\frac{120(20)^3}{12}=80,000\text{ mm}^4$$

Shifted contribution:

$$I_f=80,000+2400(27.2727)^2
\approx1,865,124\text{ mm}^4$$

### Step 3: Add

$$I_x=I_w+I_f$$

$$\boxed{I_x\approx5.674\times10^6\text{ mm}^4}$$

Small differences may arise from rounding the centroid coordinate.

## 4. Worked example — rectangle with a circular hole

A 100 mm by 80 mm rectangle has a circular hole of radius 10 mm centred on the rectangle's horizontal and vertical symmetry axes. Find the second moment of area about the horizontal centroidal axis.

Because the hole is concentric, the remaining centroid remains at the rectangle centre.

Rectangle:

$$I_{x,r}=\frac{100(80)^3}{12}
=4,266,666.67\text{ mm}^4$$

Circular hole:

$$I_{x,h}=\frac{\pi(10)^4}{4}
=2500\pi\text{ mm}^4$$

Subtract:

$$I_x=4,266,666.67-2500\pi$$

$$\boxed{I_x\approx4.259\times10^6\text{ mm}^4}$$

## 5. Choosing the correct axis

If the question asks for the centroidal horizontal axis:
1. Find the composite centroid first.
2. For each component, find its vertical distance from the composite centroid.
3. Use each component's horizontal centroidal formula.
4. Apply the parallel-axis theorem and add.

If the question asks for a bottom edge or another external axis, measure each component's distance to that axis directly, or calculate the composite centroid first and shift the total centroidal moment.

Both methods should agree.

## 6. Polar moment for a composite plane area

At a point O:

$$J_O=I_x+I_y$$

Both $I_x$ and $I_y$ must be about perpendicular axes through the same point O. For a composite region, add each component's polar contribution about O; subtract holes.

## 7. A useful verification

For any component shifted away from its centroidal axis:

$$I=I_G+Ad^2\geq I_G$$

The shifted moment cannot be smaller than the centroidal moment about the parallel axis. If your result is smaller, check the sign or the axis distance.

## 8. Practice

### Problem A

A rectangle is 40 mm wide and 100 mm high. Find its centroidal horizontal second moment.

$$I_x=\frac{40(100)^3}{12}
=\boxed{3.3333\times10^6\text{ mm}^4}$$

### Problem B

The same rectangle is shifted to an axis parallel to its centroidal horizontal axis and 50 mm away. Find the new second moment.

Area $A=4000$ mm²:

$$I=3.3333\times10^6+4000(50)^2$$

$$\boxed{I=13.3333\times10^6\text{ mm}^4}$$

### Problem C

Why is a hole's moment subtracted?

**Answer:** The hole is absent material; its area contribution and second moment must be removed from the full outer shape.

---
**Next:** Integrated, multi-stage centroid and second-moment problems with careful axis selection.
