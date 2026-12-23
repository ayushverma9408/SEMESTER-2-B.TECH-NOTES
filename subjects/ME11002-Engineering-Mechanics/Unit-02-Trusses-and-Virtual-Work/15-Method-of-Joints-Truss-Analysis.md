# Lesson 15 — Method of Joints for Truss Analysis

> **Core idea:** At every pin joint, all forces must balance. Since each ideal truss member is a two-force member, its force acts along the member axis.

## 1. What is the method of joints?

The **method of joints** finds member forces by isolating one joint at a time.

For each joint in a plane truss, apply:

$$\sum F_x=0,\qquad \sum F_y=0$$

There are two independent equations at each joint. Therefore, start at a joint with no more than two unknown member forces.

## 2. Tension-first sign convention

A convenient method is to assume every unknown member force is in tension:
- Draw the force arrow away from the joint.
- Solve the equilibrium equations.
- A positive answer means the assumed tension direction was correct.
- A negative answer means the member is in compression.

This is a sign convention, not a claim that all members are actually in tension.

## 3. Resolving an inclined member

For a member making angle $\theta$ with the positive horizontal:

$$F_x=F\cos\theta,\qquad F_y=F\sin\theta$$

If the member has horizontal projection $a$ and vertical projection $b$, its length is:

$$L=\sqrt{a^2+b^2}$$

Therefore:

$$\cos\theta=\frac{a}{L},\qquad \sin\theta=\frac{b}{L}$$

Using direction ratios often avoids calculating the angle explicitly.

## 4. Worked problem — symmetric triangular truss

A triangular truss has joints:
- A at $(0,0)$ m.
- B at $(4,0)$ m.
- C at $(2,3)$ m.

A is a pin support and B is a roller support. A 10 kN vertical downward load acts at C. Find all three member forces and identify tension or compression.

<AsyncImage query="symmetric triangular pin joint truss apex load 10 kN supports A B member labels AC BC AB engineering statics diagram" aspectRatio="16:9" fit="contain"/>

### Step 1: Geometry

Each inclined member has horizontal projection 2 m and vertical projection 3 m.

$$L=\sqrt{2^2+3^2}=\sqrt{13}\text{ m}$$

Thus:

$$\cos\theta=\frac{2}{\sqrt{13}},\qquad \sin\theta=\frac{3}{\sqrt{13}}$$

### Step 2: Support reactions

By symmetry:

$$A_y=B_y=5\text{ kN}$$

There is no horizontal external load:

$$A_x=0$$

### Step 3: Joint C

Assume both inclined members are in tension, so their forces act away from C. Let their magnitudes be $F_{AC}$ and $F_{BC}$.

Horizontal equilibrium:

$$-\frac{2}{\sqrt{13}}F_{AC}+\frac{2}{\sqrt{13}}F_{BC}=0$$

Therefore:

$$F_{AC}=F_{BC}=F$$

Vertical equilibrium:

$$-\frac{3}{\sqrt{13}}F-\frac{3}{\sqrt{13}}F-10=0$$

$$F=-\frac{10\sqrt{13}}{6}$$

$$F=-\frac{5\sqrt{13}}{3}\approx-6.01\text{ kN}$$

The negative sign means both inclined members are in **compression**.

So:

$$F_{AC}=F_{BC}=6.01\text{ kN (compression)}$$

### Step 4: Joint A

At A, the upward support reaction is 5 kN. The compression in AC pushes the joint down and left.

Horizontal equilibrium gives the bottom member force:

$$F_{AB}=\frac{2}{\sqrt{13}}(6.01)$$

$$F_{AB}=\frac{10}{3}=3.33\text{ kN}$$

The force is directed away from joint A along AB, so AB is in **tension**.

Vertical equilibrium check:

$$5-\frac{3}{\sqrt{13}}(6.01)\approx0$$

The equations balance.

### Final member forces

| Member | Force | Nature |
|---|---:|---|
| AC | 6.01 kN | Compression |
| BC | 6.01 kN | Compression |
| AB | 3.33 kN | Tension |

## 5. Why the order of joints matters

At the apex C, there are exactly two unknown member forces. This makes it a good starting joint.

If you begin at a joint with three or more unknown member forces, the two planar equilibrium equations are not enough to solve them immediately.

A reliable sequence is:
1. Find support reactions from whole-truss equilibrium.
2. Identify zero-force members.
3. Choose a joint with at most two unknown member forces.
4. Solve its two equations.
5. Move to an adjacent joint whose unknowns are now reduced.
6. Continue until the required member forces are known.

## 6. Common mistakes

- Forgetting to resolve diagonal member forces into horizontal and vertical components.
- Using the wrong projection in sine or cosine.
- Assuming a negative force is an error instead of interpreting it as compression.
- Starting at a joint with too many unknowns.
- Mixing support reactions and member forces in the same direction convention.
- Rounding direction ratios too early.

## 7. Challenging practice

### Problem A

A member has horizontal projection 5 m and vertical projection 12 m. Find its length and direction ratios.

**Solution:**

$$L=\sqrt{5^2+12^2}=13\text{ m}$$

$$\cos\theta=\frac{5}{13},\qquad \sin\theta=\frac{12}{13}$$

### Problem B

At a joint, two unknown members are perpendicular. A 6 kN external force acts horizontally to the right. What does horizontal equilibrium tell you about the horizontal member if the other member is vertical?

**Answer:** The horizontal member must provide a 6 kN force to the left on the joint. Its tension/compression nature depends on the direction assumed in the FBD.

### Problem C

Why is a negative member force not a negative physical magnitude?

**Answer:** It indicates that the actual force direction is opposite to the assumed tension arrow. The magnitude is the absolute value, and the member is in compression.

## 8. Quick exam checklist

- Whole-truss reactions first.
- Mark zero-force members.
- Draw one joint FBD at a time.
- Assume unknown members in tension.
- Use direction ratios.
- Solve no more than two unknowns at a time.
- Interpret negative answers as compression.
- Check force balance at each solved joint.

---
**Next:** Method of sections — finding selected member forces without solving every joint.
