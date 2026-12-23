# Lesson 46 — General Plane Motion and Rolling

> **Goal:** Combine rigid-body acceleration relations with rolling constraints and solve bodies moving along rough surfaces.

## 1. General plane motion

A rigid body's motion in a plane can be viewed as translation of its mass centre plus rotation about the mass centre.

For any point P on the body:

$$\mathbf v_P=\mathbf v_G+\boldsymbol\omega\times\mathbf r_{P/G}$$

$$\boxed{\mathbf a_P=\mathbf a_G+\boldsymbol\alpha\times\mathbf r_{P/G}
+\boldsymbol\omega\times(\boldsymbol\omega\times\mathbf r_{P/G})}$$

The acceleration terms are:
- Translational acceleration of G.
- Tangential acceleration relative to G, from $\alpha$.
- Normal (centripetal) acceleration relative to G, directed toward G, with magnitude $\omega^2r$.

## 2. Rolling without slipping

For a circular body rolling on a fixed horizontal surface without slipping:

$$\boxed{v_G=R\omega}$$

$$\boxed{a_G=R\alpha}$$

These are magnitudes. The signs depend on the chosen positive directions. For a wheel moving right and rotating clockwise, the angular velocity is clockwise.

The contact point has zero instantaneous velocity relative to the ground. Its acceleration is not generally zero.

## 3. Rolling down an inclined plane — derive, do not memorise

Consider a body of mass $m$, radius $R$ and mass moment of inertia $I_G$ rolling down a fixed incline of angle $\theta$.

Take down the slope as positive. Let friction $f$ act up the slope.

Translation along the slope:

$$mg\sin\theta-f=ma$$

Moment about G:

$$fR=I_G\alpha$$

No-slip condition:

$$a=R\alpha$$

Therefore:

$$f=\frac{I_Ga}{R^2}$$

Substitute into translation:

$$mg\sin\theta-\frac{I_Ga}{R^2}=ma$$

Hence:

$$\boxed{a=\frac{g\sin\theta}{1+I_G/(mR^2)}}$$

and:

$$\boxed{f=\frac{I_G}{R^2}a}$$

The required friction must not exceed the available static friction. If it does, the no-slip assumption is impossible and slipping analysis is needed.

## 4. Worked example — uniform solid cylinder

A uniform solid cylinder of mass 10 kg and radius 0.2 m rolls down a fixed 30° incline without slipping. Find its acceleration, angular acceleration and friction force. Use $I_G=\frac12mR^2$.

First:

$$\frac{I_G}{mR^2}=\frac12$$

Thus:

$$a=\frac{g\sin30^\circ}{1+1/2}
=\frac{9.81(0.5)}{1.5}$$

$$\boxed{a=3.27\text{ m/s}^2 down the incline}}$$

Angular acceleration:

$$\alpha=\frac{a}{R}=\frac{3.27}{0.2}
=\boxed{16.35\text{ rad/s}^2}$$

Friction:

$$f=\frac12ma=\frac12(10)(3.27)$$

$$\boxed{f=16.35\text{ N up the incline}}$$

Check translation:

$$10(9.81)(0.5)-16.35=32.70\text{ N}=10(3.27)$$

## 5. General point acceleration example

A wheel has centre acceleration $2\mathbf i$ m/s², angular velocity $4$ rad/s counterclockwise and angular acceleration $5$ rad/s² counterclockwise. Its radius is 0.3 m. Find the acceleration of its top point relative to ground.

At the top point:

$$\mathbf r_{P/G}=0.3\mathbf j$$

Tangential term:

$$\boldsymbol\alpha\times\mathbf r=5\mathbf k\times0.3\mathbf j=-1.5\mathbf i$$

Normal term:

$$\boldsymbol\omega\times(\boldsymbol\omega\times\mathbf r)
=-\omega^2\mathbf r=-16(0.3)\mathbf j=-4.8\mathbf j$$

Therefore:

$$\mathbf a_P=2\mathbf i-1.5\mathbf i-4.8\mathbf j$$

$$\boxed{\mathbf a_P=0.5\mathbf i-4.8\mathbf j\text{ m/s}^2}$$

This example is general plane motion; the given centre and angular accelerations need not satisfy a no-slip constraint.

## 6. Static friction and the no-slip check

Static friction adjusts to the value required by the equations, up to its limiting value:

$$|f|\leq\mu_sN$$

A safe procedure:
1. Assume rolling without slipping.
2. Solve the equations and calculate the required friction.
3. Find the normal reaction.
4. Check $|f|\leq\mu_sN$.
5. If the inequality fails, the body slips; use kinetic friction and remove the no-slip acceleration constraint.

Do not automatically set $f=\mu_sN$. That equality applies only at impending slip.

## 7. Common exam traps

- Confusing angular velocity direction with the direction of centre motion.
- Omitting the $\omega^2r$ normal acceleration term.
- Assuming the contact point has zero acceleration because its instantaneous velocity is zero.
- Setting friction equal to $\mu_sN$ in every rolling problem.
- Using $a=R\alpha$ without checking whether the surface is fixed and there is no slip.

## 8. Practice problems

**A.** A solid disk rolls without slipping down a 30° incline. Find its acceleration.

$$a=\frac{g\sin30^\circ}{1+1/2}=\boxed{3.27\text{ m/s}^2}$$

**B.** A wheel of radius 0.4 m rolls without slipping with centre speed 6 m/s. Find angular speed magnitude.

$$\omega=\frac{v_G}{R}=\frac{6}{0.4}=\boxed{15\text{ rad/s}}$$

**C.** Explain why the contact point's instantaneous velocity can be zero while its acceleration is nonzero.

**Answer:** Zero instantaneous velocity does not mean zero rate of change of velocity. The contact point's acceleration includes tangential and normal components as well as centre acceleration.

---
**Next:** Lesson 47 develops work-energy and impulse-momentum methods for rotating rigid bodies.