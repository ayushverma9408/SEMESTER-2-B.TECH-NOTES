# Lesson 53 — Unit I Advanced Equilibrium and Friction Drill

> Original, multi-step practice in force systems, equilibrium and friction. The emphasis is on modelling and checking assumptions.

## Problem 1 — Beam reactions under a point load and UDL

A simply supported beam AB is 4 m long. A 6 kN point load acts 1 m from A. A uniformly distributed load of 2 kN/m acts over the full span. Find the vertical reactions.

**Step 1: Replace the UDL by its resultant.**

Its magnitude is:

$$W=2(4)=8\text{ kN}$$

It acts at the midpoint, 2 m from A.

**Step 2: Apply moment equilibrium about A.**

$$\sum M_A=0:\quad 4R_B-6(1)-8(2)=0$$

$$R_B=\frac{22}{4}=\boxed{5.5\text{ kN}}$$

**Step 3: Apply vertical equilibrium.**

$$R_A+R_B-6-8=0$$

$$R_A=14-5.5=\boxed{8.5\text{ kN}}$$

**Check:** Reactions add to 14 kN, equal to the total downward load.

## Problem 2 — Inclined pull with friction

A 500 N block rests on a horizontal rough floor. It is pulled by a force P acting 30° above the horizontal. The coefficient of static friction is 0.30. Find P at impending motion and the normal reaction.

At impending motion, friction acts opposite the expected rightward motion and has magnitude $f=\mu_sN$.

Vertical equilibrium:

$$N+P\sin30^\circ-500=0$$

$$N=500-0.5P$$

Horizontal equilibrium:

$$P\cos30^\circ=f=\mu_sN$$

Substitute:

$$P(0.8660)=0.30(500-0.5P)$$

$$P(0.8660+0.15)=150$$

$$\boxed{P=147.64\text{ N}}$$

Then:

$$N=500-0.5(147.64)=\boxed{426.18\text{ N}}$$

Friction at the limiting condition is:

$$f=0.30(426.18)=127.85\text{ N}$$

## Problem 3 — Block on an incline: impending upward motion

A 200 N block is on a 30° rough incline. A force P acts parallel to the plane, up the incline. The coefficient of static friction is 0.25. Find P when the block is just about to move upward.

Normal reaction:

$$N=200\cos30^\circ=173.21\text{ N}$$

Since impending motion is upward, friction acts down the plane:

$$f=\mu_sN=0.25(173.21)=43.30\text{ N}$$

Equilibrium along the plane:

$$P-200\sin30^\circ-f=0$$

$$P=100+43.30$$

$$\boxed{P=143.30\text{ N}}$$

**Concept check:** If impending motion were downward, friction would reverse direction. Never assign friction direction from the diagram alone.

## Problem 4 — Belt friction

A flat belt wraps through 180° around a fixed drum. The coefficient of friction is 0.25. The slack-side tension is 400 N. Find the maximum tight-side tension at impending slip.

For a belt:

$$\frac{T_1}{T_2}=e^{\mu\theta}$$

Here $\theta=\pi$ radians, $T_2=400$ N:

$$T_1=400e^{0.25\pi}$$

$$\boxed{T_1\approx876.1\text{ N}}$$

The wrap angle must be in radians. Using 180 directly in the exponential is a unit error.

## Problem 5 — Rigid-body equilibrium strategy

A planar rigid body has three unknown support reactions. Explain a useful sequence for solving it.

1. Draw the complete FBD, replacing supports by their reaction components.
2. Choose a moment centre that eliminates as many unknown reactions as possible.
3. Use $\sum M=0$ to find a reaction or reaction combination.
4. Use $\sum F_x=0$ and $\sum F_y=0$ for the remaining unknowns.
5. Check whether the support arrangement is stable and whether the equations are independent.

For a planar rigid body:

$$\sum F_x=0,\qquad \sum F_y=0,\qquad \sum M_O=0$$

These three equations do not guarantee stability if the support geometry is unsuitable.

## Common examination traps

- Replacing a UDL by its resultant at the wrong location.
- Taking moments with inconsistent clockwise/counterclockwise signs.
- Forgetting that an angled pull changes the normal reaction.
- Setting static friction equal to $\mu_sN$ when the body is not at impending slip.
- Using degrees instead of radians in the capstan equation.

## Practice without looking

1. Repeat Problem 2 if the pull is 20° above horizontal and $\mu_s=0.20$.
2. A 3 m beam carries a 4 kN point load at its centre and a 1 kN/m UDL over its full length. Find reactions.
3. A belt wraps 120° around a drum with $\mu=0.3$. If slack tension is 250 N, find limiting tight tension.

**Answers:** 1. Use $P(\cos20^\circ+0.2\sin20^\circ)=100$; 2. $R_A=R_B=3.5$ kN; 3. $T_1=250e^{0.3(2\pi/3)}\approx477.4$ N.

---
**Next:** Lesson 54 combines truss analysis and virtual work.