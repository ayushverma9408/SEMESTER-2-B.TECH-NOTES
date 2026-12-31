# ME11002 — Unit IV Question Bank: Kinematics and Kinetics

> **Status:** Original syllabus-aligned practice material. These are not claimed to be verified PYQs or copied textbook exercises. Use the lesson sequence in the [ME11002 subject notes](../subjects/ME11002-Engineering-Mechanics/README.md) alongside instructor material.

## 1. Syllabus checklist

- [ ] Rectilinear particle motion; displacement, velocity and acceleration; variable acceleration.
- [ ] Curvilinear motion in Cartesian and tangential-normal coordinates.
- [ ] Constrained motion of connected particles and pulley systems.
- [ ] Rigid-body translation, fixed-axis rotation, angular kinematics and relative velocity/acceleration.
- [ ] Newton's second law and particle kinetics; free-body diagrams.
- [ ] D'Alembert's principle and equations of motion.
- [ ] Particle work-energy, power, efficiency and spring work.
- [ ] Impulse, linear momentum and conservation of momentum.
- [ ] Direct central impact, coefficient of restitution and oblique-impact concepts.
- [ ] Rigid-body plane kinetics, rolling, work-energy and impulse-momentum.

## 2. Formula and concept sheet

### Particle kinematics
$$v=\frac{dx}{dt},\qquad a=\frac{dv}{dt}=v\frac{dv}{dx}$$
For constant acceleration:
$$v=u+at,\quad s=ut+\frac12at^2,\quad v^2=u^2+2as$$
For Cartesian curvilinear motion:
$$\mathbf v=\dot x\mathbf i+\dot y\mathbf j,\quad
\mathbf a=\ddot x\mathbf i+\ddot y\mathbf j$$
For path coordinates:
$$a_t=\frac{dv}{dt},\qquad a_n=\frac{v^2}{\rho}$$

### Constraints and rigid-body kinematics
Write the constant rope-length equation first, then differentiate:
$$L(q_1,q_2,\ldots)=C$$
For a rigid body:
$$\mathbf v_B=\mathbf v_A+\boldsymbol\omega\times\mathbf r_{B/A}$$
$$\mathbf a_B=\mathbf a_A+\boldsymbol\alpha\times\mathbf r_{B/A}
+\boldsymbol\omega\times(\boldsymbol\omega\times\mathbf r_{B/A})$$
Fixed-axis rotation:
$$\omega=\omega_0+\alpha t,\quad
\theta=\theta_0+\omega_0t+\frac12\alpha t^2,\quad
\omega^2=\omega_0^2+2\alpha\Delta\theta$$

### Kinetics and energy
$$\sum\mathbf F=m\mathbf a_G,\qquad \sum M_G=I_G\alpha$$
D'Alembert formulation adds the inertia force $-m\mathbf a_G$ (and inertia couple $-I_G\alpha$ when applicable) to write a dynamic-equilibrium form. These are analytical pseudo-actions, not additional physical contact forces.
$$T_1+\sum U_{1\to2}=T_2,\qquad T_{particle}=\frac12mv^2$$
$$T_{rigid}=\frac12mv_G^2+\frac12I_G\omega^2$$
$$P=\frac{dU}{dt}=Fv\quad\text{(force parallel to velocity)}$$
For a linear spring, stored energy is $V_s=\frac12kx^2$.

### Momentum and impact
$$\mathbf J=\int_{t_1}^{t_2}\mathbf F\,dt= m\mathbf v_2-m\mathbf v_1$$
$$m_1u_1+m_2u_2=m_1v_1+m_2v_2$$
For direct central impact, using a consistent line-of-impact sign convention:
$$e=\frac{\text{relative speed of separation}}{\text{relative speed of approach}}$$
For ordinary passive impact, $0\le e\le1$. Momentum is conserved during impact only when external impulse along the considered direction is negligible.

### Rolling without slipping
$$v_G=R\omega,\qquad a_G=R\alpha$$
For a body rolling down a fixed incline:
$$a=\frac{g\sin\theta}{1+I_G/(mR^2)}$$
Check that the static friction required by the solution is within the available limit.

## 3. Worked examples

### Example 1 — variable acceleration
A particle starts from rest at $x=0$ with $a=4x$. Find its speed at $x=3$ m.

Use $a=v\,dv/dx$:
$$v\,dv=4x\,dx$$
$$\frac12v^2=2x^2\Big|_0^3=18$$
$$\boxed{v=6\text{ m/s}}$$

### Example 2 — Cartesian curvilinear motion
A particle has $x=3t^2$ m and $y=4t$ m. Find its velocity and acceleration at $t=2$ s.

$$v_x=6t=12,\quad v_y=4$$
$$\mathbf v=12\mathbf i+4\mathbf j\text{ m/s},\quad |v|=\sqrt{160}=12.65\text{ m/s}$$
$$a_x=6,\quad a_y=0\quad\Rightarrow\quad
\boxed{\mathbf a=6\mathbf i\text{ m/s}^2}$$

### Example 3 — movable-pulley constraint
For an arrangement with block A attached to a movable pulley and block B at the free end, the rope equation is $2y_A+y_B=C$ (downward positive). If A accelerates downward at $1.5$ m/s², find B's acceleration.

Differentiate twice:
$$2a_A+a_B=0\Rightarrow a_B=-3.0\text{ m/s}^2$$
Thus B accelerates upward at $3.0$ m/s². The coefficient 2 belongs to this stated geometry; derive the constraint for other pulley arrangements.

### Example 4 — Newton's second law with friction
A 10 kg block is pulled horizontally by 60 N on a level surface. The coefficient of kinetic friction is 0.20. Find acceleration; take $g=9.81$ m/s².

$$N=mg=98.1\text{ N},\quad f_k=0.2(98.1)=19.62\text{ N}$$
$$60-19.62=10a\Rightarrow\boxed{a=4.04\text{ m/s}^2}$$

### Example 5 — work-energy with a spring
A 2 kg block starts from rest and moves on a smooth horizontal surface while a spring of stiffness 200 N/m is released from an initial compression of 0.10 m. Find the block's speed when the spring reaches natural length.

$$\frac12kx^2=\frac12mv^2$$
$$v=x\sqrt{\frac{k}{m}}=0.10\sqrt{100}=\boxed{1.00\text{ m/s}}$$

### Example 6 — impulse-momentum
A 4 kg particle moving at 3 m/s receives a constant 20 N force in its direction for 0.5 s. Find its final speed.

$$J=F\Delta t=20(0.5)=10\text{ N s}$$
$$m(v-u)=J\Rightarrow v=3+\frac{10}{4}=\boxed{5.5\text{ m/s}}$$

### Example 7 — direct central impact
A 2 kg particle moving at 6 m/s strikes a stationary 3 kg particle. The coefficient of restitution is 0.5. Find the post-impact velocities.

Take the initial direction as positive:
$$12=2v_1+3v_2,\qquad v_2-v_1=0.5(6)=3$$
Solving:
$$\boxed{v_1=0.6\text{ m/s},\quad v_2=3.6\text{ m/s}}$$

### Example 8 — rolling solid cylinder
A uniform solid cylinder rolls without slipping down a $30^\circ$ incline. Find its acceleration and angular acceleration. Use $I_G=\frac12mR^2$, $R=0.20$ m and $g=9.81$ m/s².

$$a=\frac{9.81\sin30^\circ}{1+1/2}=\boxed{3.27\text{ m/s}^2}$$
$$\alpha=\frac aR=\boxed{16.35\text{ rad/s}^2}$$
The required friction acts up the incline; verify the static-friction limit before accepting no-slip motion.

## 4. Practice questions

Label: **ORIGINAL-PRACTICE**. Unless stated otherwise, use $g=9.81$ m/s².

### A. Kinematics
1. A car increases speed uniformly from 8 to 20 m/s in 6 s. Find acceleration and displacement.
2. A particle starts from rest with $a=3t$. Find $v(t)$ and displacement after 2 s.
3. A particle has $x=2t^3-3t$ and $y=4t^2$. Find velocity and acceleration at $t=1$ s.
4. A vehicle moves on a circular path of radius 50 m at 10 m/s. Find normal acceleration.
5. Speed increases at 2 m/s² on a path of radius 25 m. At an instant its speed is 15 m/s; find $a_t$, $a_n$ and total acceleration magnitude.
6. Explain the difference between speed, velocity, displacement and distance.
7. A rope system has constraint $3y_A+2y_B=C$. If $a_A=0.8$ m/s² downward, find signed $a_B$ with both downward positive.
8. A wheel of radius 0.4 m rotates at 5 rad/s. Find the rim speed relative to its centre.

### B. Rigid-body kinematics
9. A wheel starts from rest with constant angular acceleration 4 rad/s². Find angular speed and angular displacement after 3 s.
10. A wheel slows from 30 rad/s to 10 rad/s in 5 s. Find angular acceleration and angular displacement.
11. A rigid bar rotates counterclockwise at 6 rad/s. A point B is 0.5 m to the right of A. Find the velocity of B relative to A.
12. State the relative-velocity equation for two points on a rigid body and explain its direction.
13. Distinguish pure translation, fixed-axis rotation and general plane motion.
14. Explain why the acceleration of a point on a rotating body has tangential and normal components.

### C. Particle kinetics and energy
15. A 5 kg block on a smooth horizontal floor is acted on by a 25 N horizontal force. Find acceleration.
16. A 12 kg block is pulled horizontally by 50 N on a rough floor with $\mu_k=0.15$. Find acceleration.
17. A 3 kg particle moving at 4 m/s is brought to rest. Find the change in kinetic energy.
18. A constant 40 N force acts through 5 m at 60° to displacement. Find work.
19. A 5 kg block starts from rest and descends 2 m on a smooth incline. Find its speed at the bottom.
20. A 1 kg block compresses a 100 N/m spring by 0.20 m on a smooth surface. Find its speed as the spring returns to natural length.
21. A machine delivers 2 kW while moving a load at 0.5 m/s. Find the corresponding force if power transfer is ideal and force is parallel to velocity.
22. State D'Alembert's principle and explain why inertia force is not a physical interaction force.

### D. Momentum, impact and rigid-body kinetics
23. A 2 kg particle's velocity changes from 3 m/s to 9 m/s in the positive direction. Find impulse.
24. A 0.5 kg ball moving at 12 m/s rebounds at 8 m/s in the opposite direction. Find impulse on the ball, taking the initial direction positive.
25. Two particles of masses 1 kg and 3 kg move at 8 m/s and 0 m/s respectively. They undergo direct central impact with $e=0.5$. Find both final velocities.
26. Define coefficient of restitution and state its limiting values for ordinary passive impact.
27. A flywheel has $I=0.5$ kg m² and net torque 6 N m. Find angular acceleration.
28. A rigid body has $m=10$ kg, $I_G=2$ kg m², $a_G=3$ m/s² to the right and $\alpha=4$ rad/s² counterclockwise. State the required resultant force and moment about G.
29. A solid cylinder rolls without slipping down a $30^\circ$ incline. Derive its acceleration in terms of $g$ and $\theta$ and then evaluate it.
30. Write the kinetic energy expression for a rigid body in general plane motion and explain why both terms are required.

## 5. Answer key

1. $a=2$ m/s²; $s=84$ m.
2. $v=1.5t^2$ m/s; $s(2)=2$ m.
3. At $t=1$: $\mathbf v=3\mathbf i+8\mathbf j$ m/s; $\mathbf a=12\mathbf i+8\mathbf j$ m/s².
4. $a_n=v^2/r=2$ m/s² inward.
5. $a_t=2$ m/s²; $a_n=9$ m/s²; $|a|=\sqrt{85}=9.22$ m/s².
6. Distance is total path length; displacement is signed/vector change in position; velocity is displacement rate; speed is velocity magnitude.
7. $3(0.8)+2a_B=0$, so $a_B=-1.2$ m/s² (upward).
8. $v=R\omega=2$ m/s.
9. $\omega=12$ rad/s; $\theta=18$ rad.
10. $\alpha=-4$ rad/s²; $\Delta\theta=100$ rad.
11. $\mathbf v_{B/A}=3\mathbf j$ m/s (upward).
12. $\mathbf v_B=\mathbf v_A+\boldsymbol\omega\times\mathbf r_{B/A}$; relative velocity is perpendicular to the line joining the points.
13. Translation: orientation unchanged; fixed-axis rotation: points move in circles about the axis; general plane motion combines translation and rotation.
14. Tangential acceleration changes velocity direction/magnitude through angular acceleration; normal acceleration points toward the rotation centre and has magnitude $\omega^2r$.
15. $a=5$ m/s².
16. $f_k=17.658$ N; $a=(50-17.658)/12=2.70$ m/s².
17. $\Delta T=0-\frac12(3)(4^2)=-24$ J.
18. $U=40(5)\cos60^\circ=100$ J.
19. $v=\sqrt{2gh\sin30^\circ}=4.43$ m/s.
20. $v=x\sqrt{k/m}=2.00$ m/s.
21. $F=P/v=4000$ N.
22. Add inertia force $-m\mathbf a$ (and inertia couple where relevant) to express dynamics in equilibrium form; it is a mathematical pseudo-action.
23. $J=m(v-u)=12$ N s.
24. $J=0.5(-8-12)=-10$ N s.
25. Momentum: $8=v_1+3v_2$; restitution: $v_2-v_1=4$. Hence $v_1=-1$ m/s and $v_2=3$ m/s.
26. Ratio of relative separation speed to approach speed along line of impact; $0\le e\le1$ for ordinary passive impact.
27. $\alpha=12$ rad/s².
28. Resultant force $=30$ N right; resultant moment about G $=8$ N m counterclockwise.
29. $a=g\sin\theta/(1+1/2)=g\sin\theta/(3/2)$; at $30^\circ$, $a=3.27$ m/s².
30. $T=\frac12mv_G^2+\frac12I_G\omega^2$; the first term is translation of the mass centre and the second is rotation about it.

## 6. 50-mark mock examination

**Time:** 90 minutes. **All questions are original practice.** Show diagrams, sign conventions, equations, units and intermediate steps.

### Section A — short answer (5 × 2 = 10)
1. Define tangential and normal acceleration.
2. State the condition for rolling without slipping.
3. State D'Alembert's principle.
4. Define impulse and give its SI unit.
5. What does $e=0$ mean in a direct central impact?

### Section B — medium problems (4 × 5 = 20)
6. A particle starts from rest with constant acceleration 2.5 m/s². Find its speed and displacement after 8 s.
7. A 10 kg block is pulled horizontally by 70 N on a rough floor with $\mu_k=0.20$. Find its acceleration.
8. A 2 kg particle moving at 5 m/s collides directly with a stationary 3 kg particle. If $e=0.4$, determine both velocities after impact.
9. A flywheel with $I=0.6$ kg m² starts from rest under a constant net torque of 9 N m. Find angular acceleration and angular speed after 4 s.

### Section C — long problems (2 × 10 = 20)
10. A uniform solid cylinder rolls without slipping down a 25° incline. Its mass is 8 kg and radius is 0.15 m. Determine (a) acceleration of its centre, (b) angular acceleration, and (c) friction required. Check the direction of friction and state the no-slip condition.
11. A 4 kg block starts from rest and is pulled along a horizontal surface by a constant 50 N force through 6 m. The coefficient of kinetic friction is 0.15. Use work-energy to find its final speed. Then verify the result using Newton's second law and constant-acceleration kinematics.

### Mock answer outline
6. $v=20$ m/s; $s=80$ m.
7. $N=98.1$ N; $f_k=19.62$ N; $a=5.04$ m/s².
8. $10=2v_1+3v_2$, $v_2-v_1=2$; hence $v_1=0.4$ m/s, $v_2=1.4$ m/s.
9. $\alpha=15$ rad/s²; $\omega=60$ rad/s.
10. $a=g\sin25^\circ/(1.5)=2.76$ m/s²; $\alpha=a/0.15=18.4$ rad/s²; $f=\frac12ma=11.0$ N up the incline. Verify $f\le\mu_sN$ using the supplied/known static coefficient; if none is given, state that the numerical no-slip feasibility cannot be confirmed.
11. $f_k=0.15(4)(9.81)=5.886$ N; net work $=(50-5.886)(6)=264.684$ J; $v=\sqrt{2(264.684)/4}=11.50$ m/s. Newton check: $a=11.0285$ m/s² and $v^2=2as$ gives the same result.

## 7. Common mistakes to avoid

1. Applying constant-acceleration equations when acceleration varies.
2. Mixing signed velocity with speed magnitude.
3. Guessing pulley coefficients without writing the rope-length constraint.
4. Omitting the normal/centripetal term in rigid-body point acceleration.
5. Using $\sum F=0$ for an accelerating body.
6. Treating D'Alembert's inertia force as an actual external contact force.
7. Counting only translational kinetic energy for a rotating/rolling body.
8. Conserving kinetic energy in every collision; use momentum and restitution unless elasticity is explicitly established.
9. Using an inconsistent sign convention for impact velocities.
10. Assuming rolling without slipping without checking the required static friction.

## 8. Readiness tracker

- [ ] I can select and apply the correct kinematic relation from the given data.
- [ ] I can derive constraints from rope geometry.
- [ ] I can draw particle and rigid-body FBDs correctly.
- [ ] I can solve Newton, D'Alembert and work-energy formulations.
- [ ] I can distinguish impulse-momentum from work-energy.
- [ ] I can solve direct central impact with signed velocities.
- [ ] I can write plane-motion equations and rolling constraints.
- [ ] I can complete the mock within 90 minutes and explain every step.

**Source discipline:** This bank follows the Unit IV lesson sequence (Lessons 29–52) and the ME11002 syllabus. It is original practice, not a verified PYQ collection. Confirm any instructor-specific emphasis against current class notes and assignments.
