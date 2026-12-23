# Lesson 80 — Integrated Engineering Mechanics Challenge Set

<text-placeholder/>

## 1. How to use this challenge set

This set combines the reasoning from Lessons 77–79 with earlier mechanics principles. Attempt each problem before reading its solution.

The aim is to practise model selection, free-body diagrams, sign conventions, and independent checks—not merely substitute values into memorised formulas.

**Total: 40 marks**  
**Suggested time: 75 minutes**

## 2. Problem 1 — massive pulley and rough incline (12 marks)

A 5 kg block lies on a 30° rough incline and is connected to an 8 kg hanging block by a light string passing over a uniform solid-disk pulley of mass 3 kg. The coefficient of kinetic friction is 0.15. The hanging block moves downward.

Find the acceleration and the tensions on both sides of the pulley.

### Solution

For the block on the incline:

$$
N=5g\\cos30^\\circ=42.48\\text{ N}.
$$

$$
f_k=0.15N=6.37\\text{ N}.
$$

Take the hanging block downward and the inclined block up the plane as positive.

$$
T_1-5g\\sin30^\\circ-f_k=5a.
$$

$$
8g-T_2=8a.
$$

For the solid-disk pulley:

$$
T_2-T_1=\\frac{I}{R^2}a
=\\frac12(3)a=1.5a.
$$

Combining:

$$
a=\\frac{8g-5g\\sin30^\\circ-f_k}{5+8+1.5}.
$$

$$
\\boxed{a\\approx3.28\\text{ m/s}^2}.
$$

Then

$$
\\boxed{T_1\\approx47.3\\text{ N}},
\\qquad
\\boxed{T_2\\approx52.2\\text{ N}}.
$$

The higher tension is on the hanging-block side, providing the torque that rotates the pulley.

## 3. Problem 2 — triangular load on a beam (10 marks)

A simply supported beam of span 6 m carries a triangular downward load that increases from zero at the left support to 6 kN/m at the right support.

Find the reactions, the position of maximum bending moment, and that maximum value.

### Solution

Resultant load:

$$
W=\\frac12(6)(6)=18\\text{ kN}.
$$

Its line of action is 4 m from the left support.

Taking moments about the left support:

$$
6R_B=18(4)
\\quad\\Rightarrow\\quad R_B=12\\text{ kN}.
$$

Thus,

$$
\\boxed{R_A=6\\text{ kN},\\quad R_B=12\\text{ kN}}.
$$

At a section $x$ metres from the left support, the load intensity is $w(x)=x$ kN/m. Therefore,

$$
V(x)=6-\\frac{x^2}{2}.
$$

Set $V=0$:

$$
x=\\sqrt{12}=2\\sqrt3\\approx3.464\\text{ m}.
$$

The moment function is

$$
M(x)=6x-\\frac{x^3}{6}.
$$

At $x=2\\sqrt3$:

$$
\\boxed{M_{\\max}=8\\sqrt3\\approx13.86\\text{ kN m}}.
$$

## 4. Problem 3 — quarter-circular lamina (10 marks)

A uniform quarter-circular lamina has radius 80 mm. Find its centroid coordinates and centroidal moments of area $I_{x,G}$ and $I_{y,G}$.

### Solution

The area is

$$
A=\\frac{\\pi R^2}{4}.
$$

By symmetry and the first-moment result,

$$
\\bar x=\\bar y=\\frac{4R}{3\\pi}.
$$

For $R=80$ mm:

$$
\\boxed{\\bar x=\\bar y\\approx33.95\\text{ mm}}.
$$

The centroidal moments are

$$
I_{x,G}=I_{y,G}
=R^4\\left(\\frac{\\pi}{16}-\\frac{4}{9\\pi}\\right).
$$

Thus,

$$
\\boxed{I_{x,G}=I_{y,G}\\approx2.248\\times10^6\\text{ mm}^4}.
$$

The equality follows from symmetry about $y=x$.

## 5. Problem 4 — conceptual diagnosis (8 marks)

Answer each in two or three sentences.

**(a)** Why are the tensions different on the two sides of a massive pulley?

**Answer:** Their difference produces the net torque needed to angularly accelerate the pulley. Equal tensions would give zero net torque for an ideal fixed-axis pulley.

**(b)** Why does the resultant of a triangular load act one-third of the span from the larger-intensity end?

**Answer:** The resultant acts through the centroid of the triangular load diagram. A triangle's centroid is one-third of its altitude from the base, which corresponds to one-third of the span from the maximum-intensity end.

**(c)** Why must the parallel-axis correction be subtracted when converting an MOI about an axis through the corner to a centroidal parallel axis?

**Answer:** The parallel-axis theorem states $I_O=I_G+Ad^2$. Rearranging gives $I_G=I_O-Ad^2$.

**(d)** A student finds a negative acceleration after assuming a direction. Is the solution automatically wrong?

**Answer:** No. The negative sign means the actual acceleration is opposite to the assumed positive direction. The force and constraint equations should still be checked for sign consistency.

## 6. Final answer summary

| Problem | Main result |
|---|---|
| 1 | $a\\approx3.28$ m/s²; $T_1\\approx47.3$ N; $T_2\\approx52.2$ N |
| 2 | $R_A=6$ kN; $R_B=12$ kN; $M_{max}\\approx13.86$ kN m |
| 3 | $\\bar x=\\bar y\\approx33.95$ mm; $I_x=I_y\\approx2.248\\times10^6$ mm⁴ |
| 4 | Four conceptual explanations |

## 7. Final exam checklist

Before submitting a mechanics solution, verify:

1. Is the isolated body or system clearly identified?
2. Are all external forces and moments included?
3. Is the assumed direction stated?
4. Is friction assigned from the motion or impending-motion condition?
5. Are string constraints and pulley rotation handled correctly?
6. Are distributed-load resultants placed at the correct centroids?
7. Are centroidal and corner-axis moments clearly distinguished?
8. Do units, signs, and equilibrium checks agree?

**The strongest solutions show why each equation applies before using it.**
