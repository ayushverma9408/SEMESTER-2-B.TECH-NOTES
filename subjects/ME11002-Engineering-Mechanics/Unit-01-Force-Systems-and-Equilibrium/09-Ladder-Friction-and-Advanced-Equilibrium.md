# Lesson 09 — Ladder Friction and Advanced Equilibrium

> **Challenge level:** A ladder is a rigid body with two contact points. The friction directions at the floor and wall must be decided from the *possible motion of each end*, not guessed from the ladder's slope.

## 1. Why ladder problems are difficult

A ladder leaning against a wall can slip at both ends:
- The lower end may move away from the wall.
- The upper end may move downward along the wall.

At impending slip, friction at each contact acts opposite that contact's impending relative motion.

For a ladder in a vertical plane, draw one FBD containing:
- Ladder weight, acting at its centre of gravity.
- Applied loads, at their specified positions.
- Floor normal reaction, vertically upward.
- Floor friction, horizontally.
- Wall normal reaction, horizontally.
- Wall friction, vertically.

Do not assume the wall is rough unless the question says so.

## 2. Smooth wall, rough floor

If the wall is smooth, it cannot exert a vertical friction force. The reactions are:
- Floor normal $N_A$ upward.
- Floor friction $F_A$ horizontal.
- Wall normal $N_B$ horizontal.

If the ladder is in equilibrium:

$$\sum F_x=0,\qquad \sum F_y=0,\qquad \sum M_A=0$$

If the ladder is about to slip, the floor friction reaches:

$$F_A=\mu_A N_A$$

The direction of $F_A$ is toward the wall if the foot tends to slide away from the wall.

## 3. Worked problem — ladder against a smooth wall

A uniform 5 m ladder weighing 200 N rests against a smooth vertical wall. Its foot is 3 m from the wall, so the top is 4 m above the floor. The floor coefficient of static friction is 0.30. A person weighing 600 N stands 4 m along the ladder from its foot. Determine whether equilibrium is possible.

### Step 1: Geometry

The ladder forms a 3-4-5 triangle.

For a distance $s$ measured along the ladder:
- Horizontal coordinate is $(3/5)s$.
- Vertical coordinate is $(4/5)s$.

The ladder's centre is 2.5 m along it, so its horizontal distance from the foot is 1.5 m.

The person is 4 m along it, so the horizontal distance is 2.4 m.

### Step 2: Vertical equilibrium

The wall is smooth, so it has no vertical reaction.

$$N_A=200+600=800\text{ N}$$

### Step 3: Moments about the foot A

The wall reaction $N_B$ acts at a height of 4 m. The weights act vertically, so their moment arms are their horizontal distances.

Taking counterclockwise positive:

$$4N_B-200(1.5)-600(2.4)=0$$

$$N_B=\frac{300+1440}{4}=435\text{ N}$$

### Step 4: Horizontal equilibrium

$$F_A=N_B=435\text{ N}$$

The available maximum floor friction is:

$$F_{A,\max}=0.30(800)=240\text{ N}$$

Since $435>240$, the floor cannot provide enough friction.

**Conclusion:** The ladder cannot remain at rest under the stated conditions. It is not valid to report the equilibrium reactions as a feasible static state because the required friction exceeds its limit.

## 4. General ladder method

For a ladder with a smooth wall and rough floor:

1. Draw the geometry and mark the ladder angle.
2. Put the ladder weight at its centre of gravity.
3. Mark every external load and its distance along the ladder.
4. Draw the wall normal and floor normal.
5. Decide the foot's likely motion and draw floor friction.
6. Take moments about the foot to find the wall reaction.
7. Use horizontal and vertical equilibrium.
8. Compare required friction with $\mu N$.

Taking moments about the foot is usually efficient because the two floor reactions pass through that point.

## 5. When both wall and floor are rough

If both contacts are rough, the FBD has four reaction components:
- Floor normal and floor friction.
- Wall normal and wall friction.

For impending motion with the foot moving away from the wall and the top moving down:
- Floor friction acts toward the wall.
- Wall friction acts upward.

At limiting slip at both contacts:

$$F_A=\mu_A N_A,\qquad F_B=\mu_B N_B$$

The three planar equilibrium equations can be used with these two limiting relations. This is a more involved system; confirm that the assumed impending motion is physically consistent with the solved reactions.

## 6. A useful conceptual distinction

**Equilibrium does not automatically mean limiting equilibrium.**

If the question says only "the ladder is at rest", the friction forces are unknown values satisfying:

$$|F_A|\leq\mu_A N_A,\qquad |F_B|\leq\mu_B N_B$$

Use equality only when the corresponding contact is at impending slip.

## 7. Advanced practice

### Problem A

A uniform 4 m ladder weighing 160 N rests against a smooth wall. Its foot is 2.4 m from the wall. Find the minimum coefficient of friction at the floor for equilibrium when no other load is present.

**Solution**

The geometry is a 2.4-3.2-4 triangle. The ladder centre is halfway along, so its horizontal distance from the foot is 1.2 m.

Taking moments about the foot:

$$3.2N_B=160(1.2)$$

$$N_B=60\text{ N}$$

Horizontal equilibrium gives $F_A=60$ N; vertical equilibrium gives $N_A=160$ N.

At the limiting condition:

$$\mu_{\min}=\frac{60}{160}=0.375$$

### Problem B — Conceptual

If a person climbs higher on a ladder against a smooth wall, what happens to the wall reaction, all else unchanged?

**Answer:** The person's weight has a larger horizontal moment arm about the foot, so the wall reaction must increase to balance the larger clockwise moment.

### Problem C — Assumption check

A ladder calculation gives $F_A=90$ N, $N_A=300$ N and $\mu_A=0.20$. Is static equilibrium possible?

**Answer:** No. The maximum friction is 60 N, less than the required 90 N.

## 8. Exam traps

- Using the ladder length as the moment arm for a vertical weight.
- Forgetting that a smooth wall has no friction.
- Assuming the ladder weight acts at the top.
- Applying $F=\mu N$ before establishing impending slip.
- Failing to test the friction inequality after solving the equilibrium equations.

---
**Next:** Multi-body friction — blocks stacked together and contact-by-contact reasoning.
