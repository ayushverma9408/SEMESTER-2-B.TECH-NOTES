# Lesson 40 — Power, Efficiency and Spring Work-Energy

> **Goal:** Handle problems involving the rate of doing work, mechanical efficiency, and energy stored or released by springs.

## 1. What is power?

Work measures energy transfer. Power measures how quickly that work is done.

Average power:

$$P_{avg}=\frac{U}{\Delta t}$$

Instantaneous power:

$$P=\frac{dU}{dt}=\mathbf F\cdot\mathbf v$$

For a force of magnitude $F$ acting at angle $\phi$ to velocity:

$$P=Fv\cos\phi$$

The SI unit is the watt (W), where 1 W = 1 J/s.

## 2. Rotational power connection

For a torque $M$ acting on a body rotating at angular velocity $\omega$:

$$P=M\omega$$

This is the rotational counterpart of $P=Fv$ when force and velocity are aligned.

## 3. Mechanical efficiency

Efficiency compares useful output energy or power with input energy or power:

$$\eta=\frac{\text{useful output}}{\text{input}}$$

As a percentage:

$$\eta(\%)=100\frac{P_{out}}{P_{in}}$$

For a real machine, useful output cannot exceed input over the same interval, so efficiency is at most 100%.

## 4. Worked example — power required to pull a body

A vehicle is pulled by a force of 500 N. Its velocity is 4 m/s, and the force makes an angle of 30° with the direction of motion. Find instantaneous power delivered by the force.

$$P=Fv\cos\phi$$

$$P=500(4)\cos30^\circ$$

$$\boxed{P=1732\text{ W}=1.732\text{ kW}}$$

Only the component of force along the velocity contributes to power.

## 5. Worked example — efficiency

A motor receives 5 kW of input power and delivers 4 kW of useful mechanical output. Find efficiency and power loss.

$$\eta=\frac{4}{5}=0.8=80\%$$

$$P_{loss}=5-4=1\text{ kW}$$

## 6. Spring force and stored energy

For a linear spring:

$$F_s=-kx$$

- $k$: spring stiffness in N/m.
- $x$: extension or compression measured from natural length.
- The minus sign indicates that the spring force acts toward the natural length.

The elastic potential energy stored is:

$$V_s=\frac12kx^2$$

The work done by the spring as deformation changes from $x_1$ to $x_2$ is:

$$U_s=\frac12kx_1^2-\frac12kx_2^2$$

The spring force is not constant, so do not calculate spring work as a single force multiplied by the full displacement.

## 7. Worked example — spring compression by a moving block

A 5 kg block moves at 3 m/s on a smooth horizontal surface and compresses an initially uncompressed spring of stiffness 400 N/m. Find maximum compression.

At maximum compression, the block's instantaneous speed is zero. With no friction, kinetic energy becomes spring potential energy:

$$\frac12mv^2=\frac12kx^2$$

$$\frac12(5)(3^2)=\frac12(400)x^2$$

$$22.5=200x^2$$

$$x=\sqrt{\frac{22.5}{200}}$$

$$\boxed{x=0.335\text{ m (approximately)}}$$

## 8. Spring plus friction — an important extension

If the block slides on a rough horizontal surface while compressing the spring, friction also removes mechanical energy.

For initial speed $v_1$, compression distance $x$, constant kinetic friction $f_k$, and final speed zero:

$$\frac12mv_1^2=f_kx+\frac12kx^2$$

This is a quadratic equation in $x$. The physically meaningful solution must have $x\geq0$.

**Illustration:** Let $m=2$ kg, $v_1=4$ m/s, $k=200$ N/m and $f_k=10$ N.

$$16=10x+100x^2$$

$$100x^2+10x-16=0$$

$$x=\frac{-10+\sqrt{10^2+4(100)(16)}}{200}$$

$$\boxed{x=0.35\text{ m}}$$

The negative root is rejected because compression distance cannot be negative in this setup.

## 9. Choosing between force, energy and power methods

| Given information | Useful approach |
|---|---|
| Forces and instantaneous acceleration | Newton's second law |
| Initial/final speeds and displacement | Work-energy |
| Rate of work or force and velocity | Power |
| Spring deformation and speed | Work-energy with spring potential |
| Useful output and input rates | Efficiency |

## 10. Practice problems

**A.** A 200 N force moves a body at 5 m/s in the same direction. Find power.

$$P=200(5)=1000\text{ W}$$

**B.** A machine has 75% efficiency and input power 2 kW. Find useful output power.

$$P_{out}=0.75(2)=1.5\text{ kW}$$

**C.** A spring of stiffness 500 N/m is compressed by 0.08 m. Find stored energy.

$$V_s=\frac12(500)(0.08)^2=1.6\text{ J}$$

**D.** Why is maximum spring compression not generally found by setting spring force equal to the initial impact force?

**Answer:** The spring force varies with compression. The maximum-compression state is found from the energy balance (and any losses), not by equating a variable spring force to an initial force without a separate equilibrium condition.

---
**Unit IV progress:** Lessons 37–40 cover Newton's second law, D'Alembert's principle, particle work-energy, power, efficiency and spring energy.