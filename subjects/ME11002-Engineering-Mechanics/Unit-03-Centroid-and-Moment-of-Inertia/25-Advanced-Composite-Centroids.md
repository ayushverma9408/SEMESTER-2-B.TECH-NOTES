# Lesson 25 — Advanced Composite Centroids

> **Goal:** Solve composite-centroid problems involving multiple shapes, cut-outs, symmetry and non-obvious reference axes.

## 1. The calculation is a weighted average

For components with signed areas $A_i$ and centroid coordinates $(x_i,y_i)$:

$$\bar x=\frac{\sum A_ix_i}{\sum A_i},\qquad
\bar y=\frac{\sum A_iy_i}{\sum A_i}$$

A removed region is assigned negative area. All coordinates must use the same origin and axes.

The most important skill is not memorising the formula. It is building a correct component table.

## 2. A systematic workflow

1. Sketch the complete shape and mark a single origin.
2. Identify rectangles, triangles, circles, semicircles or other standard pieces.
3. Decide whether overlapping areas must be subtracted.
4. Give every hole a negative area.
5. Locate each component centroid from the common origin.
6. Calculate $A_ix_i$ and $A_iy_i$.
7. Divide the summed first moments by the total signed area.
8. Check symmetry and whether the answer is physically plausible.

## 3. Worked example — T-section

A T-section is made from:
- A flange 120 mm wide and 20 mm thick.
- A web 20 mm wide and 100 mm high, placed centrally below the flange.

Take the bottom of the web as the origin. The web extends from $y=0$ to 100 mm; the flange sits on top from $y=100$ to 120 mm.

By vertical symmetry:

$$\bar x=60\text{ mm}$$

For the vertical coordinate:

| Part | Area (mm²) | Centroid height (mm) | $A_iy_i$ (mm³) |
|---|---:|---:|---:|
| Web | $20(100)=2000$ | 50 | 100000 |
| Flange | $120(20)=2400$ | 110 | 264000 |
| Total | 4400 | — | 364000 |

$$\bar y=\frac{364000}{4400}=\boxed{82.727\text{ mm}}$$

The centroid lies below the flange centre because the web area is concentrated lower down.

## 4. Worked example — rectangle with an eccentric circular hole

A rectangular plate is 160 mm wide and 100 mm high. A circular hole of radius 20 mm has centre $(110,50)$ mm. Find the centroid of the remaining plate from the lower-left corner.

Rectangle:

$$A_1=160(100)=16000\text{ mm}^2,\quad (x_1,y_1)=(80,50)$$

Hole, treated as negative area:

$$A_2=-\pi(20)^2=-400\pi\text{ mm}^2$$

$$ (x_2,y_2)=(110,50)$$

Total signed area:

$$A=16000-400\pi$$

First moments:

$$\sum A_ix_i=16000(80)-400\pi(110)$$

$$\sum A_iy_i=16000(50)-400\pi(50)$$

Therefore:

$$\bar x=\frac{1280000-44000\pi}{16000-400\pi}
\approx77.443\text{ mm}$$

$$\bar y=50\text{ mm}$$

The horizontal centroid shifts left, away from the hole. The vertical coordinate remains unchanged because the hole and rectangle are both symmetric about $y=50$ mm.

## 5. When symmetry helps

For a shape symmetric about a vertical line $x=c$, the centroid must satisfy $\bar x=c$. You may calculate only $\bar y$.

For a shape symmetric about a horizontal line $y=c$, the centroid must satisfy $\bar y=c$.

For double symmetry, the centroid is at the intersection of the symmetry axes.

Do not assume symmetry just because the outer boundary looks symmetric: an off-centre hole can destroy it.

## 6. Advanced issue — overlapping components

Suppose a shape is represented by two rectangles that overlap. Adding both full areas counts the overlap twice. Subtract the overlap once as a negative component.

This is the same inclusion-exclusion principle used in area calculations.

## 7. Practice problems

### Problem A — stepped section

A vertical rectangle 30 mm wide and 120 mm high has a horizontal rectangle 90 mm wide and 20 mm high attached at its top, centred on the vertical rectangle. Find the centroid height from the bottom.

**Solution:**

Vertical rectangle: $A_1=3600$ mm², $y_1=60$ mm.

Top rectangle: $A_2=1800$ mm², $y_2=130$ mm.

$$\bar y=\frac{3600(60)+1800(130)}{5400}
=\boxed{83.33\text{ mm}}$$

### Problem B — symmetry

A plate has a vertical axis of symmetry at $x=75$ mm. What is the centroid's x-coordinate?

**Answer:** $\bar x=75$ mm.

### Problem C — effect of a hole

A circular hole is removed from the right side of a symmetric rectangle. In which direction does the centroid shift?

**Answer:** To the left, away from the removed area.

## 8. Exam traps

- Forgetting the hole's negative first moment.
- Using the centre of a component as its coordinate when the origin is elsewhere.
- Double-counting overlapping regions.
- Assuming symmetry after an asymmetric cut-out.
- Rounding component areas too early.

---
**Next:** Calculate the second moment of area of built-up sections about a common axis.
