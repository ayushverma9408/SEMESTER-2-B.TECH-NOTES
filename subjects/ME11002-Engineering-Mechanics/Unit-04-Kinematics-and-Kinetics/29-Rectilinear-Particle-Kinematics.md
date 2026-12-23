# Lesson 29 — Rectilinear Particle Kinematics

> **Goal:** Describe motion along a straight line using displacement, velocity and acceleration, including problems where acceleration depends on time, position or velocity.

## 1. What is kinematics?

Kinematics describes motion without asking what force caused it.

For motion along one straight axis, position is $x(t)$.

- Displacement: change in position, $\Delta x=x_2-x_1$.
- Velocity: rate of change of position.
- Acceleration: rate of change of velocity.

$$v=\frac{dx}{dt},\qquad a=\frac{dv}{dt}=\frac{d^2x}{dt^2}$$

Velocity and acceleration are signed quantities. A negative value means the vector points in the negative direction of the chosen axis.

**Speed** is the magnitude of velocity, so it is never negative.

## 2. Constant-acceleration equations

When acceleration $a$ is constant:

$$v=u+at$$

$$s=ut+\frac12at^2$$

$$v^2=u^2+2as$$

$$s=\frac{u+v}{2}t$$

Here:
- $u$ = initial velocity.
- $v$ = final velocity.
- $s$ = displacement during the interval.
- $t$ = elapsed time.
- $a$ = constant acceleration.

These equations do not apply unchanged when acceleration varies with time or position.

## 3. Worked example — braking with a sign convention

A vehicle travels at 25 m/s along the positive x-direction. It experiences a constant acceleration of $-5$ m/s². Find the time and displacement before it stops.

At stopping, $v=0$.

$$0=25-5t\Rightarrow t=5\text{ s}$$

Displacement:

$$s=ut+\frac12at^2$$

$$=25(5)+\frac12(-5)(5)^2$$

$$=125-62.5=\boxed{62.5\text{ m}}$$

The acceleration is negative because it acts opposite to the initial velocity. The displacement remains positive.

## 4. Variable acceleration: choose the useful differential relation

Start with:

$$v=\frac{dx}{dt},\qquad a=\frac{dv}{dt}$$

Depending on the given information, use:

### If acceleration is a function of time

$$a=f(t)\quad\Rightarrow\quad v=\int a(t)\,dt$$

Then integrate velocity to obtain position.

### If acceleration is a function of position

Use the chain rule:

$$a=\frac{dv}{dt}=\frac{dv}{dx}\frac{dx}{dt}
=v\frac{dv}{dx}$$

Thus:

$$v\,dv=a(x)\,dx$$

### If acceleration is a function of velocity

$$a=\frac{dv}{dt}\quad\Rightarrow\quad dt=\frac{dv}{a(v)}$$

Integrate to obtain elapsed time.

## 5. Worked example — acceleration depending on position

A particle starts from rest at $x=0$ and moves along a straight line with acceleration:

$$a=4x$$

where $a$ is in m/s² and $x$ is in metres. Find its speed at $x=3$ m.

Use $a=v\,dv/dx$:

$$v\frac{dv}{dx}=4x$$

Separate and integrate:

$$v\,dv=4x\,dx$$

$$\int_0^v v\,dv=\int_0^3 4x\,dx$$

$$\frac{v^2}{2}=2(3)^2=18$$

$$v^2=36\Rightarrow\boxed{v=6\text{ m/s}}$$

The negative square root is rejected because the particle is specified to move in the positive direction.

## 6. Worked example — acceleration depending on time

A particle has initial velocity 3 m/s and acceleration $a=6t$ m/s². Find its velocity and displacement after 2 s if $x(0)=0$.

Velocity:

$$v=3+\int_0^t6\tau\,d\tau=3+3t^2$$

At $t=2$ s:

$$\boxed{v=15\text{ m/s}}$$

Position:

$$x=\int_0^t(3+3\tau^2)\,d\tau=3t+t^3$$

At $t=2$ s:

$$\boxed{x=14\text{ m}}$$

The integration variable $\tau$ is a dummy variable; it avoids confusing the integration variable with the upper limit $t$.

## 7. Reading motion graphs

- Slope of a position-time graph gives velocity.
- Slope of a velocity-time graph gives acceleration.
- Signed area under a velocity-time graph gives displacement.
- Signed area under an acceleration-time graph gives change in velocity.

A velocity-time graph below the time axis contributes negative displacement.

## 8. Exam strategy

1. Choose the positive direction and state it.
2. Write known initial conditions.
3. Decide whether $a$ is constant or variable.
4. If variable, identify whether it is given as $a(t)$, $a(x)$ or $a(v)$.
5. Integrate with limits or use initial conditions to determine constants.
6. Check dimensions and signs.

## 9. Practice problems

### Problem A

A particle has initial velocity 8 m/s and constant acceleration 2 m/s². Find its velocity and displacement after 4 s.

**Solution:**

$$v=8+2(4)=\boxed{16\text{ m/s}}$$

$$s=8(4)+\frac12(2)(4)^2=\boxed{48\text{ m}}$$

### Problem B

A particle starts from rest with $a=10-2t$ m/s². Find its velocity at $t=3$ s.

**Solution:**

$$v=\int_0^3(10-2t)\,dt=[10t-t^2]_0^3$$

$$\boxed{v=21\text{ m/s}}$$

### Problem C

A particle has $a=-3v$, with initial velocity $v(0)=12$ m/s. Is its speed increasing or decreasing initially?

**Answer:** Since acceleration is opposite to the positive velocity, its speed is decreasing.

## 10. Common mistakes

- Treating negative acceleration as automatically meaning slowing down. It depends on the velocity direction.
- Using constant-acceleration equations when $a$ varies.
- Confusing distance travelled with signed displacement.
- Forgetting initial conditions after integration.

---
**Next:** Describe motion in a plane using Cartesian coordinates.
