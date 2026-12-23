# Lesson 45 — Rigid-Body Kinetics: Equations of Motion

> **Goal:** Translate a rigid body's free-body diagram into equations for translation and rotation, and choose a useful moment centre.

## 1. From particle kinetics to rigid-body kinetics

For a particle, Newton's second law is:

$$\sum \mathbf F=m\mathbf a$$

A rigid body can translate and rotate at the same time. Its mass centre $G$ translates, while the body rotates about $G$ (or an instantaneous centre for velocity analysis).

For planar motion, the equations are:

$$\boxed{\sum F_x=ma_{Gx}}$$

$$\boxed{\sum F_y=ma_{Gy}}$$

$$\boxed{\sum M_G=I_G\alpha}$$

Here:
- $m$ = total mass of the body.
- $a_{Gx},a_{Gy}$ = acceleration components of its mass centre.
- $I_G$ = mass moment of inertia about the axis through $G$, perpendicular to the plane.
- $\alpha$ = angular acceleration, taken positive counterclockwise if chosen so.

The first two equations control translation; the third controls rotation.

## 2. Why the moment equation is usually taken about G

For a general plane motion, the moment equation about the mass centre has the clean form:

$$\sum M_G=I_G\alpha$$

Taking moments about another fixed point O requires care. If O is fixed in an inertial frame:

$$\sum M_O=I_G\alpha+\mathbf r_{G/O}\times m\mathbf a_G$$

The extra term accounts for the translational acceleration of the mass centre. Do not write $\sum M_O=I_O\alpha$ for an arbitrary moving body unless the conditions for that special form are satisfied.

## 3. Pure translation

In pure translation, $\alpha=0$ and all points have the same acceleration:

$$\sum M_G=0$$

The body can still have nonzero angular velocity only if it is not changing its orientation; for pure translation its angular velocity is zero.

**Example:** A 20 kg crate is pulled horizontally by 100 N on a frictionless floor. Its acceleration is:

$$a_G=\frac{100}{20}=\boxed{5\text{ m/s}^2}$$

There is no angular acceleration if the pull's line of action passes through the mass centre and no other unbalanced moment acts.

## 4. Fixed-axis rotation

For rotation about a fixed axis through O:

$$\boxed{\sum M_O=I_O\alpha}$$

This is the rotational analogue of $\sum F=ma$.

If a constant torque acts:

$$\alpha=\frac{\sum M_O}{I_O}$$

### Worked example — torque on a flywheel

A flywheel has mass moment of inertia $0.40\text{ kg·m}^2$. A constant net torque of 8 N·m acts on it. Find its angular acceleration.

$$8=0.40\alpha$$

$$\boxed{\alpha=20\text{ rad/s}^2}$$

If it starts from rest, its angular speed after 3 s is:

$$\omega=\omega_0+\alpha t=0+20(3)=\boxed{60\text{ rad/s}}$$

## 5. General plane motion

For a body translating and rotating:

$$\sum F_x=ma_{Gx},\qquad \sum F_y=ma_{Gy}$$

$$\sum M_G=I_G\alpha$$

These are three scalar equations. In many problems, kinematic constraints provide additional relations between $a_G$ and $\alpha$.

A useful workflow:
1. Isolate the body and draw every external force.
2. Mark the mass centre and its acceleration.
3. Choose positive x, y and angular directions.
4. Write force equations through G.
5. Write the moment equation about G.
6. Add the kinematic constraint.
7. Solve and check signs.

## 6. Worked example — a force applied away from the centre

A uniform disk of mass 10 kg and radius 0.5 m is free to move on a smooth horizontal surface. A horizontal force of 20 N is applied tangentially at its rim. Find the acceleration of its centre and its angular acceleration.

The disk's mass moment of inertia is:

$$I_G=\frac12mR^2=\frac12(10)(0.5)^2=1.25\text{ kg·m}^2$$

Translation:

$$\sum F_x=ma_G\Rightarrow20=10a_G$$

$$\boxed{a_G=2\text{ m/s}^2}$$

Moment about G:

$$\sum M_G=I_G\alpha$$

$$20(0.5)=1.25\alpha$$

$$\boxed{\alpha=8\text{ rad/s}^2}$$

The disk both translates and rotates. The force produces translation through its net force and rotation through its moment about G.

## 7. Common mistakes

- Using the mass moment of inertia about the wrong axis.
- Forgetting that $I_G$ is about the mass centre.
- Mixing clockwise and counterclockwise signs.
- Writing a fixed-point moment equation about a point that is actually accelerating.
- Assuming the centre acceleration and angular acceleration are always linked; a constraint is needed.

## 8. Practice problems

**A.** A rotor has $I_O=2.5\text{ kg·m}^2$ and net torque 15 N·m. Find angular acceleration.

$$\alpha=\frac{15}{2.5}=\boxed{6\text{ rad/s}^2}$$

**B.** A 12 kg body has centre acceleration 3 m/s² right. Find the resultant horizontal force.

$$\sum F_x=12(3)=\boxed{36\text{ N right}}$$

**C.** A body has $\sum M_G=18$ N·m and $I_G=3$ kg·m². Find angular acceleration.

$$\alpha=\frac{18}{3}=\boxed{6\text{ rad/s}^2}$$

---
**Next:** Lesson 46 combines general plane motion with rolling constraints and the no-slip condition.