# Lesson 63 — Composite Area with a Triangular Cut-out: Centroid and MOI

> A removed region is treated as negative area. Its centroid and centroidal second moment must be referred to the same axes as the original plate.

## Problem

A rectangular plate is 160 mm wide and 100 mm high, with its lower-left corner at the origin. A right-triangular cut-out is removed from its lower-right corner. The triangle has vertices (100,0), (160,0) and (160,60), all dimensions in mm.

Find:
1. The centroid of the remaining area.
2. The second moment of area about the horizontal centroidal axis.

## Step 1: Define the component areas

Rectangle:

$$A_1=160(100)=16000\text{ mm}^2$$

Its centroid is:

$$(x_1,y_1)=(80,50)\text{ mm}$$

Triangular cut-out:

$$A_2=-\frac12(60)(60)=-1800\text{ mm}^2$$

Its right angle is at (160,0). The centroid of a right triangle is one-third of each leg from the right-angle vertex, so:

$$(x_2,y_2)=(160-20,0+20)=(140,20)\text{ mm}$$

Remaining area:

$$A=16000-1800=14200\text{ mm}^2$$

## Step 2: Find the centroid

$$\bar x=\frac{A_1x_1+A_2x_2}{A}$$

$$\bar x=\frac{16000(80)-1800(140)}{14200}$$

$$\boxed{\bar x=72.394\text{ mm}}$$

Similarly:

$$\bar y=\frac{16000(50)-1800(20)}{14200}$$

$$\boxed{\bar y=53.803\text{ mm}}$$

The centroid shifts away from the removed lower-right triangle, which is a useful physical check.

## Step 3: Centroidal second moment of the rectangle

For a rectangle about its own horizontal centroidal axis:

$$I_{x1,c}=\frac{bh^3}{12}=\frac{160(100)^3}{12}$$

$$I_{x1,c}=13,333,333.33\text{ mm}^4$$

## Step 4: Centroidal second moment of the triangular cut-out

For a triangle of base b and height h, about its centroidal axis parallel to the base:

$$I_{x2,c}=\frac{bh^3}{36}$$

Therefore:

$$I_{x2,c}=\frac{60(60)^3}{36}=360,000\text{ mm}^4$$

## Step 5: Transfer both parts to the final centroidal axis

Parallel-axis theorem:

$$I_x=I_{x,c}+Ad^2$$

Rectangle distance:

$$d_1=50-53.803=-3.803\text{ mm}$$

Triangle distance:

$$d_2=20-53.803=-33.803\text{ mm}$$

Because the triangle is removed, subtract its contribution:

$$I_x=I_{x1,c}+16000d_1^2-
\left(I_{x2,c}+1800d_2^2\right)$$

$$\boxed{I_x\approx1.230\times10^7\text{ mm}^4}$$

## Checks and interpretation

- The centroid lies within the remaining plate.
- Removing material near the lower-right moves the centroid up and left.
- A removed area contributes negatively to both total area and second moment.
- The final second moment must be positive.
- The unit is mm⁴, not mm².

## Practice

1. If the triangular cut-out is moved to the upper-right corner with the same size, describe how the centroid changes.
2. Why is the triangular centroid at one-third of each leg from its right-angle vertex?
3. If the cut-out is doubled in area while keeping its centroid location fixed, what happens qualitatively to the centroid shift?

**Answers:** 1. The centroid shifts down and left relative to the full rectangle's centre. 2. It is the intersection of the medians; the centroid divides each median in a 2:1 ratio measured from the vertex. 3. The centroid moves farther away from the cut-out location.

---
**Key lesson:** Use signed areas consistently, and apply the parallel-axis theorem only after locating the centroid of the complete remaining shape.