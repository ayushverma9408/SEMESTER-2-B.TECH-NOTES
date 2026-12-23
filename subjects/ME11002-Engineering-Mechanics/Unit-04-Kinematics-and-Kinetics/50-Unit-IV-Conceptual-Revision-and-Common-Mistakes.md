# Lesson 50 — Unit IV Conceptual Revision and Common Mistakes

> **Goal:** Learn to recognise which physical principle applies before substituting values. Many difficult exam questions test the model, not the algebra.

## 1. Kinematics: position, velocity and acceleration

### Key distinctions

- Position describes location relative to a chosen origin.
- Displacement is the change in position; distance is the path length.
- Velocity is the rate of change of position.
- Acceleration is the rate of change of velocity.

A particle can have:
- Positive velocity and negative acceleration: moving in the positive direction while slowing down.
- Negative velocity and negative acceleration: moving in the negative direction while speeding up.
- Zero velocity at an instant but nonzero acceleration, as at the highest point of a vertical throw.

**Exam trap:** Do not conclude that the particle is at rest for an interval just because its velocity is zero at one instant.

For variable acceleration, use:

$$a=\frac{dv}{dt},\qquad v=\frac{ds}{dt}$$

If acceleration is given as a function of position, use:

$$a=v\frac{dv}{ds}$$

This follows from the chain rule and is often more convenient than integrating with respect to time.

## 2. Curvilinear motion

In Cartesian coordinates:

$$\mathbf v=v_x\mathbf i+v_y\mathbf j$$

$$\mathbf a=a_x\mathbf i+a_y\mathbf j$$

In tangential-normal coordinates:

$$\mathbf a=a_t\mathbf e_t+a_n\mathbf e_n$$

$$a_t=\frac{dv}{dt},\qquad a_n=\frac{v^2}{\rho}$$

Here $\rho$ is the radius of curvature. The normal component points toward the centre of curvature.

**Exam trap:** At constant speed, tangential acceleration is zero, but normal acceleration may still be nonzero.

For projectile motion without air resistance:
- Horizontal acceleration is zero.
- Vertical acceleration is $-g$ if upward is positive.
- At the highest point, only the vertical velocity component becomes zero; horizontal velocity remains unchanged.

## 3. Constrained motion

For an inextensible cable, total cable length is constant. Write the length equation before differentiating.

If a movable pulley is supported by two cable segments, its displacement may contribute twice to cable length. The exact relation depends on the pulley arrangement.

**Exam trap:** Do not memorise a velocity ratio without drawing the actual cable path. Count the variable cable segments.

For connected bodies, acceleration directions must follow the cable constraint, not be guessed independently.

## 4. Rigid-body kinematics

For two points A and B on the same rigid body:

$$\mathbf v_B=\mathbf v_A+\boldsymbol\omega\times\mathbf r_{B/A}$$

$$\mathbf a_B=\mathbf a_A+\boldsymbol\alpha\times\mathbf r_{B/A}
-\omega^2\mathbf r_{B/A}$$

The final term is directed from B toward A when written as $-\omega^2\mathbf r_{B/A}$.

**Exam traps:**
- Relative velocity is perpendicular to the line joining the points for pure rotation about A.
- Relative acceleration contains both tangential and normal components.
- Zero velocity at an instantaneous centre does not imply zero acceleration there.
- The instantaneous centre is a velocity tool; it does not automatically simplify acceleration equations.

## 5. Particle kinetics

Newton's second law:

$$\sum\mathbf F=m\mathbf a$$

Draw an FBD of the body being analysed. Include only forces acting on that body.

On an incline:
- Weight acts vertically downward.
- Normal reaction is perpendicular to the plane.
- Friction acts along the contact surface and opposes relative or impending sliding.

**Exam trap:** Friction does not always point opposite the body's overall motion. It opposes relative slipping (or its tendency) at the contact.

## 6. D'Alembert's principle

An inertia force $-m\mathbf a$ may be introduced to write a dynamic-equilibrium form:

$$\sum\mathbf F-m\mathbf a=0$$

It is a rearrangement of Newton's second law, not a new physical contact force.

**Exam trap:** Do not include the inertia force in an ordinary FBD as if it were an actual external interaction unless explicitly using the D'Alembert formulation.

## 7. Work-energy and power

For a particle:

$$T_1+\sum U_{1\to2}=T_2$$

For a rigid body in plane motion:

$$T=\frac12mv_G^2+\frac12I_G\omega^2$$

Power delivered by a force:

$$P=\mathbf F\cdot\mathbf v$$

Power delivered by a torque:

$$P=M\omega$$

**Exam traps:**
- Work depends on displacement, not just force magnitude.
- A force perpendicular to instantaneous velocity has zero instantaneous power.
- Rolling kinetic energy has both translation and rotation.
- Mechanical energy is not conserved if non-conservative work is present; include that work explicitly.

## 8. Impulse and momentum

$$\mathbf p=m\mathbf v$$

$$\sum\mathbf J=m\mathbf v_2-m\mathbf v_1$$

For a system:

$$\mathbf P_1+\sum\mathbf J_{ext}=\mathbf P_2$$

**Exam traps:**
- Momentum is a vector.
- Impulse is the signed area under the force-time graph.
- System momentum is conserved only if external impulse is zero or negligible over the interval.
- Internal impulses cancel in the total-system equation; they do not cancel if you analyse only one body.

## 9. Impact and restitution

For direct central impact along the line of impact:

$$e=\frac{\text{relative speed of separation}}{\text{relative speed of approach}}$$

For the standard approach arrangement:

$$v_2-v_1=e(u_1-u_2)$$

Use this together with momentum conservation when external impulse is negligible.

**Exam traps:**
- Restitution applies to the relative normal velocities, not total velocity magnitudes.
- Kinetic energy is conserved only for a perfectly elastic impact ($e=1$).
- For oblique impact between smooth bodies, tangential components remain unchanged, while normal components are governed by momentum and restitution.

## 10. Rigid-body kinetics and rolling

For general plane motion:

$$\sum F_x=ma_{Gx},\quad \sum F_y=ma_{Gy},\quad \sum M_G=I_G\alpha$$

For rolling without slipping on a fixed surface:

$$v_G=R\omega,\qquad a_G=R\alpha$$

These are signed relations only when directions have been defined consistently; otherwise use magnitudes with explicit directions.

**Exam traps:**
- $\sum M_G=I_G\alpha$ is the mass-centre moment equation.
- Do not use $\sum M_O=I_O\alpha$ about an arbitrary accelerating point.
- Static friction is not automatically $\mu_sN$.
- Check the required friction against $|f|\leq\mu_sN$.
- The contact point has zero instantaneous velocity in ideal rolling on a fixed surface, but its acceleration need not be zero.

## 11. Choosing the method

| What the question gives or asks | First method to consider |
|---|---|
| Displacement, velocity and time | Kinematics |
| Cable lengths and pulley ratios | Constraint equation |
| Unknown forces and acceleration | Newton's second law |
| Dynamic equilibrium representation | D'Alembert |
| Speed after a known displacement | Work-energy |
| Force acting over a short time | Impulse-momentum |
| Collision before and after impact | Momentum + restitution |
| Rotating body's angular acceleration | Moment equation |
| Rolling body's acceleration | Translation + rotation + no-slip constraint |

## 12. Quick self-test

1. Can acceleration be negative while velocity is positive? **Yes.**
2. Can normal acceleration exist at constant speed? **Yes, on a curved path.**
3. Does a zero instantaneous velocity imply zero acceleration? **No.**
4. Is friction always equal to $\mu_sN$? **No; that is the limiting value.**
5. Is momentum conserved for every individual body in a collision? **No; use the system or include the contact impulse.**
6. Is kinetic energy conserved whenever momentum is conserved? **No.**
7. Does $e=0$ imply equal normal velocities immediately after impact? **Yes.**
8. Does a rolling contact point have zero acceleration? **Not in general.**

---
**Next:** Lesson 51 gathers the Unit IV equations into a structured formula sheet, with symbol meanings and conditions of use.