# Lesson 49 — Unit IV Advanced Numerical Problem Set

> **Purpose:** Practise selecting the right model and combining equations. These are original problems, not copied textbook questions.

## Problem 1 — Variable acceleration

A particle moves in a straight line with acceleration $a(t)=6t-4$ m/s². At $t=0$, its velocity is 2 m/s and position is zero. Find velocity and displacement at $t=2$ s.

Since $a=dv/dt$:

$$v=\int(6t-4)\,dt=3t^2-4t+C$$

At $t=0$, $v=2$, so $C=2$.

$$v(t)=3t^2-4t+2$$

At 2 s:

$$\boxed{v(2)=6\text{ m/s}}$$

Since $v=ds/dt$:

$$s=\int(3t^2-4t+2)\,dt=t^3-2t^2+2t+C_2$$

Using $s(0)=0$ gives $C_2=0$:

$$\boxed{s(2)=4\text{ m}}$$

**Reasoning check:** Acceleration is negative initially, but velocity remains positive. Negative acceleration does not automatically mean motion is to the left.

## Problem 2 — Projectile motion from component equations

A projectile is launched from level ground at 25 m/s at an angle whose sine is 0.6 and cosine is 0.8. Neglect air resistance. Find flight time, maximum height and horizontal range. Use $g=9.81$ m/s².

Initial components:

$$u_x=25(0.8)=20\text{ m/s}$$

$$u_y=25(0.6)=15\text{ m/s}$$

At the highest point, vertical velocity is zero:

$$0=u_y-gt_H\Rightarrow t_H=\frac{15}{9.81}=1.529\text{ s}$$

Total flight time for equal launch and landing levels:

$$T=2t_H=\boxed{3.058\text{ s}}$$

Maximum height:

$$H=\frac{u_y^2}{2g}=\frac{225}{19.62}
=\boxed{11.47\text{ m}}$$

Range:

$$R=u_xT=20(3.058)=\boxed{61.16\text{ m}}$$

## Problem 3 — Connected bodies with table friction

A 4 kg block A rests on a rough horizontal table and is connected over a light, smooth pulley to a hanging 3 kg block B. The coefficient of kinetic friction under A is 0.2. Find acceleration and string tension. Use $g=9.81$ m/s².

Assume B moves down and A moves right. Friction on A acts left:

$$f_k=\mu_km_Ag=0.2(4)(9.81)=7.848\text{ N}$$

For A:

$$T-f_k=m_Aa$$

For B:

$$m_Bg-T=m_Ba$$

Add the equations:

$$m_Bg-f_k=(m_A+m_B)a$$

$$a=\frac{3(9.81)-7.848}{7}$$

$$\boxed{a=3.083\text{ m/s}^2}$$

Then:

$$T=m_Aa+f_k=4(3.083)+7.848$$

$$\boxed{T=20.18\text{ N}}$$

The assumed direction is consistent because the calculated acceleration is positive.

## Problem 4 — Solid cylinder rolling down an incline

A uniform solid cylinder rolls without slipping down a 25° incline. Find its acceleration and the minimum coefficient of static friction needed. Use $g=9.81$ m/s².

For a solid cylinder, $I_G=\frac12mR^2$. From translation, rotation and $a=R\alpha$:

$$a=\frac{g\sin\theta}{1+I_G/(mR^2)}
=\frac23g\sin25^\circ$$

$$\boxed{a=2.77\text{ m/s}^2}$$

Friction magnitude:

$$f=\frac{I_G}{R^2}a=\frac12ma$$

Normal reaction:

$$N=mg\cos25^\circ$$

Thus:

$$\mu_{s,min}=\frac{f}{N}
=\frac{a}{2g\cos25^\circ}$$

$$\boxed{\mu_{s,min}=0.156}$$

This is the limiting value. For rolling without slipping, the available coefficient must be at least this large.

## Problem 5 — Angular motion under constant torque

A rotor has moment of inertia 1.5 kg·m². It starts from rest. A constant driving torque of 12 N·m and a constant resisting torque of 3 N·m act in opposite directions. Find angular acceleration, angular speed after 4 s and angular displacement in 4 s.

Net torque:

$$M_{net}=12-3=9\text{ N·m}$$

Equation of rotation:

$$9=1.5\alpha\Rightarrow\boxed{\alpha=6\text{ rad/s}^2}$$

Angular speed:

$$\omega=\omega_0+\alpha t=0+6(4)
=\boxed{24\text{ rad/s}}$$

Angular displacement:

$$\theta=\omega_0t+\frac12\alpha t^2
=\frac12(6)(16)=\boxed{48\text{ rad}}$$

## Problem 6 — Impulse from a triangular force-time graph

A 5 kg particle initially moves at 2 m/s to the left. A force acts to the right and rises linearly from zero to 40 N over 0.1 s, then falls linearly to zero over the next 0.1 s. Find final velocity.

Take right as positive. Initial momentum:

$$p_1=5(-2)=-10\text{ kg·m/s}$$

Impulse is the triangular area:

$$J=\frac12(0.2)(40)=4\text{ N·s}$$

Therefore:

$$p_2=p_1+J=-10+4=-6$$

$$5v_2=-6\Rightarrow\boxed{v_2=-1.2\text{ m/s}}$$

The particle still moves left, but more slowly.

## Problem 7 — Direct central impact

A 2 kg body moving right at 8 m/s strikes a stationary 3 kg body. The coefficient of restitution is 0.5. Find both final velocities and the kinetic-energy loss.

Momentum:

$$2(8)=2v_1+3v_2$$

Restitution:

$$v_2-v_1=0.5(8)=4$$

Substitute $v_2=v_1+4$:

$16=2v_1+3(v_1+4)$

$5v_1=4\Rightarrow\boxed{v_1=0.8\text{ m/s},\quad v_2=4.8\text{ m/s}}$

Reduced mass:

$$\mu=\frac{2(3)}{2+3}=1.2\text{ kg}$$

Kinetic-energy loss:

$$\Delta T_{loss}=\frac12\mu(1-e^2)(u_1-u_2)^2$$

$$=\frac12(1.2)(1-0.25)(8)^2$$

$$\boxed{\Delta T_{loss}=28.8\text{ J}}$$

## Problem 8 — Rolling body using energy

A uniform solid cylinder starts from rest and rolls without slipping through a vertical drop of 2 m. Find its speed at the lower point. Neglect energy losses.

Energy balance:

$$mgh=\frac12mv^2+\frac12I_G\omega^2$$

For a solid cylinder, $I_G=\frac12mR^2$ and $\omega=v/R$:

$$mgh=\frac12mv^2+\frac14mv^2=\frac34mv^2$$

$$v=\sqrt{\frac43gh}
=\sqrt{\frac43(9.81)(2)}$$

$$\boxed{v=5.12\text{ m/s}}$$

## Problem-solving checklist

Before finalising a numerical answer, ask:
1. Did I draw the correct FBD?
2. Did I choose a sign convention and keep it?
3. Is the equation valid for this motion or constraint?
4. Have I included rotational energy or angular momentum where needed?
5. Is friction static or kinetic, and have I checked its limit?
6. Do units and the physical direction make sense?

---
**Next:** Lesson 50 is a conceptual audit of Unit IV's most common traps.