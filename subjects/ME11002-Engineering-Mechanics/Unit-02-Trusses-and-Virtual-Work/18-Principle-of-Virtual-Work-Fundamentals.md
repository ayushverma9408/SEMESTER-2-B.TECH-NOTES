# Lesson 18 — Principle of Virtual Work: Fundamentals

> **Central idea:** A body in equilibrium has zero total virtual work for every small, kinematically admissible virtual displacement.

## 1. What is work?

A force does work when its point of application moves through a displacement having a component along the force.

For a constant force:

$$W=\vec F\cdot\vec s=Fs\cos\theta$$

where:
- $F$ is the force magnitude.
- $s$ is the displacement magnitude.
- $\theta$ is the angle between force and displacement.

If force and displacement point in the same direction, work is positive. If they point in opposite directions, work is negative. If they are perpendicular, work is zero.

## 2. What is a virtual displacement?

A **virtual displacement** is an imagined, infinitesimally small displacement consistent with the constraints of the system.

It is not necessarily a real movement. We imagine a tiny possible movement to test whether the system is in equilibrium.

The symbol $\delta$ denotes a virtual quantity:
- $\delta s$ = virtual displacement.
- $\delta W$ = virtual work.
- $\delta\theta$ = virtual angular displacement.

The virtual displacement must respect the supports, links, strings and other constraints.

## 3. Principle of virtual work

For a system in equilibrium:

$$\boxed{\delta W=0}$$

For several applied forces:

$$\boxed{\sum_i \vec F_i\cdot\delta\vec r_i=0}$$

If couples (moments) also act:

$$\boxed{\sum_i \vec F_i\cdot\delta\vec r_i+\sum_j M_j\delta\theta_j=0}$$

The sum includes the virtual work of all external forces and couples. Ideal constraint reactions often do no virtual work because their directions are perpendicular to the permitted virtual displacement.

## 4. Why can we ignore some support reactions?

Consider a smooth block resting on a horizontal floor. Its permitted virtual displacement is horizontal. The floor's normal reaction is vertical.

Since the reaction is perpendicular to the displacement:

$$\delta W_N=N\,\delta s\cos90^\circ=0$$

The normal reaction does no virtual work.

This does **not** mean the normal reaction is zero. It means its virtual work is zero for this allowed displacement.

## 5. Worked example — a simple lever

A weight of 200 N acts downward at a point 0.4 m to the right of pivot O. An unknown upward force $P$ acts 0.8 m to the right of the same pivot O. Find $P$ for equilibrium.

Imagine a small clockwise rotation $\delta\theta$.

The vertical displacement magnitudes are approximately:
- Weight point: $0.4\delta\theta$ downward.
- Force point: $0.8\delta\theta$ downward.

The 200 N weight acts in the same direction as its point's displacement, so its work is positive. The upward force $P$ acts opposite to the displacement, so its work is negative.

Total virtual work:

$$200(0.4\delta\theta)-P(0.8\delta\theta)=0$$

Cancel the nonzero $\delta\theta$:

$$80-0.8P=0$$

$$\boxed{P=100\text{ N}}$$

This is the same result obtained from moment equilibrium, but virtual work reaches it using the permitted small rotation.

## 6. Worked example — a block on a smooth incline

A block of weight $W$ rests on a smooth plane inclined at angle $\alpha$ to the horizontal. A force $P$ acts parallel to the plane, upward. Find the force required for equilibrium.

Imagine a small virtual displacement $\delta s$ upward along the plane.

- Applied force $P$ acts along the displacement: work $+P\delta s$.
- Weight acts vertically downward. Its component along the plane is $W\sin\alpha$ downward, opposite the displacement: work $-W\sin\alpha\,\delta s$.
- The normal reaction is perpendicular to the plane and does zero virtual work.

Thus:

$$P\delta s-W\sin\alpha\,\delta s=0$$

$$\boxed{P=W\sin\alpha}$$

This agrees with resolving forces along the plane.

## 7. Virtual work and ordinary equilibrium

| Ordinary equilibrium | Virtual work |
|---|---|
| Uses force and moment balance | Uses total virtual work |
| Often requires unknown reaction components | Ideal reactions may disappear if they do no virtual work |
| Uses actual force directions | Uses force directions and admissible virtual displacements |
| Useful for FBD-based analysis | Useful for constrained systems and linked motions |

Both methods describe the same equilibrium condition when applied correctly.

## 8. Common mistakes

- Choosing a virtual displacement that violates a constraint.
- Forgetting the sign of work.
- Treating virtual displacement as a real finite movement.
- Ignoring a force that actually does virtual work.
- Assuming every reaction does zero virtual work.
- Cancelling $\delta s$ before confirming it is a nonzero permitted displacement.

## 9. Practice problems

### Problem A

A 150 N load acts 0.3 m from a pivot. A vertical force $P$ acts upward 0.9 m from the pivot. Find $P$.

**Solution:**

$$150(0.3\delta\theta)-P(0.9\delta\theta)=0$$

$$P=50\text{ N}$$

### Problem B

A 400 N block rests on a smooth plane inclined at $30^\circ$. A force parallel to the plane holds it in equilibrium. Find the force.

$$P=400\sin30^\circ=200\text{ N}$$

### Problem C

A smooth horizontal floor supports a block that is allowed to move horizontally. Does the normal reaction do virtual work?

**Answer:** No. The normal reaction is vertical while the permitted virtual displacement is horizontal.

## 10. Quick revision

- Virtual displacement: imagined infinitesimal displacement consistent with constraints.
- Virtual work: force multiplied by the component of virtual displacement along the force.
- Equilibrium condition: total virtual work is zero.
- Ideal reactions may do zero virtual work if they are perpendicular to allowed motion.
- Always choose a valid virtual displacement and assign signs carefully.

---
**Next:** Virtual work for connected bodies, pulleys and constrained motion.
