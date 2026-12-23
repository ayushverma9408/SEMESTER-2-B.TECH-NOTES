# Lesson 91 — Oblique Impact: Momentum, Restitution and Tangential Components

## 1. Normal and tangential directions

For smooth bodies in impact, the impulsive contact force acts along the common normal at contact. The velocity component along the common tangent is unchanged during impact if there is no tangential impulse.

Resolve each velocity into:

- normal component \(u_n\), along the line of impact;
- tangential component \(u_t\), perpendicular to the line of impact.

Use conservation of momentum and coefficient of restitution only along the normal direction.

## 2. Worked problem

Two smooth spheres A and B move on a horizontal smooth plane. Their masses are \(m_A=2\) kg and \(m_B=3\) kg. At impact, the line of centres is horizontal.

Immediately before impact:

- A has velocity 6 m/s to the right and 2 m/s upward;
- B has velocity 1 m/s to the left and 1 m/s upward.

The coefficient of restitution is \(e=0.5\).

Find both velocities immediately after impact.

Take right and upward as positive.

## 3. Step 1 — resolve normal and tangential components

The line of centres is horizontal, so the horizontal components are normal and the vertical components are tangential.

Before impact:

\[
u_{An}=+6,\qquad u_{Bn}=-1.
\]

\[
u_{At}=+2,\qquad u_{Bt}=+1.
\]

## 4. Step 2 — conserve normal momentum

There is no external impulsive force in the horizontal direction:

\[
m_Au_{An}+m_Bu_{Bn}
=m_Av_{An}+m_Bv_{Bn}.
\]

\[
2(6)+3(-1)=2v_{An}+3v_{Bn}.
\]

\[
2v_{An}+3v_{Bn}=9.
\tag{1}
\]

## 5. Step 3 — apply restitution

The relative speed of separation divided by relative speed of approach is \(e\):

\[
v_{Bn}-v_{An}
=e(u_{An}-u_{Bn}).
\]

\[
v_{Bn}-v_{An}=0.5[6-(-1)].
\]

\[
v_{Bn}-v_{An}=3.5.
\tag{2}
\]

From (2), \(v_{Bn}=v_{An}+3.5\). Substitute into (1):

\[
2v_{An}+3(v_{An}+3.5)=9.
\]

\[
5v_{An}=-1.5.
\]

\[
\boxed{v_{An}=-0.30\text{ m/s}}.
\]

\[
\boxed{v_{Bn}=3.20\text{ m/s}}.
\]

## 6. Step 4 — tangential components

There is no tangential impulse for smooth spheres, so:

\[
v_{At}=u_{At}=2\text{ m/s},
\]

\[
v_{Bt}=u_{Bt}=1\text{ m/s}.
\]

## 7. Step 5 — reconstruct velocity vectors

For A:

\[
\boxed{\vec v_A=(-0.30\hat i+2\hat j)\text{ m/s}}.
\]

Its speed is

\[
|\vec v_A|=\sqrt{(-0.30)^2+2^2}
\approx2.02\text{ m/s}.
\]

For B:

\[
\boxed{\vec v_B=(3.20\hat i+1\hat j)\text{ m/s}}.
\]

Its speed is

\[
|\vec v_B|=\sqrt{3.20^2+1^2}
\approx3.35\text{ m/s}.
\]

## 8. Verification

Normal momentum after impact:

\[
2(-0.30)+3(3.20)=9.0\text{ kg m/s}.
\]

Before impact:

\[
2(6)+3(-1)=9.0\text{ kg m/s}.
\]

Restitution:

\[
\frac{3.20-(-0.30)}{6-(-1)}
=\frac{3.50}{7}=0.5.
\]

Both conditions are satisfied.

## 9. Common exam traps

1. Applying restitution to the full velocity vectors rather than the normal components.
2. Conserving momentum separately in a direction where an external impulse may act.
3. Changing tangential velocity despite assuming smooth contact.
4. Mixing the sign convention for approach and separation.
5. Reporting only speeds when the question asks for velocity vectors.

## 10. Challenge practice

Two smooth spheres of masses 1 kg and 2 kg approach along the horizontal line of centres with normal velocities \(+5\) m/s and \(-2\) m/s. Their tangential velocities are \(+1\) m/s and \(-3\) m/s. The coefficient of restitution is 0.4.

Find their post-impact velocity components.

**Answer check:**

Normal momentum and restitution give

\[
v_{An}=-3.4\text{ m/s},\qquad
v_{Bn}=2.2\text{ m/s}.
\]

Tangential components remain

\[
v_{At}=1\text{ m/s},\qquad v_{Bt}=-3\text{ m/s}.
\]

## 11. Exam workflow

**Identify line of centres → resolve normal and tangent → conserve normal momentum → apply restitution → preserve tangential components for smooth contact → reconstruct vectors → verify.**
