# Lesson 88 — Integrated Engineering Mechanics Challenge Mock (Lessons 85–87)

## 1. Paper instructions

This original practice paper combines rigid-body equilibrium, rolling dynamics and vertical circular motion.

- **Total:** 40 marks
- **Suggested time:** 75 minutes
- Use \(g=9.81\text{ m/s}^2\).
- Draw a free-body diagram before writing equations.
- Keep sign conventions consistent.

Attempt each question before reading its worked solution.

## 2. Question 1 — pinned rod and horizontal cable (12 marks)

A uniform 4 m rod is pinned at A and inclined at 30° above the horizontal. Its weight is 200 N at the midpoint. A 300 N downward force acts 3 m from A along the rod. A horizontal cable at the free end pulls to the left.

Find the cable tension and the pin-reaction components.

### Solution

The horizontal coordinates of the rod's centre and the 300 N load are

\[
x_G=2\cos30^\circ=1.732\text{ m},
\]

\[
x_P=3\cos30^\circ=2.598\text{ m}.
\]

The free end is 2 m above A. Take moments about A:

\[
2T-200(1.732)-300(2.598)=0.
\]

\[
\boxed{T=562.9\text{ N}}.
\]

Horizontal equilibrium:

\[
A_x-T=0
\quad\Rightarrow\quad
\boxed{A_x=562.9\text{ N right}}.
\]

Vertical equilibrium:

\[
A_y-200-300=0
\quad\Rightarrow\quad
\boxed{A_y=500\text{ N up}}.
\]

## 3. Question 2 — spool pulled at its inner hub (14 marks)

A spool has mass 20 kg, outer radius 0.30 m, inner radius 0.10 m and radius of gyration 0.20 m. A horizontal 50 N force pulls a string tangent to the top of the inner hub towards the right. The spool rolls without slipping.

Find the centre acceleration and friction force. Determine the minimum coefficient of static friction.

### Solution

Moment of inertia:

\[
I_G=mk_G^2=20(0.20)^2=0.80\text{ kg m}^2.
\]

Assume friction \(f\) acts right. Translation:

\[
50+f=20a.
\tag{1}
\]

Moments about the centre, anticlockwise positive:

\[
0.30f-50(0.10)=0.80\alpha.
\tag{2}
\]

Rolling constraint:

\[
\alpha=-\frac{a}{0.30}.
\tag{3}
\]

Substitute (1) and (3) into (2):

\[
0.30f-5
=-\frac{0.80}{0.30}\left(\frac{50+f}{20}\right).
\]

Solving:

\[
\boxed{f=-3.846\text{ N}}.
\]

Therefore friction acts left, and

\[
a=\frac{50-3.846}{20}
=\boxed{2.308\text{ m/s}^2\text{ right}}.
\]

Normal reaction:

\[
N=mg=196.2\text{ N}.
\]

Minimum static-friction coefficient:

\[
\mu_{s,\min}=\frac{3.846}{196.2}
=\boxed{0.0196}.
\]

## 4. Question 3 — vertical circular motion (10 marks)

A 0.50 kg particle moves on the inside of a smooth vertical circular track of radius 1.20 m. Find the minimum speed at the bottom required to complete the circle, the speed at the top in the limiting case, and the normal reaction at the bottom.

### Solution

At the top, limiting contact means \(N_T=0\). Radial equilibrium gives

\[
mg=\frac{mv_T^2}{R}.
\]

Hence,

\[
v_T=\sqrt{gR}
=\sqrt{9.81(1.20)}
=\boxed{3.43\text{ m/s}}.
\]

Energy from bottom to top:

\[
\frac12mv_B^2=\frac12mv_T^2+mg(2R).
\]

Therefore,

\[
v_B^2=5gR
\]

and

\[
v_{B,\min}=\sqrt{5(9.81)(1.20)}
=\boxed{7.67\text{ m/s}}.
\]

At the bottom:

\[
N_B-mg=\frac{mv_B^2}{R}=5mg.
\]

Thus,

\[
\boxed{N_B=6mg=29.43\text{ N}}.
\]

## 5. Question 4 — conceptual checks (4 marks)

**(a)** Why does a negative friction answer not mean the mathematics failed?

**Answer:** It means the assumed positive direction was opposite to the actual friction direction. The magnitude is the absolute value.

**(b)** Why is the normal reaction zero at the top in the minimum-speed loop?

**Answer:** The particle is just on the verge of losing contact. A surface can push but cannot pull, so the limiting normal reaction is zero.

## 6. Mark distribution

| Question | Marks |
|---|---:|
| Pinned rod | 12 |
| Rolling spool | 14 |
| Vertical circular motion | 10 |
| Conceptual checks | 4 |
| **Total** | **40** |

## 7. Final answer checklist

- Did you use perpendicular moment arms?
- Did you define positive translation and rotation directions?
- Did you interpret a negative friction value correctly?
- Did you use the rolling constraint with a consistent sign?
- Did you set the contact reaction to zero only for the limiting loop condition?
- Did you check dimensions and physical feasibility?

**The central skill in difficult mechanics questions is choosing the correct model and constraints before doing the algebra.**
