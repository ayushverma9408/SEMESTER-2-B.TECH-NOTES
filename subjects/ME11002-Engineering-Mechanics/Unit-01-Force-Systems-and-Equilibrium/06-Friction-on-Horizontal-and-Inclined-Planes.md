# Lesson 06 — Friction on Horizontal and Inclined Planes

> **Problem-solving focus:** The most important step is not substitution. It is choosing axes along and perpendicular to the contact surface, then identifying the direction of impending motion.

## 1. Choose axes that simplify the FBD

For a block on an inclined plane, choose:
- x-axis parallel to the plane.
- y-axis perpendicular to the plane.

Resolve the weight $W=mg$ into:

$$W_{\parallel}=W\sin\theta$$

$$W_{\perp}=W\cos\theta$$

Here, $\theta$ is the angle the plane makes with the horizontal.

The normal reaction acts perpendicular to the plane. Friction acts along the plane.

## 2. Block on an inclined plane with no applied force

For a block at rest on a plane inclined at angle $\theta$:

$$N=W\cos\theta$$

The friction required to prevent sliding down is:

$$F=W\sin\theta$$

Static equilibrium is possible only if:

$$W\sin\theta\leq\mu_sW\cos\theta$$

or:

$$\tan\theta\leq\mu_s$$

At the angle of repose, equality holds.

## 3. Applied force parallel to the plane

### Case 1: impending motion up the plane

Friction acts down the plane.

$$N=W\cos\theta$$

At limiting equilibrium:

$$P=W\sin\theta+\mu_sW\cos\theta$$

### Case 2: impending motion down the plane

Friction acts up the plane. If a force $P$ acts up the plane and is just sufficient to prevent impending downward motion:

$$P+\mu_sW\cos\theta=W\sin\theta$$

Therefore:

$$P=W\sin\theta-\mu_sW\cos\theta$$

This value is meaningful as a positive applied force only when the right-hand side is positive. If it is negative, the block would not need an upward force to avoid downward sliding.

## 4. Applied force at an angle above the plane

Suppose a force $P$ pulls the block at an angle $\alpha$ above the plane, and the block is about to move up the plane.

Resolve the pull:
- Along the plane: $P\cos\alpha$ upward.
- Perpendicular to the plane: $P\sin\alpha$ away from the plane.

The normal reaction becomes:

$$N=W\cos\theta-P\sin\alpha$$

At impending upward motion, friction acts down the plane:

$$P\cos\alpha=W\sin\theta+\mu_sN$$

Substitute the normal reaction:

$$P\cos\alpha=W\sin\theta+\mu_s(W\cos\theta-P\sin\alpha)$$

Rearranging:

$$P=\frac{W(\sin\theta+\mu_s\cos\theta)}{\cos\alpha+\mu_s\sin\alpha}$$

**Important:** This formula assumes the pull is above the plane and impending motion is upward. A push into the plane changes the normal reaction and must be analysed separately.

## 5. Worked problem 1 — Check whether a block slides

A 400 N block rests on a plane inclined at $15^\circ$. The coefficient of static friction is 0.30. Determine whether it can remain at rest.

**Step 1: Components of weight**

$$W_{\parallel}=400\sin15^\circ=103.53\text{ N}$$

$$N=400\cos15^\circ=386.37\text{ N}$$

**Step 2: Maximum static friction**

$$F_{\max}=0.30(386.37)=115.91\text{ N}$$

The friction required is 103.53 N up the plane.

Since $103.53<115.91$, static equilibrium is possible.

**Key lesson:** The friction is 103.53 N, not 115.91 N. The block is not stated to be at impending motion.

## 6. Worked problem 2 — Pulling a block up a rough incline

A block weighs 600 N and rests on a plane inclined at $25^\circ$. The coefficient of static friction is 0.30. A force is applied at $15^\circ$ above the plane. Find the force required for impending upward motion.

Use:

$$P=\frac{W(\sin\theta+\mu_s\cos\theta)}{\cos\alpha+\mu_s\sin\alpha}$$

Substitute:

$$P=\frac{600(\sin25^\circ+0.30\cos25^\circ)}{\cos15^\circ+0.30\sin15^\circ}$$

$$P\approx399.3\text{ N}$$

Check the normal reaction:

$$N=600\cos25^\circ-399.3\sin15^\circ$$

$$N\approx440.4\text{ N}$$

Limiting friction:

$$F_{\max}=0.30(440.4)\approx132.1\text{ N}$$

Along the plane:

$$P\cos15^\circ\approx385.5\text{ N}$$

$$W\sin25^\circ+F_{\max}\approx253.6+132.1=385.7\text{ N}$$

The small difference is due to rounding. The force and friction balance.

## 7. Worked problem 3 — A force pushes into the plane

A block weighing $W$ is on a plane inclined at $\theta$. A force $P$ acts parallel to the plane and pushes the block up the plane. Find the limiting force for impending upward motion.

The force is parallel to the plane, so it does not alter the normal reaction:

$$N=W\cos\theta$$

Friction acts down the plane:

$$P=W\sin\theta+\mu_sW\cos\theta$$

The result is the same as the parallel pull case because the direction of the force relative to the plane is identical. What matters is the direction of its components, not whether the force is called a push or pull.

## 8. General method for inclined-plane questions

1. Draw the plane and isolated block.
2. Mark $\theta$ clearly.
3. Choose axes parallel and perpendicular to the plane.
4. Resolve weight and applied forces along these axes.
5. Decide the impending or actual relative motion.
6. Draw friction opposite that motion.
7. Find $N$ from the perpendicular equation.
8. Apply the correct friction condition.
9. Solve the parallel equation.
10. Check that $N$ is physically nonnegative and the assumed motion direction is consistent.

## 9. Common mistakes

- Using $N=W$ on an incline.
- Reversing $W\sin\theta$ and $W\cos\theta$.
- Assuming friction always acts down the plane.
- Forgetting that a force angled away from the plane reduces $N$.
- Using the formula for impending upward motion when the block is about to slide down.
- Failing to check whether the computed normal reaction is positive.

## 10. Challenging practice problems

### Problem A — Find the minimum coefficient

A block rests on a plane inclined at $28^\circ$. What is the minimum coefficient of static friction needed to prevent sliding?

**Solution**

At the limiting condition:

$$\mu_{s,\min}=\tan28^\circ\approx0.532$$

### Problem B — Impending upward motion

A 750 N block is on a $20^\circ$ incline. The coefficient of static friction is 0.25. A force parallel to the plane pulls it upward. Find the force for impending upward motion.

**Solution**

$$P=750(\sin20^\circ+0.25\cos20^\circ)$$

$$P\approx442.4\text{ N}$$

### Problem C — Is equilibrium possible?

A 500 N block is on a $30^\circ$ incline with $\mu_s=0.40$. No external force acts parallel to the plane. Can it remain at rest?

**Solution**

Required friction:

$$F=500\sin30^\circ=250\text{ N}$$

Maximum friction:

$$F_{\max}=0.40(500\cos30^\circ)=173.2\text{ N}$$

Since $250>173.2$, static equilibrium is impossible.

### Problem D — Conceptual variation

A block is about to move up an incline. If the pulling force is tilted farther away from the plane while its magnitude is kept fixed, what happens to the normal reaction?

**Answer:** The perpendicular component away from the plane increases, so the normal reaction decreases. This generally reduces the maximum available friction too.

## 11. Exam challenge — derive before substituting

A block of weight $W$ is on a rough plane at angle $\theta$. It is pulled by a force $P$ at angle $\alpha$ above the plane. It is just about to move upward.

1. Draw the FBD.
2. Write the normal equation.
3. Write the equation parallel to the plane.
4. Eliminate $N$.
5. Obtain:

$$P=\frac{W(\sin\theta+\mu_s\cos\theta)}{\cos\alpha+\mu_s\sin\alpha}$$

**What changes if the force acts below the plane?** Its perpendicular component pushes into the surface, so the normal reaction becomes $N=W\cos\theta+P\sin\alpha$. Re-derive rather than reusing the above formula.

---
**Next:** Wedges and connected-body friction problems.
