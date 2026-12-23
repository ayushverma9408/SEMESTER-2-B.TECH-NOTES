# Lesson 35 — Relative Velocity in Rigid Bodies

> **Goal:** Determine unknown velocities of points on a rigid body using geometry and the rigid-body velocity equation.

## 1. The central idea

Two points fixed in the same rigid body cannot move independently. Their relative velocity is caused by the body's rotation.

For points A and B:

$$\\boxed{\\mathbf v_B=\\mathbf v_A+\\boldsymbol\\omega\\times\\mathbf r_{B/A}}$$

- $\\mathbf v_A$: velocity of point A.
- $\\mathbf v_B$: velocity of point B.
- $\\boldsymbol\\omega$: angular velocity of the body.
- $\\mathbf r_{B/A}$: vector from A to B.

The relative velocity $\\mathbf v_{B/A}=\\mathbf v_B-\\mathbf v_A$ is perpendicular to AB and has magnitude:

$$v_{B/A}=\\omega(AB)$$

## 2. Planar component equations

For counterclockwise angular velocity $\\omega$ and:

$$\\mathbf r_{B/A}=x\\mathbf i+y\\mathbf j$$

the cross product gives:

$$\\mathbf v_B=\\mathbf v_A-\\omega y\\mathbf i+\\omega x\\mathbf j$$

Thus:

$$v_{Bx}=v_{Ax}-\\omega y$$

$$v_{By}=v_{Ay}+\\omega x$$

These signed equations are safer than guessing directions from a sketch.

## 3. Worked example — rotating rod with one known endpoint

A horizontal rod AB is 2 m long. At an instant, A moves right at 3 m/s and the rod rotates counterclockwise at 2 rad/s. Find the velocity of B.

Take $x$ to the right and $y$ upward. Since AB is horizontal:

$$\\mathbf r_{B/A}=2\\mathbf i$$

$$\\boldsymbol\\omega=2\\mathbf k$$

$$\\boldsymbol\\omega\\times\\mathbf r_{B/A}
=(2\\mathbf k)\\times(2\\mathbf i)=4\\mathbf j$$

Therefore:

$$\\mathbf v_B=3\\mathbf i+4\\mathbf j\\text{ m/s}$$

Speed:

$$v_B=\\sqrt{3^2+4^2}=5\\text{ m/s}$$

B moves up and right.

## 4. Worked example — slider-crank velocity geometry

A 0.5 m connecting rod AB joins a horizontal slider A to a crank pin B. At an instant, the rod makes 30° above the horizontal. The slider moves horizontally at 2 m/s to the right. The crank pin velocity is vertical. Find the angular velocity of the connecting rod and the vertical velocity of B.

The vector from A to B is:

$$\\mathbf r_{B/A}=0.5(\\cos30^\\circ\\mathbf i+\\sin30^\\circ\\mathbf j)$$

$$=0.433\\mathbf i+0.25\\mathbf j$$

Let the rod angular velocity be $\\omega\\mathbf k$. Then:

$$\\mathbf v_B=2\\mathbf i+\\omega\\mathbf k\\times(0.433\\mathbf i+0.25\\mathbf j)$$

Using $\\mathbf k\\times\\mathbf i=\\mathbf j$ and $\\mathbf k\\times\\mathbf j=-\\mathbf i$:

$$\\mathbf v_B=(2-0.25\\omega)\\mathbf i+(0.433\\omega)\\mathbf j$$

B has vertical velocity, so its horizontal component is zero:

$$2-0.25\\omega=0\\quad\\Rightarrow\\quad\\omega=8\\text{ rad/s}$$

Then:

$$v_{By}=0.433(8)=3.464\\text{ m/s upward}$$

## 5. Instantaneous centre of zero velocity

For general plane motion, there is an instantaneous point whose velocity is zero relative to the chosen ground frame. At that instant, the body can be treated as rotating about this point for velocity calculations.

If P is the instantaneous centre:

$$v_A=\\omega(PA),\\qquad v_B=\\omega(PB)$$

The velocity of each point is perpendicular to the line joining it to P.

**Caution:** The instantaneous centre is a velocity tool. It is not necessarily a fixed physical pivot, and it cannot be used as if the body had pure rotation for acceleration calculations.

## 6. Finding the instantaneous centre

If the directions of velocity of two points are known:
1. Draw a line through A perpendicular to $\\mathbf v_A$.
2. Draw a line through B perpendicular to $\\mathbf v_B$.
3. Their intersection is the instantaneous centre, if the lines are not parallel.
4. Use $v=\\omega r$ to find angular speed.

If the two velocity directions are parallel, the instantaneous centre may lie at infinity, corresponding to instantaneous translation.

## 7. Common mistakes

- Using the vector from B to A while applying the B relative to A formula.
- Forgetting that relative velocity is perpendicular to the line joining the points.
- Treating angular velocity as a scalar without a sign convention.
- Assuming a slider's velocity can have a component perpendicular to its guide.
- Using an instantaneous centre to determine acceleration without additional analysis.

## 8. Practice

**A.** A 1.2 m horizontal bar rotates clockwise at 5 rad/s. A moves upward at 1 m/s. Find B's velocity.

Take counterclockwise positive, so $\\omega=-5$ rad/s and $\\mathbf r_{B/A}=1.2\\mathbf i$.

$$\\mathbf v_B=1\\mathbf j+(-5\\mathbf k)\\times(1.2\\mathbf i)$$

$$\\boxed{\\mathbf v_B=-6\\mathbf j+1\\mathbf j=-5\\mathbf j\\text{ m/s}}$$

B moves downward at 5 m/s.

**B.** A point is 0.4 m from the instantaneous centre and the body rotates at 6 rad/s. Find its speed.

$$v=6(0.4)=2.4\\text{ m/s}$$

**C.** Why must the relative velocity vector be perpendicular to AB?

**Answer:** The distance AB is constant. Differentiating $\\mathbf r_{B/A}\\cdot\\mathbf r_{B/A}=L^2$ gives $\\mathbf r_{B/A}\\cdot\\mathbf v_{B/A}=0$.

---
**Next:** Lesson 36 derives relative acceleration, including tangential and centripetal terms.