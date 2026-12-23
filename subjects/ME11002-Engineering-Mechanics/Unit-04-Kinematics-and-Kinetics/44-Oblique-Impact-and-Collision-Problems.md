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

Choose the unit normal along the line of impact:

$$\mathbf n=(\cos30^\circ)\mathbf i+(\sin30^\circ)\mathbf j$$

and the perpendicular unit tangent:

$$\mathbf t=-(\sin30^\circ)\mathbf i+(\cos30^\circ)\mathbf j$$

Initially, $\mathbf u_A=5\mathbf i$ and $\mathbf u_B=0$.

Resolve A's initial velocity:

$$u_{An}=5\cos30^\circ=4.330\text{ m/s}$$

$$u_{At}=-5\sin30^\circ=-2.5\text{ m/s}$$

B's initial normal and tangential components are both zero.

### Step 1: Solve along the normal

Momentum along the line of impact:

$$2(4.330)=2v_{An}+3v_{Bn}$$

Restitution:

$$v_{Bn}-v_{An}=0.5(4.330)=2.165$$

Solving these two equations:

$$\boxed{v_{An}=0.433\text{ m/s}}$$

$$\boxed{v_{Bn}=2.598\text{ m/s}}$$

### Step 2: Tangential components

For smooth spheres, tangential impulse is zero:

$$v_{At}=u_{At}=-2.5\text{ m/s}$$

$$v_{Bt}=u_{Bt}=0$$

### Step 3: Reconstruct Cartesian velocities

For A:

$$\mathbf v_A=v_{An}\mathbf n+v_{At}\mathbf t$$

$$v_{Ax}=0.433\cos30^\circ+(-2.5)(-\sin30^\circ)=1.625$$

$$v_{Ay}=0.433\sin30^\circ+(-2.5)\cos30^\circ=-1.949$$

Therefore:

$$\boxed{\mathbf v_A=1.625\mathbf i-1.949\mathbf j\text{ m/s}}$$

For B:

$$\mathbf v_B=v_{Bn}\mathbf n$$

$$\boxed{\mathbf v_B=2.250\mathbf i+1.299\mathbf j\text{ m/s}}$$

### Step 4: Check momentum

Initial momentum is:

$$\mathbf P_1=2(5\mathbf i)=10\mathbf i$$

Final x-momentum:

$$P_{2x}=2(1.625)+3(2.250)=10.000$$

Final y-momentum:

$$P_{2y}=2(-1.949)+3(1.299)\approx0$$

Both components agree with initial momentum (allowing for rounding).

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