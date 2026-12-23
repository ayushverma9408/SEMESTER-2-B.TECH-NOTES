# Lesson 34 — Fixed-Axis Rotation and Angular Kinematics

> **Goal:** Solve fixed-axis rotation problems by selecting the correct angular equation and connecting angular motion to the motion of individual points.

## 1. Sign convention first

Choose a positive rotation direction before writing equations. A common convention is counterclockwise positive and clockwise negative. Keep that convention throughout the solution.

Angular displacement is measured in radians. Angular velocity and acceleration are signed:

$$\\omega=\\frac{d\\theta}{dt},\\qquad \\alpha=\\frac{d\\omega}{dt}$$

## 2. Constant angular acceleration

When $\\alpha$ is constant, the rotational equations mirror constant-acceleration translation:

$$\\omega=\\omega_0+\\alpha t$$

$$\\Delta\\theta=\\omega_0t+\\frac12\\alpha t^2$$

$$\\omega^2=\\omega_0^2+2\\alpha\\Delta\\theta$$

$$\\Delta\\theta=\\frac{\\omega_0+\\omega}{2}t$$

Use the equation that contains the known quantities and the required unknown. Do not use constant-acceleration equations if $\\alpha$ varies.

## 3. Variable angular acceleration

If angular acceleration is given as a function of time:

$$\\alpha(t)=\\frac{d\\omega}{dt}$$

Integrate to obtain angular velocity, then integrate again for angular position.

If $\\alpha$ is given as a function of angular position, use the chain rule:

$$\\alpha=\\frac{d\\omega}{dt}
=\\frac{d\\omega}{d\\theta}\\frac{d\\theta}{dt}
=\\omega\\frac{d\\omega}{d\\theta}$$

Therefore:

$$\\omega\\,d\\omega=\\alpha(\\theta)\\,d\\theta$$

## 4. Linear acceleration of a point

For a point at radius $r$ from the fixed axis:

$$v=r\\omega$$

$$a_t=r\\alpha,\\qquad a_n=r\\omega^2$$

The total acceleration magnitude is:

$$a=\\sqrt{a_t^2+a_n^2}$$

The tangential and normal components are perpendicular.

## 5. Worked example — braking wheel

A wheel rotating at 30 rad/s is brought to rest uniformly in 10 s. Find angular acceleration, angular displacement during stopping and the number of revolutions.

Take the initial rotation direction as positive.

**Angular acceleration**

$$\\alpha=\\frac{0-30}{10}=-3\\text{ rad/s}^2$$

**Angular displacement**

$$\\Delta\\theta=30(10)+\\frac12(-3)(10^2)=150\\text{ rad}$$

**Revolutions**

One revolution is $2\\pi$ radians:

$$N=\\frac{150}{2\\pi}=23.87\\text{ revolutions (approximately)}$$

The negative angular acceleration means braking; the positive displacement means the wheel continued rotating in its original direction while slowing.

## 6. Worked example — acceleration depends on angle

A rotor has angular acceleration $\\alpha=4\\theta$ rad/s², where $\\theta$ is in radians. At $\\theta=0$, its angular speed is 2 rad/s. Find angular speed at $\\theta=3$ rad.

Use:

$$\\omega\\,d\\omega=4\\theta\\,d\\theta$$

Integrate from the initial state to the final state:

$$\\int_2^\\omega u\\,du=\\int_0^3 4\\theta\\,d\\theta$$

$$\\frac12(\\omega^2-4)=2(9)=18$$

$$\\omega^2=40$$

$$\\boxed{\\omega=6.325\\text{ rad/s}}$$

Take the positive root because the rotor is stated to continue in the positive direction.

## 7. Power and work in rotation (useful connection)

For a constant torque $M$ acting through angular displacement $\\Delta\\theta$:

$$U=M\\Delta\\theta$$

Instantaneous rotational power is:

$$P=M\\omega$$

Here $M$ is torque in N·m and $P$ is power in watts. These relations become important in the work-energy treatment of rotating bodies.

## 8. A reliable exam workflow

1. Draw the rotation axis and mark positive direction.
2. Convert rpm to rad/s if needed: $\\omega=2\\pi n/60$ for $n$ rpm.
3. Identify whether angular acceleration is constant.
4. Select a time-based or angle-based equation.
5. Find angular motion before calculating point motion.
6. Resolve point acceleration into tangential and normal components.
7. Check signs and units.

## 9. Practice problems

**A.** A shaft speeds up from 600 rpm to 1200 rpm in 5 s uniformly. Find $\\alpha$.

Convert: $\\omega_0=600(2\\pi/60)=20\\pi$ rad/s and $\\omega=40\\pi$ rad/s.

$$\\alpha=\\frac{40\\pi-20\\pi}{5}=4\\pi=12.57\\text{ rad/s}^2$$

**B.** A wheel has $\\omega=10$ rad/s and $\\alpha=-2$ rad/s². At radius 0.4 m, find $a_t$, $a_n$ and total acceleration magnitude.

$$a_t=0.4(-2)=-0.8\\text{ m/s}^2$$

Tangential magnitude is 0.8 m/s².

$$a_n=0.4(10^2)=40\\text{ m/s}^2$$

$$a=\\sqrt{0.8^2+40^2}=40.01\\text{ m/s}^2$$

**C.** Why is $\\alpha=\\omega\\,d\\omega/d\\theta$ useful?

**Answer:** It eliminates time when angular acceleration is specified as a function of angular position.

---
**Next:** Lesson 35 uses relative velocity to analyse links, rods and rolling bodies.