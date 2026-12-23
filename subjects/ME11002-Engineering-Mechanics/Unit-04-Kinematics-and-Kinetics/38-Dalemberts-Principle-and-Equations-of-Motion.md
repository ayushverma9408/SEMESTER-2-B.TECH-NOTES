# Lesson 38 — D'Alembert's Principle and Equations of Motion

> **Goal:** Reformulate a dynamics problem as an instantaneous equilibrium equation by introducing an inertia force, while keeping the physical acceleration explicit.

## 1. The idea behind D'Alembert's principle

Newton's second law is:

$$\sum\mathbf F=m\mathbf a$$

Move the acceleration term to the force side:

$$\boxed{\sum\mathbf F-m\mathbf a=0}$$

The vector $-m\mathbf a$ is called the **inertia force**. The equation resembles equilibrium, but the body is not actually in static equilibrium. It is a mathematical rearrangement of Newton's second law.

## 2. How to use it safely

1. Draw the ordinary FBD with real external forces.
2. Find or define the acceleration direction.
3. Add an inertia force of magnitude $ma$ opposite to acceleration.
4. Write the equilibrium-style component equations.
5. Solve together with kinematic constraints if necessary.

Do not add the inertia force to Newton's FBD and also use $\sum F=ma$ in the same equation. That would count the acceleration effect twice.

## 3. Rectilinear example — block pulled across a rough floor

A 10 kg block is pulled right by 60 N on a horizontal surface. Kinetic friction is 20 N to the left. Find acceleration using D'Alembert's principle.

Choose right as positive. The inertia force acts left with magnitude $10a$.

The equilibrium-style equation is:

$$60-20-10a=0$$

$$\boxed{a=4\text{ m/s}^2\text{ to the right}}$$

This is exactly Newton's second law rearranged.

## 4. Inclined-plane example

A 5 kg block slides down a smooth 30° incline. Find acceleration using D'Alembert's principle.

Along the plane, gravity's component is $mg\sin30^\circ$ down the slope. Acceleration is down the slope, so inertia force acts up the slope.

$$mg\sin30^\circ-ma=0$$

$$a=g\sin30^\circ$$

$$\boxed{a=4.905\text{ m/s}^2\text{ down the plane}}$$

Perpendicular to the plane, the block has no acceleration, so $N=mg\cos30^\circ$.

## 5. Lift and apparent weight

A person of mass $m$ stands on a weighing scale in a lift. The scale reads the normal reaction $N$.

If the lift accelerates upward with magnitude $a$:

$$N-mg=ma\quad\Rightarrow\quad N=m(g+a)$$

If it accelerates downward with magnitude $a$:

$$mg-N=ma\quad\Rightarrow\quad N=m(g-a)$$

If it moves at constant velocity, $a=0$ and $N=mg$.

**Example:** A 60 kg person is in a lift accelerating upward at 2 m/s². With $g=9.81$ m/s²:

$$N=60(9.81+2)=708.6\text{ N}$$

The scale reading is greater than the person's ordinary weight.

## 6. When D'Alembert's principle is useful

It is particularly convenient when:
- You already know how to draw FBDs and write equilibrium equations.
- Several bodies are connected and acceleration constraints are available.
- You are preparing equations for more advanced rigid-body dynamics.

It does not remove the need for correct kinematics or correct force directions.

## 7. Common mistakes

- Describing inertia force as an additional physical interaction force.
- Drawing inertia force in the same direction as acceleration.
- Forgetting that inertia force depends on the unknown acceleration.
- Treating dynamic equilibrium as static equilibrium in every physical sense.
- Using the principle without specifying the reference frame; the elementary form here is for an inertial frame.

## 8. Practice

**A.** A 4 kg body has acceleration 3 m/s² to the left. State the inertia force.

**Answer:** 12 N to the right.

**B.** A 50 kg passenger is in a lift accelerating downward at 1.5 m/s². Find the scale reaction.

$$N=50(9.81-1.5)=415.5\text{ N}$$

**C.** A 6 kg block is pulled right by 50 N while 14 N friction acts left. Find acceleration using D'Alembert's principle.

$$50-14-6a=0\Rightarrow\boxed{a=6\text{ m/s}^2}$$

---
**Next:** Lesson 39 develops the work-energy principle for particles and force-dependent motion.