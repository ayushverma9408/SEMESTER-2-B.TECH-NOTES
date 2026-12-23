# Lesson 22 — Centroid of Composite Areas and Cut-outs

> **Goal:** Break a complicated plane figure into simple shapes, calculate their individual areas and combine their first moments.

## 1. The composite-area method

A composite area is made by joining or removing simple shapes such as rectangles, triangles, circles and semicircles.

For each component $i$, record:
- Area $A_i$.
- Centroid coordinates $(x_i,y_i)$ measured from one common reference origin.

Then:

$$\boxed{\bar x=\frac{\sum A_i x_i}{\sum A_i}}$$

$$\boxed{\bar y=\frac{\sum A_i y_i}{\sum A_i}}$$

These equations are weighted averages. Larger areas have a greater influence on the centroid.

## 2. How to handle a hole

A removed portion is treated as a **negative area**.

For a hole:
- Enter its area as negative.
- Keep its centroid coordinates measured from the same origin.
- Include its negative first moments in the sums.

This is mathematically equivalent to subtracting the removed area and its first moment.

## 3. A reliable calculation table

| Part | Signed area $A_i$ | $x_i$ | $y_i$ | $A_ix_i$ | $A_iy_i$ |
|---|---:|---:|---:|---:|---:|
| Shape 1 | $A_1$ | $x_1$ | $y_1$ | $A_1x_1$ | $A_1y_1$ |
| Shape 2 | $A_2$ | $x_2$ | $y_2$ | $A_2x_2$ | $A_2y_2$ |
| Hole | $-A_h$ | $x_h$ | $y_h$ | $-A_hx_h$ | $-A_hy_h$ |
| Total | $\sum A_i$ | — | — | $\sum A_ix_i$ | $\sum A_iy_i$ |

The final centroid coordinates are the last two totals divided by the signed total area.

## 4. Worked example — L-shaped plate

An L-shaped area consists of:
- A vertical rectangle 2 cm wide and 6 cm high, from $x=0$ to 2 and $y=0$ to 6.
- A horizontal rectangle 6 cm wide and 2 cm high, from $x=0$ to 6 and $y=0$ to 2.

The two rectangles overlap in a 2 cm by 2 cm square. Subtract the overlap once.

Take the origin at the lower-left corner.

| Part | Area (cm²) | $x_i$ (cm) | $y_i$ (cm) | $A_ix_i$ | $A_iy_i$ |
|---|---:|---:|---:|---:|---:|
| Vertical rectangle | 12 | 1 | 3 | 12 | 36 |
| Horizontal rectangle | 12 | 3 | 1 | 36 | 12 |
| Overlap (subtract) | -4 | 1 | 1 | -4 | -4 |
| **Total** | **20** | — | — | **44** | **44** |

Therefore:

$$\bar x=\frac{44}{20}=2.2\text{ cm}$$

$$\bar y=\frac{44}{20}=2.2\text{ cm}$$

**Answer:** The centroid is at $(2.2,2.2)$ cm.

## 5. Worked example — rectangular plate with a circular hole

A rectangle is 10 cm wide and 6 cm high. A circular hole of radius 1 cm is centred at $(7,3)$ cm. Find the centroid of the remaining area, measured from the rectangle's lower-left corner.

### Step 1: Rectangle

$$A_1=10(6)=60\text{ cm}^2$$

Its centroid is $(5,3)$ cm.

### Step 2: Circular hole

Treat the hole as negative area:

$$A_2=-\pi(1)^2=-\pi\text{ cm}^2$$

Its centroid is $(7,3)$ cm.

### Step 3: Combine areas

$$\sum A_i=60-\pi$$

$$\sum A_ix_i=60(5)-7\pi=300-7\pi$$

$$\sum A_iy_i=60(3)-3\pi=180-3\pi$$

Thus:

$$\bar x=\frac{300-7\pi}{60-\pi}\approx4.890\text{ cm}$$

$$\bar y=\frac{180-3\pi}{60-\pi}=3.000\text{ cm}$$

**Answer:** $(\bar x,\bar y)\approx(4.890,3.000)$ cm.

The centroid shifts away from the hole, as expected.

## 6. Choosing an origin strategically

A good origin makes coordinates simple:
- Use a corner for rectangles and L-shapes.
- Use a symmetry axis when one exists.
- Use a common base or centreline for repeated components.

Changing the origin changes the numerical coordinates but not the physical centroid. If the origin is shifted, every component coordinate must be shifted consistently.

## 7. Advanced checks

1. **Bounds check:** The centroid of a positive area must lie within its bounding box, though it need not lie inside the material itself for a concave or perforated shape.
2. **Symmetry check:** If the final shape is symmetric about a vertical line, $\bar x$ must lie on that line.
3. **Hole check:** Removing material shifts the centroid away from the removed region.
4. **Area check:** The total signed area must be positive for a nonempty plate.

## 8. Practice

### Problem A

A rectangle 8 cm by 4 cm has a circular hole of radius 1 cm centred at $(6,2)$ cm. Find the centroid of the remaining area from the lower-left corner.

**Solution:**

$$\bar x=\frac{32(4)-\pi(6)}{32-\pi}\approx3.785\text{ cm}$$

$$\bar y=\frac{32(2)-\pi(2)}{32-\pi}=2\text{ cm}$$

### Problem B

Why is a hole assigned negative area?

**Answer:** Because the hole removes both area and its first moment from the original figure.

### Problem C

A composite shape is symmetric about $x=5$ cm. What must be the centroid's x-coordinate?

**Answer:** $\bar x=5$ cm.

---
**Next:** Pappus's centroid theorems and surfaces/volumes of revolution.
