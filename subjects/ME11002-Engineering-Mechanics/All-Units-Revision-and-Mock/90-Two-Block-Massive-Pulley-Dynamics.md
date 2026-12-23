# Lesson 90 — Two Blocks and a Massive Pulley: Coupled Dynamics

## 1. Why the two tensions differ

For a massless string over a massless pulley, the tensions on both sides are equal in the ideal model. A massive pulley has rotational inertia. A nonzero net torque is required to angularly accelerate it, so the two string tensions are generally different.

## 2. Worked problem

A 4 kg block A rests on a smooth horizontal table. It is connected by a light inextensible string over a fixed pulley to a hanging 3 kg block B. The pulley is a uniform solid disk of mass 2 kg and radius 0.20 m. The string does not slip on the pulley.

Find the acceleration, the two string tensions, and the angular acceleration of the pulley.

Use \(g=9.81\text{ m/s}^2\).

## 3. Step 1 — choose directions

Assume block B accelerates downward and block A accelerates towards the pulley, both with magnitude \(a\). The pulley rotates in the direction that lowers B.

Let \(T_A\) be the tension on the table side and \(T_B\) the tension on the hanging side.

## 4. Step 2 — equations for the blocks

For block A:

\[
T_A=m_Aa
\]

\[
T_A=4a.
\tag{1}
\]

For block B, downward positive:

\[
m_Bg-T_B=m_Ba
\]

\[
3g-T_B=3a.
\tag{2}
\]

## 5. Step 3 — equation for the pulley

For a uniform solid disk,

\[
I=\frac12 M_pr^2
=\frac12(2)(0.20)^2
=0.04\text{ kg m}^2.
\]

The net torque is

\[
(T_B-T_A)r=I\alpha.
\]

No slip gives

\[
\alpha=\frac{a}{r}.
\]

Therefore,

\[
T_B-T_A=\frac{I}{r^2}a
=\frac{0.04}{0.04}a=a.
\tag{3}
\]

## 6. Step 4 — solve

From (1), \(T_A=4a\). From (2), \(T_B=3g-3a\).

Put these into (3):

\[
3g-3a-4a=a.
\]

\[
3g=8a.
\]

\[
\boxed{a=3.679\text{ m/s}^2}.
\]

Then

\[
\boxed{T_A=14.72\text{ N}}.
\]

\[
T_B=3(9.81)-3(3.679)
\]

\[
\boxed{T_B=18.39\text{ N}}.
\]

Angular acceleration:

\[
\alpha=\frac{a}{r}
=\frac{3.679}{0.20}.
\]

\[
\boxed{\alpha=18.40\text{ rad/s}^2}.
\]

## 7. Check the pulley torque

\[
(T_B-T_A)r=(18.39-14.72)(0.20)
\approx0.734\text{ N m}.
\]

\[
I\alpha=0.04(18.40)=0.736\text{ N m}.
\]

The small difference is rounding.

## 8. Common mistakes

- Setting \(T_A=T_B\) even though the pulley has mass.
- Forgetting the pulley rotational equation.
- Using \(I=Mr^2\) for a uniform solid disk instead of \(I=\frac12Mr^2\).
- Using \(\alpha=a/r\) without the no-slip condition.
- Treating the pulley as if its centre translates; this pulley has a fixed axis.

## 9. Challenge practice

A 5 kg block on a smooth table is connected to a 4 kg hanging block over a uniform solid disk pulley of mass 3 kg and radius 0.15 m.

Find \(a,T_A,T_B,\alpha\).

**Answer check:**

The effective inertia contribution is \(I/r^2=M_p/2=1.5\) kg. Thus

\[
a=\frac{4g}{5+4+1.5}
=\boxed{3.81\text{ m/s}^2}.
\]

\[
T_A=5a\approx19.05\text{ N},
\]

\[
T_B=4(g-a)\approx24.0\text{ N},
\]

\[
\alpha=\frac{a}{0.15}\approx25.4\text{ rad/s}^2.
\]

## 10. Exam workflow

**Draw separate FBDs → write each block's equation → write pulley torque equation → apply string constraint → solve simultaneously → check unequal tensions and torque.**
