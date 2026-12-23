# Lesson 52 — Unit IV Full Mock Examination with Worked Solutions

<badge>50 marks · Suggested time: 90 minutes</badge>

> **Purpose:** A complete practice examination covering kinematics, particle kinetics, energy, impulse-momentum, impact and rigid-body kinetics. These are original practice questions, not official previous-year questions.

## Instructions

- Attempt all five questions.
- Each question carries 10 marks.
- Draw an FBD wherever forces are involved.
- State sign conventions and show intermediate steps.
- Use $g=9.81$ m/s² unless stated otherwise.
- Calculator use is assumed for numerical work.

---

## Question 1 — Projectile motion (10 marks)

A projectile is launched from level ground with speed 25 m/s at an angle $\theta$ such that $\sin\theta=0.6$ and $\cos\theta=0.8$. Neglect air resistance.

**(a)** Resolve the initial velocity into horizontal and vertical components. (2)

**(b)** Find the time to reach maximum height and the total time of flight. (3)

**(c)** Find maximum height and horizontal range. (3)

**(d)** State the velocity components at the highest point. (2)

### Worked solution

Initial components:

$$u_x=25(0.8)=20\text{ m/s}$$

$$u_y=25(0.6)=15\text{ m/s}$$

At maximum height, $v_y=0$:

$$0=15-9.81t_H$$

$$\boxed{t_H=1.529\text{ s}}$$

Total flight time:

$$\boxed{T=2t_H=3.058\text{ s}}$$

Maximum height:

$$H=\frac{u_y^2}{2g}=\frac{225}{19.62}$$

$$\boxed{H=11.47\text{ m}}$$

Range:

$$R=u_xT=20(3.058)$$

$$\boxed{R=61.16\text{ m}}$$

At the highest point:

$$\boxed{v_x=20\text{ m/s},\quad v_y=0}$$

Horizontal velocity is not zero because horizontal acceleration is zero.

---

## Question 2 — Connected bodies and friction (10 marks)

A 5 kg block A rests on a rough horizontal table and is connected by a light inextensible string over a smooth pulley to a hanging 3 kg block B. The coefficient of kinetic friction between A and the table is 0.2. Determine:

**(a)** The friction force on A. (2)

**(b)** The acceleration of the system. (4)

**(c)** The string tension. (4)

### Worked solution

Assume B moves down and A moves right. Friction on A acts left.

Normal reaction:

$$N=m_Ag=5(9.81)=49.05\text{ N}$$

Kinetic friction:

$$f_k=\mu_kN=0.2(49.05)=\boxed{9.81\text{ N}}$$

For A:

$$T-f_k=m_Aa$$

For B:

$$m_Bg-T=m_Ba$$

Add:

$$m_Bg-f_k=(m_A+m_B)a$$

$$a=\frac{3(9.81)-9.81}{5+3}$$

$$\boxed{a=2.4525\text{ m/s}^2}$$

Tension from block A:

$$T=m_Aa+f_k$$

$$T=5(2.4525)+9.81$$

$$\boxed{T=22.07\text{ N}}$$

The acceleration is positive, so the assumed direction is consistent.

---

## Question 3 — Fixed-axis rotation (10 marks)

A flywheel has mass moment of inertia $I_O=2$ kg·m² and starts from rest. A constant driving torque of 12 N·m acts while a constant resisting torque of 2 N·m acts in the opposite direction.

**(a)** Find the net torque and angular acceleration. (3)

**(b)** Find angular speed after 4 s. (3)

**(c)** Find angular displacement in 4 s. (2)

**(d)** Find the rotational kinetic energy after 4 s. (2)

### Worked solution

Net torque:

$$M_{net}=12-2=10\text{ N·m}$$

Equation of rotation:

$$M_{net}=I_O\alpha$$

$$\alpha=\frac{10}{2}=\boxed{5\text{ rad/s}^2}$$

Angular speed:

$$\omega=\omega_0+\alpha t=0+5(4)$$

$$\boxed{\omega=20\text{ rad/s}}$$

Angular displacement:

$$\theta=\omega_0t+\frac12\alpha t^2$$

$$\theta=\frac12(5)(4^2)=\boxed{40\text{ rad}}$$

Rotational kinetic energy:

$$T=\frac12I_O\omega^2=\frac12(2)(20)^2$$

$$\boxed{T=400\text{ J}}$$

---

## Question 4 — Impulse and direct central impact (10 marks)

A 2 kg body moves right at 8 m/s and strikes a stationary 3 kg body. The coefficient of restitution is 0.5. Assume external impulse is negligible during impact.

**(a)** Write the momentum equation. (2)

**(b)** Write the restitution equation. (2)

**(c)** Find the two velocities after impact. (4)

**(d)** Calculate the kinetic-energy loss. (2)

### Worked solution

Take right as positive.

Momentum conservation:

$$2(8)+3(0)=2v_1+3v_2$$

$$16=2v_1+3v_2\tag{1}$$

Restitution:

$$v_2-v_1=e(u_1-u_2)$$

$$v_2-v_1=0.5(8-0)=4$$

Therefore $v_2=v_1+4$. Substitute into (1):

$$16=2v_1+3(v_1+4)$$

$$5v_1=4\Rightarrow\boxed{v_1=0.8\text{ m/s}}$$

$$\boxed{v_2=4.8\text{ m/s}}$$

Reduced mass:

$$\mu=\frac{m_1m_2}{m_1+m_2}
=\frac{2(3)}{5}=1.2\text{ kg}$$

Kinetic-energy loss:

$$\Delta T_{loss}=\frac12\mu(1-e^2)(u_1-u_2)^2$$

$$=\frac12(1.2)(1-0.25)(8)^2$$

$$\boxed{\Delta T_{loss}=28.8\text{ J}}$$

---

## Question 5 — Rolling and rigid-body energy (10 marks)

A uniform solid cylinder starts from rest and rolls without slipping down a fixed incline through a vertical height of 2 m. Neglect energy losses.

**(a)** Write the total kinetic energy at the bottom. (2)

**(b)** Use energy conservation to find the speed of its centre. (4)

**(c)** Find its angular speed in terms of radius $R$. (2)

**(d)** Explain why the answer differs from a particle sliding without rotation. (2)

### Worked solution

For a solid cylinder:

$$I_G=\frac12mR^2$$

At the bottom, total kinetic energy is translational plus rotational:

$$T_2=\frac12mv^2+\frac12I_G\omega^2$$

Since rolling without slipping:

$$\omega=\frac{v}{R}$$

Therefore:

$$T_2=\frac12mv^2+\frac12\left(\frac12mR^2\right)\frac{v^2}{R^2}$$

$$T_2=\frac12mv^2+\frac14mv^2=\frac34mv^2$$

Energy conservation:

$$mgh=\frac34mv^2$$

Mass cancels:

$$v=\sqrt{\frac43gh}
=\sqrt{\frac43(9.81)(2)}$$

$$\boxed{v=5.12\text{ m/s}}$$

Angular speed:

$$\boxed{\omega=\frac{5.12}{R}\text{ rad/s}}$$

A sliding particle has only translational kinetic energy in this model. The cylinder shares its energy between translation and rotation, so its centre speed is lower for the same vertical drop.

---

## Answer summary

| Question | Final result |
|---|---|
| 1 | $T=3.058$ s, $H=11.47$ m, $R=61.16$ m |
| 2 | $f=9.81$ N, $a=2.4525$ m/s², $T=22.07$ N |
| 3 | $\alpha=5$ rad/s², $\omega=20$ rad/s, $\theta=40$ rad, $T=400$ J |
| 4 | $v_1=0.8$ m/s, $v_2=4.8$ m/s, energy loss = 28.8 J |
| 5 | $v_G=5.12$ m/s, $\omega=5.12/R$ rad/s |

## Self-evaluation guide

- **40–50:** Strong command. Rework any lost marks by explaining why each governing equation applies.
- **30–39:** Good foundation. Practise multi-step FBD and constraint problems.
- **20–29:** Revisit the relevant lesson before attempting another timed paper.
- **Below 20:** Rebuild the basics in kinematics, FBDs and sign conventions first.

## Unit IV completion

Lessons 29–52 now form a complete learning sequence covering particle and rigid-body kinematics, particle kinetics, D'Alembert's principle, work-energy, impulse-momentum, impact, rolling and rigid-body kinetics, followed by revision, formula sheet and mock examination.

---
**Unit IV complete.** Revisit Lessons 49–52 before the examination, then practise mixed questions without looking at the worked solutions.