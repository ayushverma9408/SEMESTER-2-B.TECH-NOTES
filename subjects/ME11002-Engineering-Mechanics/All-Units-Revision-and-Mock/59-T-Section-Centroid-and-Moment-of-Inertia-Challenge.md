# Lesson 59 — T-Section Centroid and Moment-of-Inertia Challenge

> A section can be easy to split but difficult to calculate accurately. The key is to use a single datum and transfer every component's centroidal second moment to the same final axis.

## Problem — Find the centroid and horizontal centroidal second moment

A solid T-section consists of:
- A vertical web 20 mm wide and 100 mm high, extending from $y=0$ to $y=100$ mm.
- A horizontal flange 120 mm wide and 20 mm thick, extending from $y=100$ to $y=120$ mm.
- The web and flange are centred on the same vertical centreline.

Find the centroid measured from the bottom and the centroidal second moment of area $I_x$.

## Step 1: Split the section

| Component | Area (mm²) | Centroid y (mm) |
|---|---:|---:|
| Web | $20(100)=2000$ | 50 |
| Flange | $120(20)=2400$ | 110 |
| Total | 4400 | — |

Because the section is symmetric about its vertical centreline, the centroid lies on that centreline.

## Step 2: Find the vertical centroid

$$\bar y=\frac{\sum A_iy_i}{\sum A_i}$$

$$\bar y=\frac{2000(50)+2400(110)}{4400}$$

$$\boxed{\bar y=82.727\text{ mm above the bottom}}$$

## Step 3: Find each component's centroidal $I_x$

For a rectangle of width b and height h:

$$I_{x,c}=\frac{bh^3}{12}$$

Web:

$$I_{x,c,w}=\frac{20(100)^3}{12}=1,666,666.7\text{ mm}^4$$

Flange:

$$I_{x,c,f}=\frac{120(20)^3}{12}=80,000\text{ mm}^4$$

## Step 4: Apply the parallel-axis theorem

For each part:

$$I_x=I_{x,c}+Ad^2$$

Web distance:

$$d_w=82.727-50=32.727\text{ mm}$$

$$I_{x,w}=1,666,666.7+2000(32.727)^2$$

$$I_{x,w}\approx3,808,815.4\text{ mm}^4$$

Flange distance:

$$d_f=110-82.727=27.273\text{ mm}$$

$$I_{x,f}=80,000+2400(27.273)^2$$

$$I_{x,f}\approx1,865,124.0\text{ mm}^4$$

Total:

$$I_x=I_{x,w}+I_{x,f}$$

$$\boxed{I_x\approx5.674\times10^6\text{ mm}^4}$$

## Independent checks

- The centroid must lie between the web and flange centroid levels, 50 mm and 110 mm. The result 82.727 mm does.
- The centroid is closer to the flange centroid because the flange has the larger area.
- Every parallel-axis term $Ad^2$ is non-negative.
- Units of area second moment are length to the fourth power.

## Practice

1. Repeat the centroid calculation if the flange width is reduced to 100 mm, keeping all other dimensions unchanged.
2. Explain why the flange and web centroidal $I_x$ values cannot simply be added without the parallel-axis terms.
3. Which symmetry argument tells you the horizontal centroid coordinate without calculation?

**Answers:** 1. Areas 2000 and 2000 mm²; centroid $\bar y=(2000(50)+2000(110))/4000=80$ mm. 2. Their centroidal axes are at different heights from the composite centroidal axis. 3. The section is symmetric about its vertical centreline.

---
**Next:** Lesson 60 examines rolling down an incline using translation, rotation and friction together.