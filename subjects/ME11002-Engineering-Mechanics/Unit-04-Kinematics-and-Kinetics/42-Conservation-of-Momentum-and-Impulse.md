# Lesson 42 — Conservation of Momentum and System Impulse

> **Goal:** Apply momentum conservation to a system of particles, distinguish internal from external impulses, and solve separation and collision-style problems.

## 1. Momentum equation for a system

For a system containing several particles:

$$\boxed{\mathbf P=\sum_i m_i\mathbf v_i}$$

The total impulse-momentum equation is:

$$\mathbf P_1+\sum\mathbf J_{ext}=\mathbf P_2$$

Internal forces occur in equal and opposite pairs. Their impulses cancel in the total system balance, provided both interacting bodies are included in the system.

## 2. Conservation of linear momentum

If the resultant external impulse over the interval is zero or negligible:

$$\boxed{\mathbf P_1=\mathbf P_2}$$

For two particles in one dimension:

$$m_1u_1+m_2u_2=m_1v_1+m_2v_2$$

Choose a positive direction and use signed velocities. A body moving left has a negative velocity if right is positive.

## 3. Worked example — two bodies push apart

Two skaters initially at rest push away from each other. Their masses are 50 kg and 75 kg. If the 50 kg skater moves left at 3 m/s, find the velocity of the other skater. Neglect external horizontal impulse.

Initial total momentum is zero. Take right as positive:

$$0=50(-3)+75v_2$$

$$75v_2=150$$

$$\boxed{v_2=2\text{ m/s to the right}}$$

The lighter skater has the larger speed, while the momenta are equal in magnitude and opposite in direction.

## 4. Worked example — a body separates into two parts

A 12 kg object initially moves at 5 m/s right. It separates into two parts of masses 4 kg and 8 kg. The 4 kg part moves at 11 m/s right. Find the velocity of the 8 kg part, assuming negligible external impulse during separation.

Initial momentum:

$$P_1=12(5)=60\text{ kg·m/s}$$

Final momentum:

$$60=4(11)+8v_2$$

$$8v_2=16$$

$$\boxed{v_2=2\text{ m/s right}}$$

## 5. External impulse changes total momentum

Momentum of a system is not conserved if it receives a significant external impulse.

**Example:** A 2 kg trolley moves at 4 m/s right. A horizontal external force of 6 N acts left for 1 s. Find final velocity.

Take right positive:

$$P_2=P_1+J_{ext}$$

$$2v_2=2(4)-6(1)$$

$$2v_2=2$$

$$\boxed{v_2=1\text{ m/s right}}$$

The trolley continues right, but its speed decreases.

## 6. Two-dimensional momentum conservation

Momentum conservation applies separately in perpendicular directions:

$$\sum m_iu_{ix}=\sum m_iv_{ix}$$

$$\sum m_iu_{iy}=\sum m_iv_{iy}$$

A common application is a body that breaks into fragments moving in different directions. Use components rather than trying to add momentum magnitudes.

## 7. Centre-of-mass velocity

For a system of total mass $M$:

$$\mathbf V_G=\frac{\sum_i m_i\mathbf v_i}{M}$$

If external impulse is negligible, total momentum and therefore centre-of-mass velocity remain constant. Internal forces can change the individual velocities without changing the system's total momentum.

## 8. When can external impulse be neglected?

For a short collision or separation interval, compare the external impulse with the internal contact impulse or the momentum change being studied. Neglecting gravity's impulse may be reasonable in a very short horizontal collision, but not automatically in a long-duration event or a vertical motion problem.

## 9. Common mistakes

- Applying conservation to one body when the interacting bodies should be treated as a system.
- Forgetting external impulse.
- Using positive signs for velocities in opposite directions.
- Conserving kinetic energy in every collision; momentum conservation does not imply kinetic-energy conservation.
- Adding vector momentum magnitudes instead of components.

## 10. Practice

**A.** A 2 kg body moving at 6 m/s right collides and sticks to a stationary 4 kg body. Find their common velocity, assuming negligible external impulse.

$$2(6)+4(0)=(2+4)v$$

$$\boxed{v=2\text{ m/s right}}$$

**B.** A 3 kg body initially at rest separates into 1 kg and 2 kg parts. The 1 kg part moves at 8 m/s right. Find the other velocity.

$$0=1(8)+2v_2\Rightarrow\boxed{v_2=-4\text{ m/s}}$$

So the 2 kg part moves left at 4 m/s.

**C.** State the condition for conservation of system momentum.

**Answer:** The resultant external impulse on the selected system over the interval must be zero or negligible.

---
**Next:** Lesson 43 develops direct central impact, coefficient of restitution and post-impact velocities.