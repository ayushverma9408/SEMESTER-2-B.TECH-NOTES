# ME11002 — Unit III Question Bank
## Centroid and Moment of Inertia

**Scope:** First moments of area; centroids of standard and composite plane figures; cut-outs; Pappus's centroid theorems; area second moments; parallel- and perpendicular-axis theorems; polar second moment; composite-section calculations.

**Question provenance:** Original practice questions written for revision. They are not claimed to be textbook exercise reproductions or verified PYQs. The scope follows subject Lessons 21–28.

---

## 1. Syllabus and lesson checklist

- [ ] Centroid and first moments of area.
- [ ] Standard centroids: rectangle, triangle, circle, semicircle and quarter-circle.
- [ ] Composite areas and cut-outs using signed areas.
- [ ] Pappus's first theorem: surface area of revolution.
- [ ] Pappus's second theorem: volume of revolution.
- [ ] Area moment of inertia from its integral definition.
- [ ] Rectangle, triangle and circle second-moment formulae.
- [ ] Parallel-axis theorem.
- [ ] Perpendicular-axis theorem and polar second moment.
- [ ] Composite sections and holes.

## 2. Core concepts and formula sheet

### 2.1 Centroid and first moments

The centroid is the geometric centre of a line, area or volume. For a plane area:

$$A=\int_A dA,\quad Q_y=\int_A x\,dA,\quad Q_x=\int_A y\,dA$$

$$\boxed{\bar x=\frac{Q_y}{A}=\frac{\int_A x\,dA}{A}},\qquad
\boxed{\bar y=\frac{Q_x}{A}=\frac{\int_A y\,dA}{A}}$$

For a composite area:

$$\boxed{\bar x=\frac{\sum A_ix_i}{\sum A_i}},\qquad
\boxed{\bar y=\frac{\sum A_iy_i}{\sum A_i}}$$

Use one common origin for every component. A cut-out is a negative area, including in the first-moment sums.

### 2.2 Standard centroid locations

| Shape | Centroid location |
|---|---|
| Rectangle, width $b$, height $h$ | At its centre: $(b/2,h/2)$ from a corner |
| Triangle, base $b$, height $h$ | $h/3$ above the base; at intersection of medians |
| Full circle | At its centre |
| Semicircle, radius $R | $4R/(3\pi)$ from the diameter on its symmetry axis |
| Quarter-circle, radius $R | $4R/(3\pi)$ from each straight bounding radius |

### 2.3 Pappus's centroid theorems

For one complete revolution about a coplanar axis that does not intersect the generating curve or area:

**First theorem — surface area of revolution**

$$\boxed{S=2\pi\bar r L}$$

$L$ is the curve length and $\bar r$ is the distance of the curve's centroid from the axis.

**Second theorem — volume of revolution**

$$\boxed{V=2\pi\bar r A}$$

$A$ is the generating plane area and $\bar r$ is the distance of its area centroid from the axis.

Do not interchange the curve centroid and area centroid. Check the non-intersection condition before applying the standard form.

### 2.4 Area moment of inertia

Also called the second moment of area:

$$I_x=\int_A y^2\,dA,\qquad I_y=\int_A x^2\,dA$$

Its units are length to the fourth power, such as mm⁴ or m⁴. It is a geometric property, not mass moment of inertia.

### 2.5 Standard second moments

| Shape | Axis | Second moment |
|---|---|---|
| Rectangle $b\times h$ | Horizontal centroidal | $bh^3/12$ |
| Rectangle $b\times h$ | Vertical centroidal | $hb^3/12$ |
| Rectangle $b\times h$ | Along base | $bh^3/3$ |
| Triangle | Centroidal, parallel to base | $bh^3/36$ |
| Circle radius $R$ | Any centroidal diameter | $\pi R^4/4$ |
| Circle radius $R$ | Polar, centre | $\pi R^4/2$ |
| Annulus, radii $R,r$ | Polar, common centre | $\frac{\pi}{2}(R^4-r^4)$ |

### 2.6 Axis theorems

**Parallel-axis theorem**

$$\boxed{I=I_G+Ad^2}$$

$I_G$ is the second moment about a parallel centroidal axis, $A$ is area and $d$ is the perpendicular distance between axes.

**Perpendicular-axis theorem** for a plane area:

$$\boxed{J_O=I_x+I_y}$$

The two in-plane axes are perpendicular and intersect at O; the polar axis is perpendicular to the plane through O.

For a composite section:

$$\boxed{I=\sum_i(I_{G_i}+A_id_i^2)}$$

Subtract hole contributions. The parallel-axis theorem is for parallel axes; it is not a general transformation between axes at arbitrary angles.

---

## 3. Worked examples

### Example 1 — Triangle centroid

A triangle has vertices $(0,0)$, $(12,0)$ and $(3,9)$ mm. Find its centroid.

The centroid coordinates are the averages of the vertex coordinates:

$$\bar x=\frac{0+12+3}{3}=5\text{ mm}$$
$$\bar y=\frac{0+0+9}{3}=3\text{ mm}$$

**Answer:** $(5,3)$ mm.

### Example 2 — Composite rectangle and hole

A $120\times80$ mm rectangle has a circular hole of radius 10 mm centred at $(90,40)$ mm. Find the remaining area's centroid.

$$A_r=9600,\quad (x_r,y_r)=(60,40)$$
$$A_h=-100\pi,\quad (x_h,y_h)=(90,40)$$

$$\bar x=\frac{9600(60)-100\pi(90)}{9600-100\pi}
\approx58.98\text{ mm}$$

Both components are symmetric about $y=40$ mm, so $\bar y=40$ mm.

### Example 3 — Pappus volume

A rectangle 6 cm wide and 10 cm high revolves about an axis along one vertical side. Its area is 60 cm² and its centroid is 3 cm from the axis.

$$V=2\pi(3)(60)=\boxed{360\pi\text{ cm}^3}$$

Check: the generated solid is a cylinder of radius 6 cm and height 10 cm.

### Example 4 — Parallel-axis theorem

A rectangle is 80 mm wide and 120 mm high. Find its second moment about its bottom edge.

$$I_G=\frac{80(120)^3}{12}=11.52\times10^6\text{ mm}^4$$
$$A=9600\text{ mm}^2,\quad d=60\text{ mm}$$
$$I_{\rm bottom}=I_G+Ad^2$$
$$=11.52\times10^6+9600(60)^2$$
$$\boxed{I_{\rm bottom}=46.08\times10^6\text{ mm}^4}$$

This agrees with $bh^3/3$.

### Example 5 — T-section centroid and MOI

A T-section consists of a web 20 mm wide by 100 mm high and a top flange 120 mm wide by 20 mm thick. The flange is centred on the web.

Areas and centroid heights from the bottom:

$$A_w=2000,\ y_w=50;\qquad A_f=2400,\ y_f=110$$

$$\bar y=\frac{2000(50)+2400(110)}{4400}
=\boxed{82.727\text{ mm}}$$

For the horizontal centroidal axis:

$$I_x=\left[\frac{20(100)^3}{12}+2000(82.727-50)^2\right]$$
$$+\left[\frac{120(20)^3}{12}+2400(110-82.727)^2\right]$$

$$\boxed{I_x\approx5.674\times10^6\text{ mm}^4}$$

### Example 6 — Annular polar moment

An annulus has outer radius 40 mm and inner radius 15 mm.

$$J_O=\frac{\pi}{2}(40^4-15^4)$$
$$=\boxed{1,253,593.75\pi\text{ mm}^4}$$

Numerically, $J_O\approx3.938\times10^6$ mm⁴.

---

## 4. Practice questions

### A. Concepts and short answers

**Q1 (2 marks).** Define centroid and distinguish it from centre of mass.

**Q2 (2 marks).** Define first moment of area about the x-axis and y-axis.

**Q3 (2 marks).** State the centroid of a triangle relative to its base and vertex.

**Q4 (2 marks).** Why is a hole represented by a negative area in composite-centroid calculations?

**Q5 (2 marks).** State Pappus's first and second centroid theorems.

**Q6 (2 marks).** State one essential condition for the standard application of Pappus's theorems.

**Q7 (2 marks).** Define area moment of inertia and give its SI dimensions.

**Q8 (2 marks).** State the parallel-axis theorem and define every symbol.

**Q9 (2 marks).** State the perpendicular-axis theorem and its applicability condition.

**Q10 (2 marks).** Distinguish area moment of inertia from mass moment of inertia.

### B. Centroid and Pappus calculations

**Q11 (3 marks).** Find the centroid of a rectangle 12 cm wide and 8 cm high, measured from its lower-left corner.

**Q12 (3 marks).** A triangle has base 15 cm and height 12 cm. Find the centroid's distance above the base.

**Q13 (4 marks).** A semicircular area has radius 9 cm and its diameter lies on the x-axis. Find its centroid coordinates.

**Q14 (4 marks).** A rectangle 10 cm wide and 6 cm high has a circular hole of radius 1 cm centred at $(7,3)$ cm. Find the centroid of the remaining area.

**Q15 (4 marks).** A T-section has a web 20 mm wide and 120 mm high, with a centred flange 140 mm wide and 20 mm thick at its top. Find the centroid height from the bottom.

**Q16 (4 marks).** A rectangle 4 cm wide and 9 cm high revolves about an axis along one of its vertical sides. Find the generated volume using Pappus's theorem.

**Q17 (4 marks).** A straight line segment 12 cm long is parallel to an axis and 5 cm from it. Find the surface area generated by one complete revolution.

**Q18 (5 marks).** A circular area of radius 3 cm has its centre 8 cm from a coplanar axis. Find the generated volume and verify that the axis does not intersect the area.

### C. Area moment of inertia

**Q19 (3 marks).** Find the centroidal horizontal and vertical second moments of a rectangle 60 mm wide and 100 mm high.

**Q20 (3 marks).** Find the second moment of a 40 mm by 90 mm rectangle about its base.

**Q21 (4 marks).** A triangle has base 120 mm and height 90 mm. Find its second moment about the centroidal axis parallel to its base.

**Q22 (4 marks).** A solid circular area has diameter 50 mm. Find its second moment about a diameter and its polar second moment about the centre.

**Q23 (4 marks).** A rectangle 100 mm wide and 80 mm high has a horizontal axis 20 mm above its centroidal horizontal axis. Find the second moment about the shifted axis.

**Q24 (4 marks).** A rectangle 80 mm wide and 60 mm high has a circular hole of radius 10 mm at its centre. Find the remaining polar second moment about the common centre.

**Q25 (5 marks).** An annulus has outer diameter 80 mm and inner diameter 40 mm. Find its polar second moment about the centre.

### D. Integrated composite-section problems

**Q26 (5 marks).** A section consists of a lower rectangle 100 mm wide by 20 mm high and an upper centred rectangle 40 mm wide by 60 mm high. Find the centroid height from the bottom.

**Q27 (6 marks).** For the section in Q26, find the horizontal centroidal second moment of area.

**Q28 (6 marks).** A rectangle 120 mm wide and 80 mm high has a circular hole of radius 10 mm centred at $(90,40)$ mm. Find the horizontal centroidal second moment of the remaining area.

**Q29 (6 marks).** A section is formed by a rectangle 100 mm wide and 60 mm high with a semicircular cut-out of radius 20 mm removed from its top edge. The semicircle's diameter is centred on the rectangle's top edge. Find the centroid height from the bottom. Take the semicircle centroid as $4R/(3\pi)$ from its diameter, directed into the removed semicircle.

**Q30 (6 marks).** Explain a complete procedure for finding the centroidal horizontal second moment of a composite section containing two rectangles and a circular hole. Your answer must identify the reference axes, signed areas, centroid calculation and parallel-axis steps.

---

## 5. Answer key

| Q | Answer / essential check |
|---|---|
| 1 | Geometric centre of area; centre of mass also depends on mass distribution. They coincide for a uniform thin plate. |
| 2 | $Q_x=\int y\,dA$; $Q_y=\int x\,dA$. |
| 3 | $h/3$ above the base, or $2h/3$ down from the opposite vertex. |
| 4 | The removed region contributes neither area nor first moment to the remaining plate. |
| 5 | $S=2\pi\bar rL$ for a curve; $V=2\pi\bar rA$ for an area. |
| 6 | The axis is coplanar and does not intersect the generating curve/area for the standard form. |
| 7 | $I_x=\int y^2dA$; dimensions length⁴. |
| 8 | $I=I_G+Ad^2$; $I_G$ centroidal moment, $A$ area, $d$ perpendicular distance between parallel axes. |
| 9 | $J_O=I_x+I_y$ for a plane area and perpendicular in-plane axes through O. |
| 10 | Area MOI: geometric, length⁴. Mass MOI: mass distribution, mass·length². |
| 11 | $(6,4)$ cm. |
| 12 | $h/3=4$ cm. |
| 13 | $(0,4R/3\pi)=(0,12/\pi)\approx(0,3.820)$ cm. |
| 14 | $\bar x=(300-7\pi)/(60-\pi)\approx4.890$ cm; $\bar y=3$ cm. |
| 15 | Web $A_1=2400$, $y_1=60$; flange $A_2=2800$, $y_2=130$. $\bar y=(144000+364000)/5200\approx97.692$ mm. |
| 16 | $A=36$ cm², $\bar r=2$ cm; $V=144\pi$ cm³. |
| 17 | $S=2\pi(5)(12)=120\pi$ cm². |
| 18 | $V=2\pi(8)(9\pi)=144\pi^2$ cm³. Axis gap: $8-3=5$ cm, so no intersection. |
| 19 | $I_x=60(100)^3/12=5.0\times10^6$ mm⁴; $I_y=100(60)^3/12=1.8\times10^6$ mm⁴. |
| 20 | $I=bh^3/3=40(90)^3/3=9.72\times10^6$ mm⁴. |
| 21 | $I_G=bh^3/36=120(90)^3/36=2.43\times10^6$ mm⁴. |
| 22 | $R=25$ mm; $I_x=\pi R^4/4=97,656.25\pi$ mm⁴; $J=\pi R^4/2=195,312.5\pi$ mm⁴. |
| 23 | $I_G=100(80)^3/12=4.266667\times10^6$; $Ad^2=8000(20)^2=3.2\times10^6$. Total $7.466667\times10^6$ mm⁴. |
| 24 | Rectangle $J=(bh/12)(b^2+h^2)$ about centre $=80(60)(80^2+60^2)/12=5.60\times10^6$ mm⁴. Hole $J=\pi(10)^4/2=5000\pi$. Subtract: $J\approx5.5843\times10^6$ mm⁴. |
| 25 | $J=\frac{\pi}{2}(40^4-20^4)=1,200,000\pi$ mm⁴. |
| 26 | $A_1=2000,y_1=10$; $A_2=2400,y_2=50$. $\bar y=140000/4400=31.818$ mm. |
| 27 | $I_x=\sum(I_{Gi}+A_id_i^2)\approx2.5321\times10^6$ mm⁴. |
| 28 | Remaining centroid has $\bar y=40$ mm. Both component centroids lie on that horizontal axis, so $I_x=120(80)^3/12-\pi(10)^4/4\approx5.1121\times10^6$ mm⁴. |
| 29 | Rectangle: $A_r=6000$, $y_r=30$. Semicircle removed: $A_s=-200\pi$, $y_s=60-4(20)/(3\pi)$. $\bar y=[6000(30)-200\pi(60-80/(3\pi))]/(6000-200\pi)\approx27.484$ mm. |
| 30 | Choose one origin; tabulate signed $A_i,x_i,y_i$; find $\bar x,\bar y$; for each component use its centroidal $I_G$ parallel to required axis plus $A_id_i^2$; subtract the hole's shifted contribution; check symmetry and length⁴ units. |

---

## 6. 50-mark mock examination

**Suggested time:** 90 minutes. Attempt closed-book first. All questions are original practice.

### Section A — Concepts (10 marks)

1. Define first moment of area and state the centroid formula. (2)
2. State Pappus's second theorem and one condition. (2)
3. State the parallel-axis theorem. (2)
4. State the perpendicular-axis theorem for a plane area. (2)
5. Give two differences between area and mass moment of inertia. (2)

### Section B — Numerical problems (25 marks)

**6. Composite centroid (5 marks).** A rectangle 100 mm wide and 80 mm high has a circular hole of radius 10 mm centred at $(70,40)$ mm. Find the remaining centroid.

**7. Pappus theorem (4 marks).** A rectangle 5 cm wide and 8 cm high revolves about an axis along one vertical side. Find the volume.

**8. Rectangle MOI (5 marks).** Find the second moment of a 60 mm by 120 mm rectangle about its bottom edge.

**9. Circular section (5 marks).** A solid circle has radius 30 mm. Find its centroidal diametral second moment and polar second moment.

**10. Composite T-section (6 marks).** A web 20 mm wide by 100 mm high supports a centred top flange 120 mm wide by 20 mm thick. Find the centroid height from the bottom.

### Section C — Integrated problem (15 marks)

**11. (15 marks).** A built-up section has a lower rectangle 100 mm wide and 20 mm high, with an upper centred rectangle 40 mm wide and 60 mm high.

(a) Find the centroid height. (5)

(b) Find the horizontal centroidal second moment. (8)

(c) State two checks on the final result. (2)

### Mock answer outline

- **Q6:** $\bar x=[8000(50)-100\pi(70)]/(8000-100\pi)\approx49.20$ mm; $\bar y=40$ mm.
- **Q7:** $A=40$ cm², $\bar r=2.5$ cm, $V=200\pi$ cm³.
- **Q8:** $I=bh^3/3=60(120)^3/3=34.56\times10^6$ mm⁴.
- **Q9:** $I=\pi(30)^4/4=202,500\pi$ mm⁴; $J=405,000\pi$ mm⁴.
- **Q10:** $\bar y=[2000(50)+2400(110)]/4400=82.727$ mm.
- **Q11(a):** $\bar y=31.818$ mm.
- **Q11(b):** $I_x\approx2.5321\times10^6$ mm⁴.
- **Q11(c):** Symmetry places $\bar x$ on the centreline; $I$ must have units mm⁴ and be at least the sum of component centroidal moments.

---

## 7. Common examination mistakes

1. Swapping $Q_x$ and $Q_y$ when calculating centroid coordinates.
2. Measuring component centroids from inconsistent origins.
3. Forgetting that holes have negative area and negative first moments.
4. Using $h/3$ from the triangle's vertex rather than its base.
5. Applying Pappus's first theorem to an area or the second theorem to a curve.
6. Forgetting the axis non-intersection condition.
7. Cubing the dimension parallel to the axis instead of the perpendicular dimension in rectangle formulae.
8. Confusing area MOI with mass MOI.
9. Using the parallel-axis theorem with non-parallel axes.
10. Finding composite MOI before finding the composite centroid when a centroidal axis is requested.
11. Forgetting to subtract a hole's MOI.
12. Reporting mm² instead of mm⁴.

## 8. Final self-assessment tracker

- [ ] I can calculate centroids from first moments and symmetry.
- [ ] I can find centroids of composite figures with holes.
- [ ] I can state and apply both Pappus theorems with conditions.
- [ ] I know standard area-MOI formulae and their correct axes.
- [ ] I can apply the parallel-axis theorem to each component.
- [ ] I can apply the perpendicular-axis theorem to a plane area.
- [ ] I can calculate polar MOI for circles and annuli.
- [ ] I can solve a composite-section centroid/MOI problem with signed areas.
- [ ] I can check units, symmetry and physical reasonableness.
- [ ] I can complete the mock within the suggested time.

**Readiness standard:** Independently solve one composite centroid with a cut-out, one Pappus problem, one parallel-axis problem and one full composite-section centroid/MOI problem, showing all axes, distances, signs and units.
