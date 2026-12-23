# Lesson 51 — Unit IV Complete Formula Sheet

> **Use this for revision, not blind memorisation.** Check the assumptions and sign convention beside each formula before applying it.

## 1. Rectilinear kinematics

| Quantity | Formula | Meaning |
|---|---|---|
| Velocity | $v=ds/dt$ | Rate of change of position |
| Acceleration | $a=dv/dt=d^2s/dt^2$ | Rate of change of velocity |
| Chain-rule form | $a=v(dv/ds)$ | Useful when acceleration depends on position |
| Constant acceleration | $v=u+at$ | Velocity after time $t$ |
| Displacement | $s=ut+\frac12at^2$ | Displacement after time $t$ |
| Velocity-displacement | $v^2=u^2+2as$ | Eliminates time |
| Average velocity | $s/t$ | For constant direction; use displacement |

For variable acceleration, integrate:

$$v=v_0+\int_{t_0}^{t}a(t)\,dt$$

$$s=s_0+\int_{t_0}^{t}v(t)\,dt$$

## 2. Curvilinear and projectile motion

Cartesian components:

$$v_x=\frac{dx}{dt},\quad v_y=\frac{dy}{dt}$$

$$a_x=\frac{dv_x}{dt},\quad a_y=\frac{dv_y}{dt}$$

Tangential-normal components:

$$a_t=\frac{dv}{dt},\qquad a_n=\frac{v^2}{\rho}$$

Projectile motion, with upward positive and no air resistance:

$$x=u_x t,\qquad y=u_y t-\frac12gt^2$$

$$v_x=u_x,\qquad v_y=u_y-gt$$

For launch and landing at the same level:

$$T=\frac{2u\sin\theta}{g}$$

$$H=\frac{u^2\sin^2\theta}{2g}$$

$$R=\frac{u^2\sin2\theta}{g}$$

## 3. Constrained motion

For a fixed-length inextensible cable:

$$L=\text{constant}$$

Differentiate once for the velocity relation and twice for the acceleration relation:

$$\frac{dL}{dt}=0,\qquad\frac{d^2L}{dt^2}=0$$

Write the actual cable-length expression from the diagram. The coefficients count the number of cable segments whose lengths change with each moving body.

## 4. Rigid-body kinematics

For points A and B on the same rigid body:

$$\mathbf v_B=\mathbf v_A+\boldsymbol\omega\times\mathbf r_{B/A}$$

$$\mathbf a_B=\mathbf a_A+\boldsymbol\alpha\times\mathbf r_{B/A}
-\omega^2\mathbf r_{B/A}$$

For fixed-axis rotation with constant angular acceleration:

$$\omega=\omega_0+\alpha t$$

$$\theta-\theta_0=\omega_0t+\frac12\alpha t^2$$

$$\omega^2=\omega_0^2+2\alpha(\theta-\theta_0)$$

Rolling without slipping on a fixed surface, in magnitude form:

$$v_G=R\omega,\qquad a_G=R\alpha$$

## 5. Particle kinetics

Newton's second law:

$$\sum\mathbf F=m\mathbf a$$

On an incline of angle $\theta$:

$$W_{parallel}=mg\sin\theta,\qquad W_{normal}=mg\cos\theta$$

Kinetic friction:

$$f_k=\mu_kN$$

Static friction:

$$|f_s|\leq\mu_sN$$

At impending slip only:

$$|f_s|=\mu_sN$$

D'Alembert form:

$$\sum\mathbf F-m\mathbf a=0$$

The inertia term is a mathematical device, not an additional physical contact force.

## 6. Work, energy and power

Particle kinetic energy:

$$T=\frac12mv^2$$

Work by a force:

$$U=\int\mathbf F\cdot d\mathbf r$$

Work by a constant torque:

$$U_M=M(\theta_2-\theta_1)$$

Work-energy principle:

$$T_1+\sum U_{1\to2}=T_2$$

Spring potential energy:

$$V_s=\frac12kx^2$$

Gravitational potential energy near Earth's surface:

$$V_g=mgh$$

Power:

$$P=\mathbf F\cdot\mathbf v$$

For rotation about a fixed axis:

$$P=M\omega$$

Efficiency:

$$\eta=\frac{\text{useful output}}{\text{input}}$$

Use the same type of quantity (power, energy, etc.) in numerator and denominator.

## 7. Impulse and momentum

Linear momentum:

$$\mathbf p=m\mathbf v$$

Impulse:

$$\mathbf J=\int_{t_1}^{t_2}\mathbf F\,dt$$

For constant force:

$$\mathbf J=\mathbf F\Delta t$$

Impulse-momentum:

$$\sum\mathbf J=m\mathbf v_2-m\mathbf v_1$$

System momentum:

$$\mathbf P=\sum_i m_i\mathbf v_i$$

System equation:

$$\mathbf P_1+\sum\mathbf J_{ext}=\mathbf P_2$$

Momentum is conserved when external impulse is zero or negligible.

## 8. Direct central impact

Momentum conservation for two bodies:

$$m_1u_1+m_2u_2=m_1v_1+m_2v_2$$

Coefficient of restitution along the line of impact:

$$e=\frac{\text{relative speed of separation}}{\text{relative speed of approach}}$$

For the standard one-dimensional approach arrangement:

$$v_2-v_1=e(u_1-u_2)$$

For two bodies and negligible external impulse, kinetic-energy loss:

$$\Delta T_{loss}=\frac12\mu(1-e^2)(u_1-u_2)^2$$

where:

$$\mu=\frac{m_1m_2}{m_1+m_2}$$

## 9. Oblique impact of smooth bodies

Choose a unit normal $\mathbf n$ along the line of impact and a perpendicular tangent $\mathbf t$.

Resolve:

$$u_n=\mathbf u\cdot\mathbf n,\qquad u_t=\mathbf u\cdot\mathbf t$$

For smooth contact (zero tangential impulse):

$$v_{1t}=u_{1t},\qquad v_{2t}=u_{2t}$$

Along the normal, use momentum and restitution:

$$m_1u_{1n}+m_2u_{2n}=m_1v_{1n}+m_2v_{2n}$$

$$v_{2n}-v_{1n}=e(u_{1n}-u_{2n})$$

Then reconstruct the vectors:

$$\mathbf v=v_n\mathbf n+v_t\mathbf t$$

## 10. Rigid-body kinetics

General plane motion:

$$\sum F_x=ma_{Gx},\qquad\sum F_y=ma_{Gy}$$

$$\sum M_G=I_G\alpha$$

Fixed-axis rotation about a fixed point O:

$$\sum M_O=I_O\alpha$$

Parallel-axis theorem for mass moment of inertia:

$$I_O=I_G+md^2$$

Rigid-body kinetic energy:

$$T=\frac12mv_G^2+\frac12I_G\omega^2$$

For rolling without slipping:

$$T=\frac12\left(m+\frac{I_G}{R^2}\right)v_G^2$$

Angular impulse-momentum about G:

$$I_G\omega_1+\int_{t_1}^{t_2}\sum M_G\,dt=I_G\omega_2$$

## 11. Common mass moments of inertia

| Body | Axis | Mass moment of inertia |
|---|---|---|
| Thin hoop | Through centre, perpendicular to plane | $mR^2$ |
| Solid disk/cylinder | Central symmetry axis | $\frac12mR^2$ |
| Solid sphere | Diameter | $\frac25mR^2$ |
| Slender rod | Through centre, perpendicular to rod | $\frac1{12}mL^2$ |
| Slender rod | Through one end, perpendicular to rod | $\frac13mL^2$ |

## 12. Symbols and units

| Symbol | Meaning | SI unit |
|---|---|---|
| $s,x,y,r$ | Position or distance | m |
| $u,v$ | Initial/final or general velocity | m/s |
| $a$ | Linear acceleration | m/s² |
| $t$ | Time | s |
| $\theta$ | Angular position/displacement | rad |
| $\omega$ | Angular velocity | rad/s |
| $\alpha$ | Angular acceleration | rad/s² |
| $m$ | Mass | kg |
| $F,N,f$ | Force, normal reaction, friction | N |
| $M$ | Moment/torque | N·m |
| $I$ | Mass moment of inertia | kg·m² |
| $J$ | Impulse | N·s |
| $e$ | Coefficient of restitution | Dimensionless |
| $\mu$ | Coefficient of friction or reduced mass (read context) | Dimensionless or kg |

**Final reminder:** A formula is valid only with its assumptions. Draw the FBD, define directions, write constraints and check units before substituting numbers.