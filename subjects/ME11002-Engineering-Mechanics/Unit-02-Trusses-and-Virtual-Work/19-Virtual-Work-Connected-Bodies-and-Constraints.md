# Lesson 19 — Virtual Work for Connected Bodies and Constraints

> **Key skill:** In a connected system, the parts do not move independently. Use the geometric constraint to relate their virtual displacements before writing virtual work.

## 1. Why constraints matter

A system may contain:
- Rigid links.
- Light inextensible strings.
- Smooth pulleys.
- Levers.
- Blocks connected by cables.

If one part moves, the other parts must move in a way that preserves the constraints.

For a light inextensible string passing over a fixed smooth pulley, the total straight string length is constant. If one end moves down by $\delta s$, the other end moves up by the same magnitude.

The displacement relation is:

$$\delta s_1+\delta s_2=0$$

when both displacements are measured positive in the same chosen direction along the string path.

## 2. Worked example — ideal fixed pulley

Two weights $W_1$ and $W_2$ are connected by a light inextensible string passing over a smooth fixed pulley. Determine the condition for equilibrium.

Assume $W_1$ moves downward by a virtual distance $\delta s$. The other weight moves upward by the same distance.

Virtual work:
- $W_1$ acts with its displacement: $+W_1\delta s$.
- $W_2$ acts opposite to its displacement: $-W_2\delta s$.

Therefore:

$$W_1\delta s-W_2\delta s=0$$

For a nonzero virtual displacement:

$$\boxed{W_1=W_2}$$

The result is expected for an ideal fixed pulley: it changes the direction of the force but not its magnitude.

## 3. Worked example — movable pulley displacement ratio

A single ideal movable pulley supports a load $W$. Two segments of the same inextensible string support the pulley. The free end is pulled by force $P$.

If the load and movable pulley rise by $\delta y$, each supporting string segment shortens by $\delta y$. The free end must therefore move by $2\delta y$.

Thus the displacement relation is:

$$\delta x=2\delta y$$

For a small upward movement:
- The applied force $P$ does positive work over $2\delta y$.
- The weight $W$ does negative work over $\delta y$.

Virtual work gives:

$$P(2\delta y)-W(\delta y)=0$$

$$\boxed{P=\frac{W}{2}}$$

The ideal mechanical advantage is 2. This result assumes a light inextensible string, smooth pulley and negligible pulley weight.

## 4. Worked example — lever with two moving points

A rigid lever rotates by a small angle $\delta\theta$ about a fixed pivot O. A downward load of 300 N acts at a perpendicular distance 0.2 m from O. An upward force $P$ acts at a perpendicular distance 0.6 m from O.

For a small rotation:
- Load-point displacement magnitude is $0.2\delta\theta$.
- Force-point displacement magnitude is $0.6\delta\theta$.

The two forces do opposite virtual work:

$$300(0.2\delta\theta)-P(0.6\delta\theta)=0$$

$$60-0.6P=0$$

$$\boxed{P=100\text{ N}}$$

## 5. General method for a connected system

1. Identify the independent virtual displacement, such as $\delta x$ or $\delta\theta$.
2. Use string-length or rigid-link geometry to express every other displacement in terms of it.
3. Draw the direction of each force.
4. Determine whether each force does positive, negative or zero virtual work.
5. Add the virtual work of all external forces and couples.
6. Set the total equal to zero.
7. Cancel the common nonzero virtual displacement.

## 6. Work done by a couple

A couple of moment $M$ acting in the same sense as a virtual angular displacement $\delta\theta$ does virtual work:

$$\delta W_M=M\delta\theta$$

If it acts opposite to the rotation, its contribution is negative.

For a system with forces and couples:

$$\sum_i F_i\,\delta s_i\cos\phi_i+\sum_j M_j\delta\theta_j=0$$

Here $\phi_i$ is the angle between force $F_i$ and its point's virtual displacement.

## 7. When do constraint reactions do no virtual work?

An ideal constraint reaction does no virtual work when its point of application has no permitted displacement along the reaction direction.

Examples:
- A smooth surface normal reaction with tangential permitted motion.
- An ideal fixed pin reaction when the pin point has zero displacement.
- An ideal link force when the relative virtual displacement of its endpoints is perpendicular to the link force.

Do not automatically discard every reaction. Check its direction and the allowed motion first.

## 8. Challenging practice

### Problem A

A movable pulley supports a 600 N load with two equal supporting string segments. Find the ideal effort.

$$2P(1)-600(1)=0$$

$$P=300\text{ N}$$

### Problem B

Two weights of 90 N and 120 N are connected over an ideal fixed pulley. Can they be in equilibrium?

**Answer:** Not in the ideal fixed-pulley model with a taut string. Their virtual work does not cancel for a common displacement. The heavier weight tends to move downward.

### Problem C

A lever has a 500 N load 0.25 m from its pivot. An upward effort acts 1 m from the pivot. Find the effort.

$$500(0.25\delta\theta)-P(1\delta\theta)=0$$

$$P=125\text{ N}$$

### Problem D

Why must the virtual displacement relation be written before the virtual-work equation?

**Answer:** Because the connected bodies cannot move independently. The constraint determines the displacement magnitude and direction of each point, which determines the work contribution of each force.

## 9. Common exam traps

- Giving both ends of an inextensible string independent displacement magnitudes.
- Forgetting the factor of 2 for a single movable pulley.
- Reversing the sign of the work done by a load.
- Assuming pulley mechanical advantage without drawing the string path.
- Ignoring pulley weight when it is not stated to be negligible.
- Discarding a reaction without checking whether its point can move along the reaction direction.

---
**Next:** Unit II integrated problems and a challenging examination-style test.
