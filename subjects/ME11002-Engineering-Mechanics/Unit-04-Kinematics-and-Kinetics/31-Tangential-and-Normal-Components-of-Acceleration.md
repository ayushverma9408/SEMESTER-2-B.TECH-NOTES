# Lesson 31 — Tangential and Normal Components of Acceleration

> **Goal:** Understand why acceleration can change speed, direction, or both, and solve curved-path problems using tangential-normal coordinates.

## 1. Why use tangential-normal coordinates?

Cartesian coordinates describe motion along fixed x- and y-axes. For a particle following a known curved path, it is often more natural to use:
- Tangential direction $t$: tangent to the path, in the direction of motion.
- Normal direction $n$: perpendicular to the path, pointing toward the centre of curvature.

Velocity is always tangent to the path:

$$\mathbf v=v\mathbf e_t$$

Acceleration has two components:

$$\boxed{\mathbf a=a_t\mathbf e_t+a_n\mathbf e_n}$$

where:

$$\boxed{a_t=\frac{dv}{dt}}$$

$$\boxed{a_n=\frac{v^2}{\rho}}$$

Here $\rho$ is the radius of curvature at the particle's current location.

## 2. Physical meaning

- Tangential acceleration changes the magnitude of velocity (speed).
- Normal acceleration changes the direction of velocity.
- Both may be present simultaneously.

The magnitude is:

$$a=\sqrt{a_t^2+a_n^2}$$

For constant speed along a curved path, $a_t=0$ but $a_n$ is generally non-zero.

For straight-line motion, curvature is zero and the normal component is zero.

## 3. Circular motion

For a circular path of radius $r$:

$$a_n=\frac{v^2}{r}=\omega^2r$$

where $\omega$ is angular speed.

If angular acceleration is $\alpha$:

$$a_t=r\alpha$$

The total acceleration magnitude is:

$$a=\sqrt{(r\alpha)^2+(\omega^2r)^2}$$

## 4. Worked example — car on a curved road

A car travels around a curve of radius 80 m at 20 m/s. Its speed is increasing at 1.5 m/s². Find the tangential, normal and total acceleration.

Tangential:

$$a_t=1.5\text{ m/s}^2$$

Normal:

$$a_n=\frac{20^2}{80}=5\text{ m/s}^2$$

Total:

$$a=\sqrt{1.5^2+5^2}
=\sqrt{27.25}$$

$$\boxed{a=5.22\text{ m/s}^2}$$

The normal component points toward the centre of curvature, while the tangential component points forward because the car is speeding up.

## 5. Worked example — speed changes along a circular track

A particle moves on a circle of radius 5 m. At an instant its speed is 10 m/s and its tangential acceleration is $-2$ m/s². Find the magnitude of its acceleration.

$$a_n=\frac{10^2}{5}=20\text{ m/s}^2$$

$$a_t=-2\text{ m/s}^2$$

The negative tangential sign indicates that the particle is slowing down.

$$a=\sqrt{(-2)^2+20^2}$$

$$\boxed{a=\sqrt{404}=20.10\text{ m/s}^2}$$

## 6. Curvature and radius of curvature

For a path described by $y=y(x)$, the radius of curvature is:

$$\rho=\frac{[1+(dy/dx)^2]^{3/2}}{|d^2y/dx^2|}$$

This formula applies where the curve is sufficiently smooth and the derivatives exist. A straight line has zero curvature and an infinite radius of curvature.

### Worked mini-example

For $y=x^2$, find the radius of curvature at $x=0$.

$$\frac{dy}{dx}=2x,\qquad \frac{d^2y}{dx^2}=2$$

At $x=0$:

$$\rho=\frac{[1+0^2]^{3/2}}{2}
=\boxed{0.5\text{ m}}$$

This assumes x and y are measured in metres.

## 7. Comparing Cartesian and tangential-normal descriptions

| Cartesian | Tangential-normal |
|---|---|
| Fixed x and y axes | Axes move with the particle |
| $a_x=\ddot x,\ a_y=\ddot y$ | $a_t=\dot v,\ a_n=v^2/\rho$ |
| Useful when x(t), y(t) are known | Useful when path curvature and speed are known |
| Components can point in any fixed-axis direction | Normal component points toward centre of curvature |

Both describe the same physical acceleration vector.

## 8. Practice problems

### Problem A

A cyclist travels at 12 m/s around a circular track of radius 24 m at constant speed. Find the acceleration.

**Solution:**

$$a_t=0,\qquad a_n=\frac{12^2}{24}=\boxed{6\text{ m/s}^2}$$

### Problem B

A particle has $v=15$ m/s, $\rho=30$ m and $a_t=4$ m/s². Find total acceleration.

$$a_n=\frac{225}{30}=7.5\text{ m/s}^2$$

$$a=\sqrt{4^2+7.5^2}=\boxed{8.5\text{ m/s}^2}$$

### Problem C

A particle moves at constant speed on a curved path. Is its acceleration zero?

**Answer:** No. Its tangential component is zero, but its normal component is generally non-zero.

## 9. Exam traps

- Using $v/\rho$ instead of $v^2/\rho$.
- Forgetting that normal acceleration points toward the centre of curvature.
- Treating constant speed as zero acceleration.
- Adding tangential and normal magnitudes directly instead of using perpendicular components.
- Giving a negative total acceleration magnitude.

---
**Next:** Apply displacement constraints to connected particles and pulley systems.
