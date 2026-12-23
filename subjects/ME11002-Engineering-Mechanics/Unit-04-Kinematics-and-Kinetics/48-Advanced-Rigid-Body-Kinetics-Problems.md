# Lesson 48 — Advanced Rigid-Body Kinetics: Integrated Problems

> **Goal:** Combine free-body diagrams, translation, rotation, rolling constraints and energy methods in multi-step problems.

These are original exam-style problems designed around classical mechanics reasoning. They are not reproduced textbook questions.

## Problem 1 — Solid cylinder rolling down an incline

A uniform solid cylinder of mass 8 kg and radius 0.25 m rolls without slipping down a 30° incline. Find:
1. Acceleration of its centre.
2. Angular acceleration.
3. Friction force and its direction.
4. Minimum coefficient of static friction required.

For a solid cylinder:

$$I_G=\frac12mR^2$$

Take down the plane as positive. Translation:

$$mg\sin\theta-f=ma$$

Rotation about G:

$$fR=I_G\alpha$$

No slip:

$$a=R\alpha$$

Thus:

$$f=\frac{I_G}{R^2}a=\frac12ma$$

Substitute:

$$mg\sin\theta-\frac12ma=ma$$

$$a=\frac23g\sin30^\circ=\boxed{3.27\text{ m/s}^2}$$

Angular acceleration:

$$\alpha=\frac{3.27}{0.25}=\boxed{13.08\text{ rad/s}^2}$$

Friction:

$$f=\frac12(8)(3.27)=\boxed{13.08\text{ N up the plane}}$$

Normal reaction:

$$N=mg\cos30^\circ=8(9.81)(0.8660)=67.93\text{ N}$$

At impending slip, $f=\mu_sN$. Therefore the minimum coefficient is:

$$\mu_{s,min}=\frac{13.08}{67.93}=\boxed{0.193}$$

For rolling without slipping, the actual available coefficient must be at least this value.

## Problem 2 — A uniform disk pulled at its centre on a rough floor

A uniform disk of mass 12 kg and radius 0.3 m rests on a rough horizontal floor. A horizontal force of 30 N is applied through its centre. Determine whether it can roll without slipping, and find its acceleration and angular acceleration if it does.

**Key reasoning:** A force through the centre produces no direct moment about G. Friction must provide the torque needed for rotation.

Assume the disk accelerates right and rotates clockwise. Let friction act left with magnitude $f$.

Translation:

$$30-f=12a$$

Moment about G:

$$fR=I_G\alpha$$

For a solid disk, $I_G=\frac12mR^2$. No slip gives $a=R\alpha$:

$$fR=\frac12mR^2\frac{a}{R}$$

$$f=\frac12ma=6a$$

Substitute into translation:

$$30-6a=12a$$

$$\boxed{a=1.667\text{ m/s}^2\text{ right}}$$

Then:

$$f=6(1.667)=\boxed{10.0\text{ N left}}$$

$$\alpha=\frac{a}{R}=\frac{1.667}{0.3}
=\boxed{5.56\text{ rad/s}^2\text{ clockwise}}$$

The normal reaction is $N=mg=117.72$ N. The no-slip condition requires:

$$\mu_s\geq\frac{f}{N}=\frac{10}{117.72}=\boxed{0.085}$$

Thus rolling without slipping is possible if the available static-friction coefficient is at least 0.085.

## Problem 3 — Flywheel with a resisting torque

A flywheel has $I=1.2\text{ kg·m}^2$ and initial angular speed 20 rad/s. A constant resisting torque of 6 N·m acts until it stops. Find:
1. Angular deceleration.
2. Time to stop.
3. Angular displacement before stopping.
4. Work done by the resisting torque.

Take the initial direction as positive. The resisting torque is -6 N·m.

Equation of rotation:

$$-6=1.2\alpha$$

$$\boxed{\alpha=-5\text{ rad/s}^2}$$

Time to stop:

$$0=20-5t\Rightarrow\boxed{t=4\text{ s}}$$

Angular displacement:

$$\omega_2^2=\omega_1^2+2\alpha\Delta\theta$$

$$0=20^2+2(-5)\Delta\theta$$

$$\boxed{\Delta\theta=40\text{ rad}}$$

Work by resisting torque:

$$U=M\Delta\theta=-6(40)=\boxed{-240\text{ J}}$$

Initial rotational kinetic energy:

$$T_1=\frac12(1.2)(20)^2=240\text{ J}$$

Final kinetic energy is zero, so the work-energy result agrees.

## Problem 4 — General plane motion of a bar

A slender bar of length 2 m has mass centre G accelerating right at 3 m/s². Its angular acceleration is 4 rad/s² counterclockwise. The bar has mass 6 kg. Find the resultant external force components and the resultant moment about G. Take the bar's plane as x-y.

Translation:

$$\sum F_x=ma_{Gx}=6(3)=\boxed{18\text{ N}}$$

$$\sum F_y=ma_{Gy}=0$$

Moment of inertia of a slender bar about its centre, perpendicular to its plane:

$$I_G=\frac1{12}mL^2=\frac1{12}(6)(2)^2=2\text{ kg·m}^2$$

Moment equation:

$$\sum M_G=I_G\alpha=2(4)=\boxed{8\text{ N·m counterclockwise}}$$

This determines the resultant force and moment, not the individual support or pin reactions. Those require the actual connection geometry.

## A reliable strategy for difficult rigid-body questions

1. Identify whether the body translates, rotates about a fixed axis, or has general plane motion.
2. Draw a separate FBD for every body.
3. Mark G and the correct mass moment of inertia.
4. Write $\sum F_x=ma_{Gx}$ and $\sum F_y=ma_{Gy}$.
5. Write $\sum M_G=I_G\alpha$ for general plane motion.
6. Add rolling, cable or contact constraints only when physically justified.
7. Use work-energy if the question asks for speed after a displacement and forces are conservative or their work is known.
8. Use impulse-momentum for short-time changes.
9. Check signs, units, and whether the calculated friction is within its available limit.

## Challenge set

**1.** A solid cylinder and a thin hoop have equal masses and radii and roll without slipping from rest down the same incline. Which reaches the bottom first?

**Answer:** The solid cylinder. Its ratio $I_G/(mR^2)=1/2$ is smaller than the hoop's ratio 1, so its acceleration is larger.

**2.** A disk is pulled at its centre on a rough horizontal floor. Which way does friction act if the disk rolls to the right without slipping?

**Answer:** Left. It supplies the clockwise moment required for rolling.

**3.** Why is taking moments about G convenient in general plane motion?

**Answer:** It gives the direct relation $\sum M_G=I_G\alpha$ without an additional translational-acceleration moment term.

**4.** A flywheel's angular speed doubles. By what factor does its rotational kinetic energy change?

**Answer:** It becomes four times as large because $T=\frac12I\omega^2$.

## Quick revision — rigid-body kinetics

| Concept | Equation |
|---|---|
| Translation | $\sum\mathbf F=m\mathbf a_G$ |
| Rotation about G | $\sum M_G=I_G\alpha$ |
| Fixed-axis rotation | $\sum M_O=I_O\alpha$ |
| General point velocity | $\mathbf v_P=\mathbf v_G+\boldsymbol\omega\times\mathbf r_{P/G}$ |
| General point acceleration | $\mathbf a_P=\mathbf a_G+\boldsymbol\alpha\times\mathbf r-\omega^2\mathbf r$ (for planar rotation, with $\mathbf r$ from G to P) |
| Rolling without slip | $v_G=R\omega,\ a_G=R\alpha$ (magnitudes) |
| Rigid-body kinetic energy | $T=\frac12mv_G^2+\frac12I_G\omega^2$ |
| Angular impulse-momentum | $I\omega_1+\int M\,dt=I\omega_2$ |

---
**Unit IV progress:** Lessons 29–48 now cover kinematics, particle kinetics, impulse and impact, and rigid-body kinetics. Final unit revision and a full mock examination remain.