# Lesson 05 — Coulomb Friction and Limiting Equilibrium

> **Problem-solving focus:** Friction is not automatically equal to $\mu N$. First decide whether the surfaces are sticking, sliding, or just about to slide.

## 1. Why friction exists

When two surfaces touch, the contact force can have:
- A **normal component** perpendicular to the surfaces.
- A **friction component** parallel to the surfaces.

Friction opposes the relative motion that is occurring or would occur if friction were absent. It does not necessarily oppose the motion of the whole body.

For example, when a block is about to slide down a rough slope, friction acts up the slope. If it is about to be pulled up the slope, friction acts down the slope.

## 2. Coulomb's dry-friction model

For two dry surfaces in contact, the basic Coulomb model uses:

- $N$: normal reaction.
- $F$: friction force.
- $\mu_s$: coefficient of static friction.
- $\mu_k$: coefficient of kinetic friction.

While the surfaces do not slide:

$$0\leq F\leq \mu_sN$$

At impending motion (limiting equilibrium):

$$F_{\max}=\mu_sN$$

During sliding, the ideal Coulomb model commonly uses:

$$F_k=\mu_kN$$

Usually, for a given pair of surfaces, $\mu_k$ is less than $\mu_s$. The coefficient is dimensionless.

**Critical distinction:** In static equilibrium, friction takes whatever value is required up to its maximum. Do not set $F=\mu_sN$ unless impending sliding is stated or established.

## 3. Angle of friction

At limiting friction, the resultant contact reaction $R$ is the vector sum of $N$ and $F_{\max}$.

The angle $\phi$ between $R$ and the normal is called the **angle of friction**:

$$\tan\phi=\frac{F_{\max}}{N}=\mu_s$$

Therefore:

$$\phi=\tan^{-1}\mu_s$$

This is a geometric way of representing the friction coefficient.

## 4. Angle of repose

The **angle of repose** is the greatest inclination of a rough plane at which a body can remain at rest without sliding.

For a block just about to slide down the plane:

$$W\sin\theta=F_{\max}$$

$$N=W\cos\theta$$

Using $F_{\max}=\mu_sN$:

$$W\sin\theta=\mu_sW\cos\theta$$

Thus:

$$\tan\theta=\mu_s$$

So, in this ideal model, the angle of repose equals the angle of friction.

## 5. The friction-cone idea

In three dimensions, the possible resultant contact reaction in static friction lies inside a cone whose half-angle is $\phi$. At limiting friction, the reaction lies on the surface of the cone.

For a two-dimensional problem, this reduces to a friction line or a friction angle.

This picture is useful for understanding why a contact can sustain a range of tangential forces, not just one fixed value.

## 6. Worked problem 1 — Find the friction force; do not assume limiting friction

A 200 N block rests on a horizontal rough floor. A horizontal force of 40 N is applied to the right. The coefficient of static friction is 0.30. Determine the friction force and state whether sliding occurs.

**Step 1: Normal reaction**

There is no vertical acceleration:

$$N=200\text{ N}$$

**Step 2: Maximum available static friction**

$$F_{\max}=\mu_sN=0.30(200)=60\text{ N}$$

**Step 3: Required friction**

For horizontal equilibrium, friction must balance the applied 40 N force:

$$F=40\text{ N}$$

Since $40<60$, static friction can provide the required value. The block remains at rest.

**Answer:** 40 N to the left. The friction is not 60 N because the block is not at impending sliding.

## 7. Worked problem 2 — Find the force at impending motion

A 500 N block rests on a horizontal floor. The coefficient of static friction is 0.25. A horizontal force is gradually increased. Find the force at which sliding is about to begin.

At impending sliding:

$$N=500\text{ N}$$

$$F_{\max}=0.25(500)=125\text{ N}$$

Horizontal equilibrium at the limiting condition gives:

$$P=F_{\max}=125\text{ N}$$

The limiting force is 125 N.

## 8. Worked problem 3 — Angle of repose

A block is just about to slide on a rough plane inclined at $20^\circ$ to the horizontal. Find the coefficient of static friction.

At the limiting condition:

$$\mu_s=\tan20^\circ=0.364$$

The angle of friction is also $20^\circ$.

## 9. A reliable friction decision procedure

1. Draw the isolated body's FBD.
2. Identify the possible relative motion at each contact if friction were absent.
3. Draw friction opposite that possible relative motion.
4. Write the normal and tangential force equations.
5. If the body is known to be at rest but not at impending motion, use $F\leq\mu_sN$.
6. If impending motion is specified, use $F=\mu_sN$.
7. If sliding is specified, use the kinetic-friction model.
8. Check whether the assumed direction and inequality are consistent with the result.

## 10. Common exam traps

- Setting friction equal to $\mu N$ in every static problem.
- Drawing friction opposite the applied force without checking the possible relative motion.
- Using weight $W$ in place of normal reaction $N$ on an inclined surface.
- Confusing coefficient of friction with angle of friction.
- Using degrees directly in a formula or calculator set to radians without checking.
- Forgetting that a negative friction result means the assumed direction was wrong.

## 11. Challenging practice

### Problem A

A 300 N block rests on a horizontal surface with $\mu_s=0.40$. A horizontal force of 90 N acts to the right. Find the friction force and determine whether the block slides.

**Solution**

$$N=300\text{ N},\qquad F_{\max}=0.40(300)=120\text{ N}$$

The required friction is 90 N to the left. Since $90<120$, the block does not slide.

### Problem B

A 400 N block is on a rough plane. The coefficient of static friction is 0.50. Find the angle of repose.

$$\theta=\tan^{-1}(0.50)=26.565^\circ$$

### Problem C — Conceptual

A block rests on a horizontal floor. A horizontal force is increased from zero but remains below the limiting value. Does friction remain constant?

**Answer:** No. Static friction adjusts to match the applied force (for this simple equilibrium setup) until it reaches its maximum value $\mu_sN$.

### Problem D — Check the assumption

A block rests on a horizontal floor. A horizontal force of 70 N acts on it. The normal reaction is 200 N and $\mu_s=0.25$. Can static equilibrium be maintained?

**Answer:** The maximum static friction is $0.25(200)=50$ N. Since 70 N is greater than 50 N, static equilibrium is impossible in this model; sliding begins.

## 12. Quick revision

- Static friction: $0\leq F\leq\mu_sN$.
- Limiting friction: $F_{\max}=\mu_sN$.
- Kinetic friction: $F_k=\mu_kN$.
- Angle of friction: $\tan\phi=\mu_s$.
- Angle of repose: $\tan\theta=\mu_s$.
- Only use the limiting equality when impending motion is established.

---
**Next:** Friction on horizontal and inclined planes — force direction and applied-force angle.
