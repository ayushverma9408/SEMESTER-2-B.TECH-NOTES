# Lesson 60 — Rolling Cylinder Down an Incline: Kinetics Challenge

> Rolling problems require two linked equations: translation of the centre of mass and rotation about the centre. The no-slip condition links them.

## Problem — Uniform solid cylinder on a rough incline

A uniform solid cylinder of mass 10 kg and radius 0.20 m starts from rest and rolls down a 30° incline without slipping. Find:
1. Its acceleration down the plane.
2. The friction force.
3. The minimum coefficient of static friction needed to prevent slipping.

Use $g=9.81$ m/s².

## Step 1: Draw the FBD

Forces on the cylinder:
- Weight $mg$ vertically downward through its centre.
- Normal reaction $N$ perpendicular to the plane.
- Static friction $f$ up the plane.

Why is friction up the plane? Gravity tends to make the centre move down the slope, while the frictional torque is what produces the required clockwise angular acceleration for rolling down.

## Step 2: Translation along the incline

Choose down the plane as positive:

$$mg\sin\theta-f=ma$$

## Step 3: Rotation about the centre

Only friction produces a moment about the centre:

$$fR=I_G\alpha$$

For a uniform solid cylinder:

$$I_G=\frac12mR^2$$

The no-slip condition is:

$$a=\alpha R$$

Substitute:

$$fR=\frac12mR^2\frac{a}{R}$$

$$\boxed{f=\frac12ma}$$

## Step 4: Solve for acceleration

Insert the friction relation into translation:

$$mg\sin\theta-\frac12ma=ma$$

$$mg\sin\theta=\frac32ma$$

$$a=\frac23g\sin\theta$$

For $\theta=30^\circ$:

$$\boxed{a=3.270\text{ m/s}^2}$$

## Step 5: Calculate friction and normal reaction

$$f=\frac12ma=\frac12(10)(3.270)$$

$$\boxed{f=16.35\text{ N up the plane}}$$

Normal equilibrium:

$$N=mg\cos30^\circ$$

$$\boxed{N=84.96\text{ N}}$$

## Step 6: Minimum static-friction coefficient

At the threshold of slipping:

$$f=\mu_{s,\min}N$$

$$\mu_{s,\min}=\frac{16.35}{84.96}$$

$$\boxed{\mu_{s,\min}\approx0.1925}$$

Thus, no-slip rolling is possible if the available coefficient is at least this value.

## Energy verification

After descending a vertical height h, conservation of mechanical energy gives:

$$mgh=\frac12mv^2+\frac12I_G\omega^2$$

Use $I_G=\frac12mR^2$ and $v=R\omega$:

$$mgh=\frac12mv^2+\frac14mv^2=\frac34mv^2$$

Therefore:

$$\boxed{v=\sqrt{\frac43gh}}$$

This agrees with the acceleration-based result for constant incline angle and acceleration.

## Compare with sliding

A particle sliding without rotation has acceleration $g\sin\theta$ if friction is absent. A rolling cylinder accelerates more slowly because some gravitational potential energy becomes rotational kinetic energy.

## Common mistakes

- Taking friction down the plane without checking the required angular acceleration.
- Applying $a=\alpha R$ when slipping occurs.
- Using the wrong mass moment of inertia.
- Taking moments about the contact point without accounting for the acceleration/kinematic assumptions correctly.
- Assuming static friction must always equal $\mu_sN$; it is only at the limiting value when impending slip occurs.

## Practice

1. Derive the acceleration of a uniform solid sphere, using $I_G=\frac25mR^2$.
2. For a solid cylinder on a 20° incline, find the minimum coefficient for rolling without slipping.
3. A solid cylinder rolls down through a vertical drop of 1.5 m. Find its speed at the bottom, assuming no energy loss.

**Answers:** 1. $a=\frac57g\sin\theta$; 2. $\mu_{s,min}=\frac13\tan20^\circ\approx0.1213$; 3. $v=\sqrt{\frac43(9.81)(1.5)}\approx4.43$ m/s.

---
**End of Lesson 60.** The next stage can combine multiple bodies, rolling constraints and energy methods in longer exam-style questions.