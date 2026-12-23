# Lesson 30 — Curvilinear Motion in Cartesian Coordinates

> **Goal:** Resolve the position, velocity and acceleration of a particle moving along a curved path into perpendicular x- and y-components.

## 1. Position vector in a plane

For a particle at coordinates $(x,y)$:

$$\mathbf r=x\mathbf i+y\mathbf j$$

Here $\mathbf i$ and $\mathbf j$ are unit vectors along the positive x- and y-axes.

Differentiate with respect to time:

$$\mathbf v=\frac{d\mathbf r}{dt}
=\dot x\mathbf i+\dot y\mathbf j$$

$$\mathbf a=\frac{d\mathbf v}{dt}
=\ddot x\mathbf i+\ddot y\mathbf j$$

Therefore:

$$v_x=\dot x,\quad v_y=\dot y$$

$$a_x=\ddot x,\quad a_y=\ddot y$$

The speed is the magnitude of velocity:

$$v=\sqrt{v_x^2+v_y^2}$$

The acceleration magnitude is:

$$a=\sqrt{a_x^2+a_y^2}$$

## 2. Direction of velocity

The direction angle $\theta$ measured from the positive x-axis is:

$$\tan\theta=\frac{v_y}{v_x}$$

Use the signs of both components to identify the correct quadrant. A calculator's inverse tangent alone may not identify the quadrant.

## 3. Projectile motion as a special case

If air resistance is neglected and gravity is the only acceleration:

$$a_x=0,\qquad a_y=-g$$

For launch speed $u$ at angle $\alpha$ above the horizontal:

$$x=u\cos\alpha\,t$$

$$y=u\sin\alpha\,t-\frac12gt^2$$

Velocity components:

$$v_x=u\cos\alpha,\qquad
v_y=u\sin\alpha-gt$$

These relations assume a flat reference plane and constant gravitational acceleration.

## 4. Worked example — projectile launched from ground level

A projectile is launched at 20 m/s at $30^\circ$ above the horizontal. Neglect air resistance. Take $g=9.81$ m/s². Find:
1. Time to reach the highest point.
2. Maximum height.
3. Horizontal range, assuming it lands at launch height.

Initial components:

$$u_x=20\cos30^\circ=17.321\text{ m/s}$$

$$u_y=20\sin30^\circ=10\text{ m/s}$$

At the highest point, $v_y=0$:

$$0=10-9.81t$$

$$\boxed{t_{\text{top}}=1.019\text{ s}}$$

Maximum height:

$$H=\frac{u_y^2}{2g}
=\frac{100}{19.62}$$

$$\boxed{H=5.097\text{ m}}$$

Total flight time:

$$T=\frac{2u_y}{g}=\frac{20}{9.81}=2.039\text{ s}$$

Range:

$$R=u_xT=17.321(2.039)$$

$$\boxed{R\approx35.32\text{ m}}$$

## 5. Worked example — position specified as a function of time

A particle moves with:

$$x=2t^2+1,\qquad y=3t-0.5t^2$$

where distances are in metres and time is in seconds. Find its velocity and acceleration at $t=2$ s.

Differentiate:

$$v_x=\frac{dx}{dt}=4t,\qquad
v_y=\frac{dy}{dt}=3-t$$

At $t=2$ s:

$$\mathbf v=8\mathbf i+1\mathbf j\text{ m/s}$$

Speed:

$$v=\sqrt{8^2+1^2}=\boxed{\sqrt{65}=8.062\text{ m/s}}$$

Acceleration:

$$a_x=4,\qquad a_y=-1$$

$$\boxed{\mathbf a=4\mathbf i-\mathbf j\text{ m/s}^2}$$

Its magnitude is:

$$a=\sqrt{4^2+(-1)^2}=\boxed{\sqrt{17}=4.123\text{ m/s}^2}$$

## 6. Worked example — finding the acceleration vector

At an instant, a particle has velocity components $v_x=6$ m/s and $v_y=8$ m/s. Its acceleration components are $a_x=-2$ m/s² and $a_y=1.5$ m/s². Find the speed and the rate of change of speed at that instant.

Speed:

$$v=\sqrt{6^2+8^2}=10\text{ m/s}$$

The rate of change of speed is the component of acceleration along velocity:

$$\dot v=\frac{\mathbf v\cdot\mathbf a}{v}$$

$$=\frac{6(-2)+8(1.5)}{10}$$

$$=\frac{-12+12}{10}=\boxed{0\text{ m/s}^2}$$

The acceleration is non-zero, but it is perpendicular to the instantaneous velocity. It changes direction, not speed, at that instant.

## 7. Relative motion in Cartesian coordinates

For particles A and B:

$$\mathbf r_{B/A}=\mathbf r_B-\mathbf r_A$$

$$\mathbf v_{B/A}=\mathbf v_B-\mathbf v_A$$

$$\mathbf a_{B/A}=\mathbf a_B-\mathbf a_A$$

These are vector differences. Subtract x-components and y-components separately.

## 8. Practice problems

### Problem A

A particle has $\mathbf v=3\mathbf i+4\mathbf j$ m/s. Find its speed.

**Answer:** $\sqrt{3^2+4^2}=\boxed{5\text{ m/s}}$.

### Problem B

A projectile is fired vertically upward at 19.62 m/s. Find the time to its highest point.

**Answer:** $t=u/g=19.62/9.81=\boxed{2\text{ s}}$.

### Problem C

Particle A has velocity $(4,2)$ m/s and particle B has velocity $(1,7)$ m/s. Find the velocity of B relative to A.

**Answer:**

$$\mathbf v_{B/A}=(1-4)\mathbf i+(7-2)\mathbf j$$

$$\boxed{\mathbf v_{B/A}=-3\mathbf i+5\mathbf j\text{ m/s}}$$

## 9. Common mistakes

- Adding component magnitudes instead of using vector magnitudes.
- Forgetting that gravity acts in the negative y-direction when y is upward.
- Assuming horizontal velocity changes in ideal projectile motion.
- Subtracting relative-motion components in the wrong order.
- Confusing acceleration magnitude with rate of change of speed.

---
**Next:** Resolve curved motion into tangential and normal components.
