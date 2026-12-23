# Lesson 28 — Unit III Challenging Mock Test and Worked Solutions

> **Purpose:** Test centroid, composite areas, Pappus's theorems and area moments of inertia using original multi-step questions.

<badge color="info">Practice paper · 40 marks</badge>

**Suggested time:** 75 minutes. Attempt the questions before reading the solutions. The problems are original practice questions, not reproduced textbook questions.

## Section A — Concepts (8 marks)

### Q1. (2 marks)

State the formula for the centroid of a composite plane area and explain how a hole is represented.

### Q2. (2 marks)

State Pappus's second centroid theorem and one important condition for its use.

### Q3. (2 marks)

State the parallel-axis theorem for area moment of inertia. What does $d$ represent?

### Q4. (2 marks)

Distinguish area moment of inertia from mass moment of inertia.

## Section B — Numerical problems (24 marks)

### Q5. T-section centroid (5 marks)

A T-section has a flange 150 mm wide and 20 mm thick. A web 20 mm wide and 100 mm high is centrally attached below the flange. Find the centroid height measured from the bottom of the web.

### Q6. Plate with a circular hole (5 marks)

A rectangular plate is 100 mm wide and 60 mm high. A circular hole of radius 10 mm is centred at $(70,30)$ mm, measured from the lower-left corner. Find the centroid of the remaining plate.

### Q7. Pappus theorem (4 marks)

A rectangle 5 cm wide and 8 cm high revolves about an axis along one of its vertical sides. Find the generated volume.

### Q8. Rectangle — shifted axis (5 marks)

A rectangle is 50 mm wide and 100 mm high. Find its second moment of area about a horizontal axis parallel to its centroidal horizontal axis and passing along its bottom edge.

### Q9. Annulus (5 marks)

An annular plane area has outer radius 30 mm and inner radius 10 mm. Find its polar second moment about the common centre.

## Section C — Integrated reasoning (8 marks)

### Q10. Composite section (8 marks)

A section consists of:
- A lower rectangle 100 mm wide and 20 mm high, with its bottom at $y=0$.
- An upper rectangle 40 mm wide and 60 mm high, centred on the lower rectangle and placed directly above it.

Find:
1. The centroid height from the bottom.
2. The horizontal centroidal second moment of area.

---

# Worked Solutions

## Q1. Composite centroid

For signed component areas:

$$\bar x=\frac{\sum A_ix_i}{\sum A_i},\qquad
\bar y=\frac{\sum A_iy_i}{\sum A_i}$$

A hole is assigned negative area so that its area and first moments are subtracted.

## Q2. Pappus's second theorem

When a plane area $A$ revolves through one complete turn about an axis in its plane that does not intersect the area, the generated volume is:

$$V=2\pi\bar r A$$

Here $\bar r$ is the perpendicular distance of the area's centroid from the axis. The non-intersection condition is important for the standard form of the theorem.

## Q3. Parallel-axis theorem

$$I=I_G+Ad^2$$

$I_G$ is the second moment about the parallel centroidal axis, $A$ is area and $d$ is the perpendicular distance between the two axes.

## Q4. Area versus mass moment

Area moment of inertia uses area and has units of length⁴. It measures geometric distribution relative to an axis. Mass moment of inertia uses mass and has units such as kg m²; it measures resistance to angular acceleration in rotational dynamics.

## Q5. T-section centroid

Web:

$$A_w=20(100)=2000\text{ mm}^2,\quad y_w=50\text{ mm}$$

Flange:

$$A_f=150(20)=3000\text{ mm}^2,\quad y_f=100+10=110\text{ mm}$$

Total area:

$$A=5000\text{ mm}^2$$

Centroid height:

$$\bar y=\frac{2000(50)+3000(110)}{5000}$$

$$=\frac{430000}{5000}=\boxed{86\text{ mm}}$$

## Q6. Plate with a circular hole

Rectangle:

$$A_r=100(60)=6000\text{ mm}^2,\quad (x_r,y_r)=(50,30)$$

Hole:

$$A_h=-\pi(10)^2=-100\pi\text{ mm}^2$$

Hole centre: $(70,30)$ mm.

Total signed area:

$$A=6000-100\pi$$

Horizontal first moment:

$$\sum A_ix_i=6000(50)-100\pi(70)$$

$$\bar x=\frac{300000-7000\pi}{6000-100\pi}
\approx48.895\text{ mm}$$

Both regions are symmetric about $y=30$ mm, so:

$$\boxed{\bar y=30\text{ mm}}$$

Thus:

$$\boxed{(\bar x,\bar y)\approx(48.895,30)\text{ mm}}$$

## Q7. Pappus theorem

Rectangle area:

$$A=5(8)=40\text{ cm}^2$$

The centroid is 2.5 cm from the vertical axis along the rectangle's side.

$$V=2\pi(2.5)(40)$$

$$\boxed{V=200\pi\text{ cm}^3\approx628.32\text{ cm}^3}$$

This is a cylinder of radius 5 cm and height 8 cm.

## Q8. Rectangle about its bottom edge

Given $b=50$ mm and $h=100$ mm.

Centroidal horizontal-axis moment:

$$I_G=\frac{bh^3}{12}
=\frac{50(100)^3}{12}
=4,166,666.67\text{ mm}^4$$

Area:

$$A=50(100)=5000\text{ mm}^2$$

Distance from centroid to bottom edge:

$$d=50\text{ mm}$$

Parallel-axis theorem:

$$I_{\text{bottom}}=I_G+Ad^2$$

$$=4,166,666.67+5000(50)^2$$

$$\boxed{I_{\text{bottom}}=16,666,666.67\text{ mm}^4}$$

Check:

$$\frac{bh^3}{3}=\frac{50(100)^3}{3}
=16,666,666.67\text{ mm}^4$$

## Q9. Annular polar moment

For an annulus:

$$J_O=\frac{\pi}{2}(R^4-r^4)$$

With $R=30$ mm and $r=10$ mm:

$$J_O=\frac{\pi}{2}(30^4-10^4)$$

$$=\frac{\pi}{2}(810000-10000)$$

$$\boxed{J_O=400000\pi\text{ mm}^4
\approx1.2566\times10^6\text{ mm}^4}$$

## Q10. Integrated composite section

### Part 1 — centroid

Lower rectangle:

$$A_1=100(20)=2000\text{ mm}^2,\quad y_1=10\text{ mm}$$

Upper rectangle:

$$A_2=40(60)=2400\text{ mm}^2,\quad y_2=20+30=50\text{ mm}$$

Total area:

$$A=4400\text{ mm}^2$$

$$\bar y=\frac{2000(10)+2400(50)}{4400}
=\frac{140000}{4400}$$

$$\boxed{\bar y=31.818\text{ mm}}$$

By symmetry, the centroid lies on the vertical centreline, at $\bar x=50$ mm.

### Part 2 — horizontal centroidal second moment

Lower rectangle:

$$I_{G1}=\frac{100(20)^3}{12}
=66,666.67\text{ mm}^4$$

$$d_1=31.818-10=21.818\text{ mm}$$

$$I_1=66,666.67+2000(21.818)^2
\approx1,018,733\text{ mm}^4$$

Upper rectangle:

$$I_{G2}=\frac{40(60)^3}{12}
=720,000\text{ mm}^4$$

$$d_2=50-31.818=18.182\text{ mm}$$

$$I_2=720,000+2400(18.182)^2
\approx1,513,388\text{ mm}^4$$

Add:

$$I_x=I_1+I_2$$

$$\boxed{I_x\approx2.5321\times10^6\text{ mm}^4}$$

The displayed value is rounded; using the exact centroid $140000/4400$ gives approximately $2.5321\times10^6$ mm⁴.

---

## Unit III — Quick Formula Sheet

| Quantity | Formula |
|---|---|
| Composite centroid, x-coordinate | $\bar x=\sum A_ix_i/\sum A_i$ |
| Composite centroid, y-coordinate | $\bar y=\sum A_iy_i/\sum A_i$ |
| Rectangle centroidal $I_x$ | $bh^3/12$ |
| Rectangle centroidal $I_y$ | $hb^3/12$ |
| Triangle centroidal axis parallel to base | $bh^3/36$ |
| Circle about a diameter | $\pi R^4/4$ |
| Parallel-axis theorem | $I=I_G+Ad^2$ |
| Perpendicular-axis theorem | $I_z=I_x+I_y$ |
| Polar moment | $J_O=I_x+I_y$ |
| Pappus surface area | $S=2\pi\bar rL$ |
| Pappus volume | $V=2\pi\bar rA$ |

## Final exam checklist

- Identify the origin and axes before calculating.
- Treat holes as negative areas and negative moments.
- Find the composite centroid before using its centroidal moment.
- Use the parallel-axis theorem only for parallel axes.
- Use Pappus's first theorem for a curve and second theorem for an area.
- Check whether the axis intersects the generating region.
- Write units: centroid in length, area in length², second moment in length⁴.

**Unit III complete:** Lessons 21–28 cover centroid fundamentals, composite sections, Pappus's theorems and area moments of inertia.
