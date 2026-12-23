# Lesson 77 — Inclined Block and Hanging Block with a Massive Pulley

## 1. Why this is harder than an ideal-pulley problem

For a massless pulley, the tensions on both sides of the string are equal. A massive pulley must also rotate, so its two tensions are generally different.

The correct model combines:

- Newton's second law for each translating block;
- the rotational equation for the pulley;
- the inextensible-string acceleration constraint.

## 2. Worked problem

A 5 kg block A rests on a rough plane inclined at 30° to the horizontal. It is connected over a fixed pulley to a hanging 8 kg block B. The pulley is a uniform solid disk of mass 3 kg and radius 0.15 m. The coefficient of kinetic friction between A and the plane is 0.15.

Assume B moves downward and A moves up the plane. Find the acceleration, both string tensions, and the direction of friction. Take $g=9.81\\text{ m/s}^2$.

## 3. Step 1 — test the assumed motion and friction direction

If A moves up the plane, kinetic friction acts down the plane. The weight component of A also acts down the plane.

Normal reaction:

$$
N=m_Ag\\cos30^\\circ
=5(9.81)(0.8660)=42.48\\text{ N}.
$$

Kinetic friction:

$$
f_k=\\mu_kN
=0.15(42.48)=6.37\\text{ N}.
$$

The total resistance down the plane is

$$
m_Ag\\sin30^\\circ+f_k
=24.525+6.372=30.897\\text{ N}.
$$

Block B's weight is $8g=78.48$ N, so the assumed direction is physically consistent.

## 4. Step 2 — write the equations

Let $T_1$ be the tension on A's side and $T_2$ the tension on B's side.

For block A, positive up the plane:

$$
T_1-m_Ag\\sin30^\\circ-f_k=m_Aa. \\tag{1}
$$

For block B, positive downward:

$$
m_Bg-T_2=m_Ba. \\tag{2}
$$

For the pulley, the net torque is

$$
(T_2-T_1)R=I\\alpha.
$$

The pulley is a solid disk:

$$
I=\\frac12m_pR^2,
\\qquad \\alpha=\\frac{a}{R}.
$$

Therefore,

$$
T_2-T_1=\\frac{I}{R^2}a
=\\frac12m_pa
=1.5a. \\tag{3}
$$

Notice that $T_1$ and $T_2$ are not equal.

## 5. Step 3 — solve for acceleration

Adding the two block equations and using equation (3):

$$
m_Bg-m_Ag\\sin30^\\circ-f_k
=\\left(m_A+m_B+\\frac{I}{R^2}\\right)a.
$$

Substitute:

$$
a=\\frac{78.48-24.525-6.372}{5+8+1.5}.
$$

Thus,

$$
\\boxed{a=3.281\\text{ m/s}^2}
$$

with B moving downward and A moving up the plane.

## 6. Step 4 — calculate both tensions

From equation (1):

$$
T_1=m_Aa+m_Ag\\sin30^\\circ+f_k.
$$

$$
T_1=5(3.281)+24.525+6.372.
$$

$$
\\boxed{T_1\\approx47.30\\text{ N}}
$$

From equation (2):

$$
T_2=m_B(g-a)
=8(9.81-3.281).
$$

$$
\\boxed{T_2\\approx52.23\\text{ N}}
$$

The tension difference is approximately

$$
T_2-T_1\\approx4.93\\text{ N}.
$$

The pulley equation gives

$$
\\frac{I}{R^2}a=1.5(3.281)\\approx4.92\\text{ N},
$$

which confirms the result within rounding.

## 7. What changes if the pulley is massless?

For a massless pulley, $I=0$, so the rotational equation gives $T_1=T_2$. The effective inertia term $I/R^2$ disappears from the acceleration denominator.

A massive pulley therefore reduces the acceleration compared with an otherwise identical massless-pulley system.

## 8. Common exam traps

1. Setting $T_1=T_2$ for a massive pulley.
2. Forgetting the pulley rotational inertia in the system equation.
3. Using $I=m_pR^2$ for a solid disk instead of $I=\\frac12m_pR^2$.
4. Choosing friction opposite the assumed motion incorrectly.
5. Using degrees inconsistently or omitting the normal-force calculation.
6. Applying the same positive direction to both blocks without accounting for their opposite motions.

## 9. Challenge practice

### Problem A

Keep the same masses and pulley, but let $\\mu_k=0.25$. Find the acceleration and both tensions, assuming B still moves downward.

**Answer check:** $f_k\\approx10.62$ N, $a\\approx2.99\\text{ m/s}^2$, $T_1\\approx50.0$ N and $T_2\\approx54.6$ N.

### Problem B

Why must the pulley have different tensions on its two sides?

**Answer:** A nonzero net torque is required to angularly accelerate the pulley. The tension difference supplies that torque.

### Problem C

What is the effective translational mass contribution of a rotating pulley?

**Answer:** It is $I/R^2$. For this solid disk it is $m_p/2=1.5$ kg.

## 10. Exam sequence

**Assume motion → determine friction → draw three FBDs → write two translation equations and one torque equation → apply the string constraint → solve → verify the tension difference.**
