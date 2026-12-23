# Lesson 57 — Unit I: Ladder and Multi-Contact Friction Challenge

> The central difficulty in friction problems is not the formula $f=\mu N$. It is identifying the impending motion, the correct contact forces and the body about which moments should be taken.

## Problem 1 — Ladder against a smooth wall

A uniform 5 m ladder rests against a smooth vertical wall. Its foot is 3 m from the wall and its top is 4 m above the floor. The ladder weighs 200 N. A person weighing 600 N stands 3 m along the ladder measured from its foot. Find the minimum coefficient of static friction required at the floor to prevent slipping.

### Step 1: Draw the FBD and identify reactions

At the smooth wall, the reaction is horizontal only; call it $H$.

At the floor:
- Normal reaction $N$ acts vertically upward.
- Friction $F$ acts towards the wall, opposing the foot's tendency to move away from the wall.

The ladder is a 3-4-5 triangle, so its midpoint is 1.5 m horizontally from the foot. The person's horizontal distance from the foot is:

$$x_P=3\left(\frac{3}{5}\right)=1.8\text{ m}$$

### Step 2: Vertical equilibrium

$$N-200-600=0$$

$$\boxed{N=800\text{ N}}$$

### Step 3: Moments about the foot

The wall reaction has a 4 m perpendicular moment arm.

$$4H-200(1.5)-600(1.8)=0$$

$$4H=300+1080=1380$$

$$\boxed{H=345\text{ N}}$$

Horizontal equilibrium gives $F=H=345$ N.

### Step 4: Limiting friction condition

At the minimum coefficient needed:

$$F=\mu_{s,\min}N$$

$$\mu_{s,\min}=\frac{345}{800}$$

$$\boxed{\mu_{s,\min}=0.4313}$$

If the actual coefficient is lower, the assumed static equilibrium cannot be maintained.

## Problem 2 — A block pulled at an angle

A 500 N block is on a horizontal surface. A force P is applied at 30° above horizontal. The coefficient of static friction is 0.30. Determine the force needed for impending motion.

Vertical equilibrium gives:

$$N=500-P\sin30^\circ$$

At impending rightward motion:

$$P\cos30^\circ=0.30N$$

Therefore:

$$P(0.8660)=0.30(500-0.5P)$$

$$\boxed{P=147.64\text{ N}}$$

Then $N=426.18$ N. Notice that the upward component of P reduces the normal reaction and therefore reduces the limiting friction.

## Problem 3 — How to solve a multi-contact system

For two blocks in contact:
1. Draw one FBD for each block.
2. Mark the action-reaction pair at the common interface.
3. Do not assume the friction forces at different interfaces are equal.
4. Write equilibrium for each block separately.
5. Apply $|f_i|\leq\mu_iN_i$ at each interface.
6. Only set $|f_i|=\mu_iN_i$ at a contact known to be at impending slip.

A system can have one contact at limiting friction while another contact remains below its limit.

## Hard practice

1. A 4 m uniform ladder weighs 180 N and rests against a smooth wall. Its foot is 2.4 m from the wall. A 600 N person stands 2 m along the ladder from the foot. Find the minimum floor coefficient.
2. A 400 N block is pulled at 25° above horizontal. If $\mu_s=0.25$, find P at impending motion and the normal reaction.
3. Explain why a smooth wall does not mean the ladder has no horizontal reaction.

**Answers:** 1. Geometry gives height 3.2 m. Taking moments about the foot, $H(3.2)=180(1.2)+600(1.2)$, so $H=292.5$ N; $N=780$ N and $\mu_{min}=0.375$. 2. Use $P(\cos25^\circ)=0.25(400-P\sin25^\circ)$, giving $P\approx93.6$ N and $N\approx360.4$ N. 3. Smooth means zero tangential contact force, not zero normal reaction.

## Exam checklist

- State which way the ladder or block would move without friction.
- Draw each contact reaction on the correct body.
- Use moments to remove unknowns strategically.
- Verify that the required friction does not exceed its limiting value.

---
**Next:** Lesson 58 uses a non-symmetric truss to practise joints and support reactions.