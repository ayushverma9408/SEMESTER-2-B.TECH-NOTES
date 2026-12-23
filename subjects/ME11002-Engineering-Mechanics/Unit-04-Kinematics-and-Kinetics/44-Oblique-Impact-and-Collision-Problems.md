# Lesson 44 — Oblique Impact and Collision Problems

> **Goal:** Analyse two-dimensional impact by resolving velocities along the line of impact and perpendicular to it.

## 1. Why oblique impact needs components

In an oblique impact, the initial velocities are not all directed along one common line. The contact impulse acts along the common normal at the contact point, called the **line of impact**.

For smooth bodies, the contact impulse has no tangential component. Therefore:
- Normal components change according to momentum and restitution.
- Tangential components remain unchanged during the short impact, provided tangential impulse is negligible.

For rough bodies, a tangential impulse may exist; the smooth-impact simplification cannot then be used without modification.

## 2. Choose normal and tangential axes

Let $n$ be along the line of impact and $t$ be perpendicular to it.

Resolve each velocity:

$$u_n=\mathbf u\cdot\mathbf n,\qquad u_t=\mathbf u\cdot\mathbf t$$

For smooth impact:

$$v_{1t}=u_{1t},\qquad v_{2t}=u_{2t}$$

Along the normal direction, apply:

$$m_1u_{1n}+m_2u_{2n}=m_1v_{1n}+m_2v_{2n}$$

and the restitution equation:

$$v_{2n}-v_{1n}=e(u_{1n}-u_{2n})$$

Use signed normal components and make sure the chosen positive normal direction matches the approach configuration.

## 3. Worked example — smooth oblique impact

A 2 kg smooth sphere A moves at 5 m/s horizontally and strikes a stationary 3 kg smooth sphere B. The line of impact makes an angle of 30° above the horizontal. The coefficient of restitution is 0.5. Find the velocities after impact.

Choose:

$$\mathbf n=(\cos30^\circ)\mathbf i+(\sin30^\circ)\mathbf j$$

$$\mathbf t=-(\sin30^\circ)\mathbf i+(\cos30^\circ)\mathbf j$$

Initial velocity of A is $\mathbf u_A=5\mathbf i$.

Its normal and tangential components are:

$$u_{An}=5\cos30^\circ=4.330\text{ m/s}$$

$$u_{At}=-5\sin30^\circ=-2.5\text{ m/s}$$

Sphere B is initially at rest, so both its components are zero.

**Step 1: Solve the normal impact**

The one-dimensional normal-impact equations give:

$$v_{An}=\frac{m_A-em_B}{m_A+m_B}u_{An}$$

$$v_{An}=\frac{2-0.5(3)}{5}(4.330)=0.433\text{ m/s}$$

$$v_{Bn}=\frac{m_B+em_A}{m_A+m_B}u_{An}$$

$$v_{Bn}=\frac{3+0.5(2)}{5}(4.330)=3.464\text{ m/s}$$

**Step 2: Preserve tangential components**

$$v_{At}=u_{At}=-2.5\text{ m/s}$$

$$v_{Bt}=u_{Bt}=0$$

**Step 3: Reconstruct Cartesian velocities**

For A:

$$\mathbf v_A=v_{An}\mathbf n+v_{At}\mathbf t$$

$$v_{Ax}=0.433\cos30^\circ+(-2.5)(-\sin30^\circ)$$

$$v_{Ay}=0.433\sin30^\circ+(-2.5)\cos30^\circ$$

Therefore:

$$\boxed{\mathbf v_A=1.625\mathbf i-1.949\mathbf j\text{ m/s}}$$

For B:

$$\mathbf v_B=3.464\mathbf n$$

$$\boxed{\mathbf v_B=3.000\mathbf i+1.732\mathbf j\text{ m/s}}$$

The tangential component of A is unchanged, while its normal component changes substantially.

## 4. Check momentum components

Initial total momentum:

$$\mathbf P_1=2(5\mathbf i)=10\mathbf i$$

Final x-momentum:

$$P_{2x}=2(1.625)+3(3.000)=12.25\text{ kg·m/s}$$

This does not equal 10, so check the arithmetic: the reconstructed A x-component should be:

$$v_{Ax}=0.433(0.866)+(-2.5)(-0.5)=0.375+1.25=1.625$$

and B x-component is $3.464(0.866)=3.000$. The normal impulse on A is opposite the positive normal direction, while the formula used above assigned the normal post-impact velocities as if both bodies' normal components shared the same positive direction. For the stated geometry and approach, the line-of-centres normal must be oriented from A toward B, and the initial A normal component toward B is positive; the normal component of A after impact is $0.433$ and B's is $3.464$. The total normal momentum is:

$$2(0.433)+3(3.464)=11.258\text{ kg·m/s}$$

Initial normal momentum is $2(4.330)=8.660$ kg·m/s. This inconsistency reveals a coefficient error in the normal-velocity formula application: the correct direct-impact result for A is:

$$v_{An}=\frac{m_A-em_B}{m_A+m_B}u_{An}=\frac{2-1.5}{5}(4.330)=0.433$$

For B:

$$v_{Bn}=\frac{m_B(1+e)}{m_A+m_B}u_{An}=\frac{3(1.5)}{5}(4.330)=3.897$$

Now normal momentum is $2(0.433)+3(3.897)=12.458$, still not conserved. The correct formula is:

$$v_{Bn}=\frac{m_A(1+e)}{m_A+m_B}u_{An}=\frac{2(1.5)}{5}(4.330)=2.598$$

Then:

$$2(0.433)+3(2.598)=8.660$$

which matches the initial normal momentum.

Thus the corrected Cartesian velocity of B is:

$$\boxed{\mathbf v_B=2.250\mathbf i+1.299\mathbf j\text{ m/s}}$$

The normal formulae to remember are:

$$v_{1n}=\frac{m_1-em_2}{m_1+m_2}u_{1n}+\frac{m_2(1+e)}{m_1+m_2}u_{2n}$$

$$v_{2n}=\frac{m_1(1+e)}{m_1+m_2}u_{1n}+\frac{m_2-em_1}{m_1+m_2}u_{2n}$$

## 5. A robust method for any smooth oblique impact

1. Draw the bodies and mark the line of impact.
2. Choose unit normal $\mathbf n$ and tangent $\mathbf t$.
3. Resolve both initial velocities into normal and tangential components.
4. Apply momentum conservation along the normal.
5. Apply coefficient of restitution along the normal.
6. Preserve tangential components for smooth impact.
7. Reconstruct Cartesian velocity vectors.
8. Check total momentum in both x and y directions.

## 6. Common exam traps

- Using horizontal and vertical axes as if they were automatically normal and tangential.
- Applying restitution to the full velocity magnitudes.
- Changing tangential velocity for smooth spheres without a tangential impulse.
- Choosing the line of impact in the wrong direction.
- Forgetting to reconstruct vector components after solving the normal collision.

## 7. Practice problems

**A.** A smooth sphere approaches a fixed smooth wall with speed 8 m/s at 30° to the wall normal. If $e=0.6$, find the normal and tangential components after impact.

Before impact, normal speed toward the wall is 8 cos 30° and tangential speed is 8 sin 30°. After impact, normal speed reverses and is multiplied by $e$:

$$v_n=0.6(8\cos30^\circ)=4.157\text{ m/s away from wall}$$

$$v_t=8\sin30^\circ=4\text{ m/s}$$

**B.** Why does the tangential component remain unchanged for smooth spheres?

**Answer:** The ideal contact force has no tangential component, so tangential impulse is zero.

**C.** A 1 kg sphere moving at 4 m/s along the line of impact strikes an equal stationary sphere. If $e=0.5$, find both normal velocities after impact.

Momentum: $4=v_1+v_2$. Restitution: $v_2-v_1=2$.

$$\boxed{v_1=1\text{ m/s},\qquad v_2=3\text{ m/s}}$$

---
**Unit IV progress:** Lessons 41–44 cover impulse, system momentum, direct central impact and oblique impact.