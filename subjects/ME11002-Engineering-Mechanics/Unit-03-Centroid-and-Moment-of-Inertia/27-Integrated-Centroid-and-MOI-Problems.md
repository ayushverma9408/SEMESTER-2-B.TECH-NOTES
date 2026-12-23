# Lesson 27 — Integrated Centroid and Moment-of-Inertia Problems

> **Goal:** Combine centroid calculations and the parallel-axis theorem in longer exam-style problems.

## 1. The order matters

For a composite section whose required axis passes through its own centroid, the safe order is:

1. Choose the reference origin.
2. Calculate signed areas and component centroid coordinates.
3. Find the composite centroid.
4. Calculate each component's centroidal second moment.
5. Shift each component to the composite centroidal axis.
6. Add solid components and subtract holes.
7. Check units and symmetry.

Do not apply the parallel-axis theorem about the composite centroid before finding where that centroid is.

## 2. Integrated example — rectangular plate with an eccentric hole

A rectangular plate is 120 mm wide and 80 mm high. A circular hole of radius 10 mm has centre $(90,40)$ mm. Find:
1. The centroid of the remaining area.
2. The second moment of area about the remaining area's horizontal centroidal axis.

Take the lower-left corner as origin.

### Part A — centroid

Rectangle:

$$A_r=120(80)=9600\text{ mm}^2,\quad (x_r,y_r)=(60,40)$$

Hole:

$$A_h=-\pi(10)^2=-100\pi\text{ mm}^2,\quad (x_h,y_h)=(90,40)$$

Total area:

$$A=9600-100\pi\approx9285.84\text{ mm}^2$$

First moment about the y-axis:

$$\sum A_ix_i=9600(60)-100\pi(90)$$

Therefore:

$$\bar x=\frac{576000-9000\pi}{9600-100\pi}
\approx58.98\text{ mm}$$

Both the rectangle and hole are symmetric about $y=40$ mm:

$$\boxed{\bar y=40\text{ mm}}$$

### Part B — horizontal centroidal second moment

The horizontal centroidal axis of the remaining section is at $y=40$ mm. It passes through the centroids of both the rectangle and the hole, so no parallel-axis shift is needed.

Rectangle:

$$I_{x,r}=\frac{120(80)^3}{12}=5,120,000\text{ mm}^4$$

Hole:

$$I_{x,h}=\frac{\pi(10)^4}{4}=2500\pi\text{ mm}^4$$

Subtract:

$$I_x=5,120,000-2500\pi$$

$$\boxed{I_x\approx5.1121\times10^6\text{ mm}^4}$$

The eccentricity is horizontal, so it changes $\bar x$ but does not require a shift for the horizontal-axis second moment.

## 3. Integrated example — unequal rectangles forming a stepped section

A section consists of two non-overlapping rectangles:
- Lower rectangle: 80 mm wide and 20 mm high, with its bottom at $y=0$.
- Upper rectangle: 30 mm wide and 60 mm high, centred on the lower rectangle and placed directly above it.

Find the centroid height and the horizontal centroidal second moment.

### Step 1: Centroid

Lower rectangle:

$$A_1=80(20)=1600\text{ mm}^2,\quad y_1=10\text{ mm}$$

Upper rectangle:

$$A_2=30(60)=1800\text{ mm}^2,\quad y_2=20+30=50\text{ mm}$$

$$\bar y=\frac{1600(10)+1800(50)}{1600+1800}$$

$$\boxed{\bar y=31.176\text{ mm}}$$

By vertical symmetry, $\bar x=40$ mm.

### Step 2: Moment of inertia

Lower rectangle's centroidal value:

$$I_{G1}=\frac{80(20)^3}{12}=53,333.33\text{ mm}^4$$

Distance to composite centroid:

$$d_1=31.176-10=21.176\text{ mm}$$

$$I_1=I_{G1}+1600(21.176)^2
\approx770,941\text{ mm}^4$$

Upper rectangle's centroidal value:

$$I_{G2}=\frac{30(60)^3}{12}=540,000\text{ mm}^4$$

$$d_2=50-31.176=18.824\text{ mm}$$

$$I_2=I_{G2}+1800(18.824)^2
\approx1,178,400\text{ mm}^4$$

Total:

$$\boxed{I_x\approx1.949\times10^6\text{ mm}^4}$$

Values are rounded for display; keep more digits in intermediate calculations.

## 4. Integrated example — annular area

A circular plate has outer radius 50 mm and a concentric circular hole of radius 20 mm. Find the polar second moment about the common centre.

By symmetry the centroid is the common centre.

$$J_O=\frac{\pi}{2}(R^4-r^4)$$

$$=\frac{\pi}{2}(50^4-20^4)$$

$$=\frac{\pi}{2}(6,250,000-160,000)$$

$$\boxed{J_O=3,045,000\pi\text{ mm}^4}$$

## 5. Conceptual questions

**Q1. Can the centroid lie outside the material?**

Yes. For some concave or perforated shapes, the geometric centroid can lie in an empty region.

**Q2. Does moving an area farther from an axis increase its second moment?**

For a parallel shift, yes: $I=I_G+Ad^2$. The additional term is non-negative.

**Q3. If a hole is moved to the right in a symmetric plate, what happens?**

The centroid shifts away from the hole. The horizontal-axis moment may remain unchanged only in special geometries where the hole and the outer shape share that axis.

**Q4. What is the difference between $I$ and $J$?**

$I_x$ or $I_y$ is about a specified in-plane axis. $J_O=I_x+I_y$ is the polar second moment about the perpendicular axis through O.

## 6. Problem-solving checklist

- [ ] One common origin for every component.
- [ ] Negative areas for all holes.
- [ ] Correct component centroid coordinates.
- [ ] Composite centroid found before centroidal MOI.
- [ ] Parallel-axis distance measured perpendicular to the axis.
- [ ] Holes subtracted from both area and moment calculations.
- [ ] Final units are length⁴.
- [ ] Symmetry and physical direction checked.

---
**Next:** Unit III challenging mock test with worked solutions.
