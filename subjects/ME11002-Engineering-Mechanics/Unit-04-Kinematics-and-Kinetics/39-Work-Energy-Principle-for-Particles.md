# Lesson 39 — Work-Energy Principle for Particles

> **Goal:** Solve particle-motion problems by relating the work done by forces to the change in kinetic energy.

## 1. Why use work and energy?

Newton's second law tracks acceleration at each instant. In some problems, the force varies with position or the distance is known more directly than time. The work-energy method can avoid solving for acceleration as a function of time.

The work-energy principle is:

$$\boxed{T_1+U_{1\to2}=T_2}$$

- $T_1$: initial kinetic energy.
- $T_2$: final kinetic energy.
- $U_{1\to2}$: total work done by all forces during the motion.

For a particle of mass $m$ and speed $v$:

$$T=\frac12mv^2$$

## 2. Work done by a force

For a constant force $\mathbf F$ and displacement $\mathbf s$:

$$U=\mathbf F\cdot\mathbf s=Fs\cos\phi$$

where $\phi$ is the angle between force and displacement.

- Same direction: positive work.
- Opposite direction: negative work.
- Perpendicular: zero work.

For a force that varies along a path:

$$U=\int_1^2\mathbf F\cdot d\mathbf r$$

## 3. Work by common forces

**Weight:** For vertical displacement $y_1$ to $y_2$, with upward coordinate positive:

$$U_W=mg(y_1-y_2)$$

**Kinetic friction:** If its magnitude is constant and it opposes sliding over distance $s$:

$$U_f=-f_ks$$

**Linear spring:** For spring deformation changing from $x_1$ to $x_2$:

$$U_s=\frac12kx_1^2-\frac12kx_2^2$$

The spring's work is positive when it releases stored energy and negative when it is further compressed or stretched.

## 4. Worked example — block pulled with friction

A 20 kg block starts from rest and is pulled horizontally by a constant 100 N force over 10 m. The coefficient of kinetic friction is 0.25. Find its final speed. Take $g=9.81$ m/s².

Normal reaction:

$$N=mg=20(9.81)=196.2\text{ N}$$

Friction:

$$f_k=\mu_kN=0.25(196.2)=49.05\text{ N}$$

Work by the pull:

$$U_P=100(10)=1000\text{ J}$$

Work by friction:

$$U_f=-49.05(10)=-490.5\text{ J}$$

Weight and normal reaction do zero work because displacement is horizontal.

Apply work-energy:

$$0+(1000-490.5)=\frac12(20)v^2$$

$$v=\sqrt{\frac{1019}{20}}$$

$$\boxed{v=7.14\text{ m/s (approximately)}}$$

## 5. Work-energy on an incline

A 4 kg block moves 3 m down a smooth 30° incline from rest. Find its speed at the end.

The normal reaction is perpendicular to displacement and does zero work. Weight's component along the plane is $mg\sin30^\circ$.

$$U_W=mg(s\sin30^\circ)$$

$$=4(9.81)(3)(0.5)=58.86\text{ J}$$

Then:

$$58.86=\frac12(4)v^2$$

$$\boxed{v=5.42\text{ m/s}}$$

## 6. Force-position graphs

If a one-dimensional force varies with position, work is the signed area under the $F_x$ versus $x$ graph:

$$U=\int_{x_1}^{x_2}F_x(x)\,dx$$

Area above the axis contributes positive work; area below contributes negative work.

**Example:** A force increases linearly from 0 to 20 N over 3 m. Its work is the triangular area:

$$U=\frac12(3)(20)=30\text{ J}$$

## 7. When does work-energy not directly give time?

The work-energy equation relates speeds and positions. It does not usually give elapsed time by itself. If time is required, combine energy results with a kinematic relation or return to Newton's second law.

## 8. Common exam traps

- Forgetting negative work by friction.
- Including normal reaction as work when displacement is along a surface.
- Using the full weight $mg$ as the force along an incline instead of $mg\sin\theta$.
- Using spring force as constant; spring work depends on deformation.
- Confusing work (joules) with power (watts).

## 9. Practice

**A.** A 2 kg particle speeds up from 3 m/s to 7 m/s. Find net work.

$$U=\frac12(2)(7^2-3^2)=40\text{ J}$$

**B.** A 10 N force acts opposite to a displacement of 4 m. Find its work.

$$U=-10(4)=-40\text{ J}$$

**C.** A 3 kg body falls 2 m from rest, neglecting air resistance. Find its speed just before the end.

$$mgh=\frac12mv^2\Rightarrow v=\sqrt{2(9.81)(2)}=6.26\text{ m/s}$$

---
**Next:** Lesson 40 combines work, power, efficiency and spring energy in multi-stage problems.