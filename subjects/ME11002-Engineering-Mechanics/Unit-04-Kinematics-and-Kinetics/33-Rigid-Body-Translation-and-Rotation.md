# Lesson 33 — Rigid-Body Translation and Rotation

> **Goal:** Distinguish translation from rotation and describe the motion of a rigid body using angular variables.

## 1. What makes a body rigid?

A rigid body is an idealisation in which the distance between every pair of points remains constant during motion. Real bodies deform slightly, but the rigid-body model is useful when deformation is negligible for the problem.

A rigid body can undergo:
- **Translation:** every line in the body remains parallel to its original orientation.
- **Rotation:** the body turns about an axis; points generally travel along circular paths around that axis.
- **General plane motion:** translation and rotation occur together.

## 2. Pure translation

In pure translation, every point has the same velocity and acceleration at a given instant:

$$\\mathbf v_A=\\mathbf v_B,\\qquad \\mathbf a_A=\\mathbf a_B$$

The path may be straight or curved. Curvilinear translation does not mean that the body rotates; its orientation remains unchanged.

**Example:** A rectangular lift moving vertically without tilting undergoes rectilinear translation.

## 3. Rotation about a fixed axis

For a body rotating about a fixed axis, each point not on the axis moves in a circle centred on the axis.

Angular displacement is $\\theta$ (radians), angular velocity is:

$$\\omega=\\frac{d\\theta}{dt}$$

and angular acceleration is:

$$\\alpha=\\frac{d\\omega}{dt}=\\frac{d^2\\theta}{dt^2}$$

For constant angular acceleration:

$$\\omega=\\omega_0+\\alpha t$$

$$\\theta=\\theta_0+\\omega_0t+\\frac12\\alpha t^2$$

$$\\omega^2=\\omega_0^2+2\\alpha(\\theta-\\theta_0)$$

Here $\\omega_0$ and $\\theta_0$ are initial angular velocity and angular position.

## 4. Linear and angular quantities

For a point at perpendicular distance $r$ from a fixed rotation axis:

$$s=r\\theta,\\qquad v=r\\omega,\\qquad a_t=r\\alpha$$

The normal (centripetal) acceleration is:

$$a_n=r\\omega^2=\\frac{v^2}{r}$$

- $a_t$ changes the speed.
- $a_n$ changes the direction of velocity and points toward the axis.

Use radians in all these relations.

## 5. Worked example — rotating wheel

A wheel starts from rest and has constant angular acceleration $3$ rad/s² for 4 s. Find its final angular speed, angular displacement and the speed of a point 0.25 m from the axis.

**Step 1: Final angular speed**

$$\\omega=0+3(4)=12\\text{ rad/s}$$

**Step 2: Angular displacement**

$$\\Delta\\theta=0+\\frac12(3)(4^2)=24\\text{ rad}$$

**Step 3: Point speed**

$$v=r\\omega=0.25(12)=3\\text{ m/s}$$

**Answer:** $\\omega=12$ rad/s, $\\Delta\\theta=24$ rad and $v=3$ m/s.

## 6. General plane motion

A body in general plane motion translates and rotates simultaneously. The velocity of one point does not generally equal the velocity of another.

For two points A and B fixed in the same rigid body:

$$\\mathbf v_B=\\mathbf v_A+\\boldsymbol\\omega\\times\\mathbf r_{B/A}$$

where $\\mathbf r_{B/A}$ is the position vector from A to B, and $\\boldsymbol\\omega$ is angular velocity.

This relation is developed and applied in Lessons 35–36.

## 7. Worked example — identifying motion

A disc rolls along a straight horizontal floor without slipping.

- Its centre translates horizontally.
- The disc rotates about its centre.
- The instantaneous motion is general plane motion.
- The point touching the ground has zero velocity relative to the ground at that instant (for ideal pure rolling).

Do not call rolling pure translation: the orientation of the disc changes.

## 8. Common exam traps

1. Mixing degrees and radians in $s=r\\theta$.
2. Treating angular speed as linear speed; they have different units.
3. Calling every curved path rotation. A body may curve while maintaining fixed orientation.
4. Forgetting that normal acceleration exists even when angular speed is constant.
5. Assuming all points of a rotating body have equal linear speed. Their speeds depend on distance from the axis.

## 9. Practice

**A.** A wheel rotates at 8 rad/s. Find the speed of a point 0.3 m from its axis.

Solution: $v=r\\omega=0.3(8)=2.4$ m/s.

**B.** A fan accelerates uniformly from 5 to 17 rad/s in 4 s. Find angular acceleration.

Solution: $\\alpha=(17-5)/4=3$ rad/s².

**C.** Can a rigid body translate along a circular path without rotating?

**Answer:** Yes. In curvilinear translation, its orientation remains fixed while all points have the same instantaneous velocity and acceleration.

---
**Next:** Lesson 34 develops fixed-axis rotation and multi-stage angular-motion problems.