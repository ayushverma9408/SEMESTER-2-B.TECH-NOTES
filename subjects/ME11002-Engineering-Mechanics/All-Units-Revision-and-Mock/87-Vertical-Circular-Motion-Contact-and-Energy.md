# Lesson 87 — Vertical Circular Motion: Contact, Tension and Energy

## 1. The key physical idea

A particle moving in a vertical circle needs an inward resultant force. At the top, gravity may help provide this inward force. At the bottom, gravity acts opposite to the inward direction.

The normal reaction or string tension is not automatically constant. It changes with speed and position.

We will derive the minimum bottom speed required for a particle to complete a vertical circle while remaining in contact with a smooth circular track.

## 2. Worked problem

A small particle of mass \(m\) moves on the **inside** of a smooth vertical circular track of radius \(R\). It is projected upward from the lowest point.

Find:

1. the minimum speed at the bottom needed to just maintain contact throughout the circle;
2. the speed at the top for this limiting case;
3. the normal reaction at the bottom and at the top.

Assume no energy loss.

## 3. Step 1 — condition at the top

At the top, the centre of the circle is downward. Both weight and the track's normal reaction point towards the centre.

Taking inward as positive:

\[
mg+N_T=\frac{mv_T^2}{R}.
\tag{1}
\]

For the limiting case of just maintaining contact, the normal reaction at the top is zero:

\[
N_T=0.
\]

Equation (1) becomes

\[
mg=\frac{mv_T^2}{R}.
\]

Therefore,

\[
\boxed{v_T^2=gR,\qquad v_T=\sqrt{gR}}.
\]

This is the minimum speed at the top. A lower speed would require the track to pull the particle, which a contact surface cannot do.

## 4. Step 2 — use conservation of mechanical energy

Take the bottom as zero gravitational potential energy. The top is \(2R\) higher.

At the bottom:

\[
E_B=\frac12mv_B^2.
\]

At the top:

\[
E_T=\frac12mv_T^2+mg(2R).
\]

Since the track is smooth,

\[
\frac12mv_B^2
=\frac12m(gR)+2mgR.
\]

Multiply by \(2/m\):

\[
v_B^2=gR+4gR.
\]

Hence,

\[
\boxed{v_{B,\min}=\sqrt{5gR}}.
\]

This is the minimum bottom speed for a complete loop.

## 5. Step 3 — normal reaction at the bottom

At the bottom, the inward direction is upward. The normal reaction acts upward and weight acts downward:

\[
N_B-mg=\frac{mv_B^2}{R}.
\]

Use \(v_B^2=5gR\):

\[
N_B-mg=5mg.
\]

Therefore,

\[
\boxed{N_B=6mg}.
\]

At the limiting top position:

\[
\boxed{N_T=0}.
\]

## 6. Numerical example

Let \(m=0.50\) kg and \(R=1.20\) m. Use \(g=9.81\text{ m/s}^2\).

Minimum bottom speed:

\[
v_{B,\min}=\sqrt{5(9.81)(1.20)}
\]

\[
\boxed{v_{B,\min}\approx7.67\text{ m/s}}.
\]

Top speed:

\[
v_T=\sqrt{(9.81)(1.20)}
\]

\[
\boxed{v_T\approx3.43\text{ m/s}}.
\]

Bottom reaction:

\[
N_B=6(0.50)(9.81)
\]

\[
\boxed{N_B=29.43\text{ N}}.
\]

Top reaction at the limiting condition is zero.

## 7. General reaction at an intermediate position

At an angle \(\theta\) measured from the lowest point, the particle has risen by

\[
h=R(1-\cos\theta).
\]

Energy gives

\[
v^2=v_B^2-2gR(1-\cos\theta).
\]

The inward component of weight is \(-mg\cos\theta\) when inward is positive, so

\[
N-mg\cos\theta=\frac{mv^2}{R}.
\]

Thus,

\[
\boxed{N=\frac{mv^2}{R}+mg\cos\theta}.
\]

This expression is useful for checking contact at any position. For an inside track, contact requires \(N\geq0\).

## 8. Common exam traps

1. Setting the top reaction to zero for every circular-motion problem. It is zero only in the limiting minimum-speed case.
2. Using \(v_B=v_T\), even though the particle rises by \(2R\).
3. Forgetting that the centripetal acceleration points towards the centre at every point.
4. Using \(N+mg=mv^2/R\) at the bottom; the correct bottom equation is \(N-mg=mv^2/R\).
5. Confusing a smooth track's normal reaction with string tension. A string can pull; a contact surface can push.

## 9. Challenge practice

A 0.8 kg particle moves on the inside of a smooth vertical circular track of radius 0.75 m. It is projected from the bottom at 10 m/s.

Find its speed at the top and the normal reaction at the top. Does it maintain contact there?

**Answer check:**

Energy:

\[
v_T^2=10^2-4gR=100-4(9.81)(0.75)=70.57.
\]

\[
v_T\approx8.40\text{ m/s}.
\]

At the top:

\[
mg+N_T=\frac{mv_T^2}{R}.
\]

\[
N_T=0.8\left(\frac{70.57}{0.75}-9.81\right)
\approx67.4\text{ N}.
\]

The reaction is positive, so contact is maintained at the top.

## 10. Exam workflow

**Draw the radial direction → write Newton's second law at the critical position → identify the contact limit → use energy between positions → calculate reactions → verify the reaction is non-negative.**
