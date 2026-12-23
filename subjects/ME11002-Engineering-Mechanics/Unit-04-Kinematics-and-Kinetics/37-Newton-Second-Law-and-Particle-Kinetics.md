# Lesson 37 — Newton's Second Law and Particle Kinetics

> **Goal:** Convert forces acting on a particle into equations of motion and determine acceleration, tension, normal reaction or other unknown forces.

## 1. From statics to kinetics

In statics, a body in equilibrium has zero acceleration. In kinetics, acceleration is generally non-zero, so the resultant force need not vanish.

Newton's second law is:

$$\boxed{\sum\mathbf F=m\mathbf a}$$

- $\sum\mathbf F$: vector sum of external forces, in newtons (N).
- $m$: mass, in kilograms (kg).
- $\mathbf a$: acceleration, in m/s².

The equation is applied to a clearly isolated body or particle.

## 2. The free-body diagram is still the first step

For each particle:
1. Isolate the particle.
2. Draw every external force acting on it.
3. Choose coordinate axes that simplify the equations.
4. Resolve forces into components.
5. Apply Newton's second law separately along each axis.

For Cartesian axes:

$$\sum F_x=ma_x,\qquad \sum F_y=ma_y$$

Do not include forces that the particle exerts on other bodies. Those act on the other body's FBD.

## 3. Inclined-plane equation

For a block on a plane inclined at angle $\theta$:
- Weight $mg$ acts vertically downward.
- Normal reaction $N$ acts perpendicular to the plane.
- Friction, if present, acts along the plane and opposes relative motion or its tendency.

If there is no acceleration perpendicular to the plane:

$$N=mg\cos\theta$$

Along the plane, with positive direction chosen down the slope:

$$mg\sin\theta-f=ma$$

This equation changes if another applied force has a component along or perpendicular to the plane.

## 4. Worked example — block pulled at an angle

A 10 kg block is pulled along a rough horizontal floor by a 100 N force at 30° above the horizontal. The coefficient of kinetic friction is 0.20. Find the acceleration. Take $g=9.81$ m/s².

**Step 1: Vertical equation**

There is no vertical acceleration:

$$N+100\sin30^\circ-10(9.81)=0$$

$$N=98.1-50=48.1\text{ N}$$

**Step 2: Kinetic friction**

$$f_k=\mu_kN=0.20(48.1)=9.62\text{ N}$$

**Step 3: Horizontal equation**

$$100\cos30^\circ-9.62=10a$$

$$a=\frac{86.60-9.62}{10}$$

$$\boxed{a=7.70\text{ m/s}^2\text{ (approximately)}}$$

Notice why using $N=mg$ would be wrong: the upward pull reduces the normal reaction.

## 5. Connected particles and tension

For two bodies connected by a light inextensible string over an ideal pulley, their acceleration magnitudes are equal if the string geometry gives a 1:1 constraint. Tension is the same throughout an ideal massless string passing over a frictionless pulley.

**Example:** A 3 kg block on a smooth horizontal table is connected to a hanging 2 kg block. Find acceleration and string tension. Take $g=9.81$ m/s².

For the 3 kg block:

$$T=3a$$

For the 2 kg hanging block, downward positive:

$$2g-T=2a$$

Substitute $T=3a$:

$$19.62-3a=2a$$

$$\boxed{a=3.924\text{ m/s}^2}$$

$$\boxed{T=3a=11.772\text{ N}}$$

The two FBDs must be written separately before combining equations.

## 6. Curved-path motion and force components

For a particle moving along a known curved path, Newton's second law can be resolved into tangential and normal directions:

$$\sum F_t=ma_t=m\frac{dv}{dt}$$

$$\sum F_n=ma_n=m\frac{v^2}{\rho}$$

Here $\rho$ is the local radius of curvature. The normal direction points toward the centre of curvature.

The tangential equation controls speed change; the normal equation controls turning.

## 7. Common exam traps

- Using mass in place of weight, or vice versa.
- Setting $N=mg$ when other forces have vertical components.
- Drawing friction in a direction without checking the motion tendency.
- Applying one body's FBD to the entire system and then trying to find internal tension.
- Forgetting normal acceleration in curved motion.
- Mixing signed acceleration components with unsigned magnitudes.

## 8. Practice problems

**A.** A 5 kg body is pulled horizontally by 30 N on a smooth floor. Find acceleration.

$$a=F/m=30/5=6\text{ m/s}^2$$

**B.** A 4 kg block rests on a smooth 30° incline. Find its acceleration down the plane.

$$a=g\sin30^\circ=4.905\text{ m/s}^2$$

**C.** A 2 kg particle moves at 6 m/s around a circular path of radius 3 m. Find the required inward resultant force.

$$F_n=m\frac{v^2}{r}=2\frac{36}{3}=24\text{ N}$$

---
**Next:** Lesson 38 introduces D'Alembert's principle as an alternative equilibrium-style formulation of dynamics.