# Lesson 47 — Rigid-Body Work-Energy and Impulse-Momentum

> **Goal:** Use energy and angular impulse-momentum methods when forces and torques act on rotating or rolling bodies.

## 1. Kinetic energy of a rigid body in plane motion

The total kinetic energy is the sum of translational energy of the mass centre and rotational energy about the mass centre:

$$\boxed{T=\frac12mv_G^2+\frac12I_G\omega^2}$$

For pure rotation about a fixed axis O:

$$T=\frac12I_O\omega^2$$

For rolling without slipping, both terms are present. Do not count only the translational energy.

## 2. Work done by a force and a couple

For a force acting at a point:

$$U_F=\int\mathbf F\cdot d\mathbf r$$

For a constant couple or torque during angular displacement:

$$\boxed{U_M=M\Delta\theta}$$

For a variable torque:

$$U_M=\int_{\theta_1}^{\theta_2}M(\theta)\,d\theta$$

The work-energy equation is:

$$\boxed{T_1+\sum U_{1\to2}=T_2}$$

Ideal static friction at a stationary no-slip contact does no work at the contact point because that point has zero displacement relative to the fixed surface. This statement does not apply automatically to sliding friction.

## 3. Worked example — flywheel accelerated by a torque

A flywheel has moment of inertia $0.8\text{ kg·m}^2$ and initial angular speed 10 rad/s. A constant net torque of 4 N·m acts through 5 rad in the direction of rotation. Find its final angular speed.

Initial kinetic energy:

$$T_1=\frac12I\omega_1^2
=\frac12(0.8)(10)^2=40\text{ J}$$

Work of torque:

$$U=M\Delta\theta=4(5)=20\text{ J}$$

Work-energy:

$$40+20=\frac12(0.8)\omega_2^2$$

$$60=0.4\omega_2^2$$

$$\boxed{\omega_2=\sqrt{150}=12.25\text{ rad/s}}$$

## 4. Work-energy for a rolling body

For a body rolling without slipping:

$$T=\frac12mv_G^2+\frac12I_G\omega^2$$

Using $v_G=R\omega$:

$$T=\frac12\left(m+\frac{I_G}{R^2}\right)v_G^2$$

This equivalent expression is useful when the unknown is the centre speed.

### Worked example — solid cylinder rolling down a height

A solid cylinder starts from rest and rolls without slipping through a vertical drop of 1.5 m. Find its speed at the lower point. Assume no energy loss.

Loss in gravitational potential energy becomes translational plus rotational kinetic energy:

$$mgh=\frac12mv^2+\frac12I_G\omega^2$$

For a solid cylinder, $I_G=\frac12mR^2$ and $\omega=v/R$:

$$mgh=\frac12mv^2+\frac14mv^2=\frac34mv^2$$

Therefore:

$$v^2=\frac43gh$$

$$v=\sqrt{\frac43(9.81)(1.5)}$$

$$\boxed{v=4.43\text{ m/s}}$$

Notice that using $mgh=\frac12mv^2$ would incorrectly ignore rotational kinetic energy.

## 5. Angular impulse-momentum

For rotation about a fixed axis O:

$$\boxed{I_O\omega_1+\int_{t_1}^{t_2}\sum M_O\,dt=I_O\omega_2}$$

For constant net torque:

$$I_O(\omega_2-\omega_1)=M\Delta t$$

For general plane motion, angular momentum about G is $H_G=I_G\omega$, and the moment-impulse equation about G is:

$$I_G\omega_1+\int_{t_1}^{t_2}\sum M_G\,dt=I_G\omega_2$$

Use a consistent positive rotational direction.

## 6. Worked example — angular impulse

A rotor has $I_O=2\text{ kg·m}^2$ and initial angular speed 3 rad/s counterclockwise. A constant net torque of 10 N·m clockwise acts for 0.4 s. Find final angular velocity.

Take counterclockwise positive. Then torque is -10 N·m:

$$2(3)+(-10)(0.4)=2\omega_2$$

$$6-4=2\omega_2$$

$$\boxed{\omega_2=1\text{ rad/s counterclockwise}}$$

## 7. Choosing between methods

| Situation | Usually convenient |
|---|---|
| Need speed after moving through a known displacement | Work-energy |
| Need angular speed change over a short time | Angular impulse-momentum |
| Need acceleration and contact forces | Equations of motion |
| Force or torque varies with position/angle | Integrate work |
| Torque varies with time | Integrate angular impulse |

Energy often removes unknown support reactions; impulse-momentum often avoids needing the detailed acceleration history.

## 8. Common mistakes

- Omitting rotational kinetic energy.
- Using $I_G$ when the axis is actually a fixed axis O.
- Confusing work by a torque with torque itself.
- Using degrees in an integral without consistent angular units; radians are standard.
- Assuming mechanical energy is conserved when friction or other dissipative work is present.

## 9. Practice problems

**A.** A rotor with $I=0.5$ kg·m² speeds up from 4 to 8 rad/s. Find its kinetic-energy increase.

$$\Delta T=\frac12(0.5)(8^2-4^2)=\boxed{12\text{ J}}$$

**B.** A constant torque of 6 N·m acts through 3 rad. Find its work.

$$U=6(3)=\boxed{18\text{ J}}$$

**C.** A rotor with $I=1.5$ kg·m² receives angular impulse 9 N·m·s. Find its angular-speed change.

$$\Delta\omega=\frac{9}{1.5}=\boxed{6\text{ rad/s}}$$

---
**Next:** Lesson 48 integrates rigid-body kinetics, rolling, force equations and energy into challenging exam-style problems.