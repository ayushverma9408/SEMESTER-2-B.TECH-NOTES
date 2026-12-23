# Lesson 17 — Advanced Truss Strategy and Integrated Analysis

> **Goal:** Choose the shortest reliable route to a requested member force. Advanced truss questions often test the choice of joint, section and moment centre more than lengthy algebra.

## 1. A truss problem is a sequence of decisions

A reliable solution usually follows this order:

1. Read the geometry and identify the joints and members.
2. Draw the complete-truss free-body diagram.
3. Calculate support reactions.
4. Inspect for zero-force members.
5. Decide whether the question needs the method of joints, sections, or both.
6. Use a useful moment centre to eliminate unknowns.
7. Verify the final member forces at another joint or section.

Do not begin by writing equations at an arbitrary joint. First ask: **Which isolated part gives the fewest unknowns?**

## 2. Direction ratios are often better than angles

Suppose a diagonal member has horizontal projection $a$ and vertical projection $b$. Its length is:

$$L=\sqrt{a^2+b^2}$$

The unit direction components are:

$$\cos\theta=\frac{a}{L},\qquad \sin\theta=\frac{b}{L}$$

A member force $F$ therefore has components:

$$F_x=F\frac{a}{L},\qquad F_y=F\frac{b}{L}$$

Use signs according to the direction of the force arrow in the FBD. This avoids angle-rounding errors.

## 3. The moment-centre strategy in a section

Suppose a cut crosses three unknown member forces $F_1,F_2,F_3$. The lines of action of $F_1$ and $F_2$ intersect at point O, while the line of action of $F_3$ does not pass through O.

Taking moments about O:

$$\sum M_O=0$$

eliminates $F_1$ and $F_2$, because each has zero moment about O. The equation can then be used to find $F_3$, provided its perpendicular distance from O is nonzero.

**Important:** If all three cut-member lines pass through O, the moment equation eliminates all three unknowns. It cannot determine any of them. Choose a different section or use force equilibrium and another joint.

## 4. Worked strategy example — choose the right moment centre

A section of a truss contains three unknown cut-member forces:
- $F_1$ is horizontal.
- $F_2$ is vertical.
- $F_3$ is inclined.

The horizontal and vertical lines intersect at O. The inclined line does not pass through O. The known external forces on the isolated section produce a net moment of 24 kN m counterclockwise about O. The perpendicular distance from O to the line of action of $F_3$ is 2 m.

Assume the positive direction of $F_3$ produces a clockwise moment about O.

Taking counterclockwise moments as positive:

$$24-2F_3=0$$

$$\boxed{F_3=12\text{ kN}}$$

The positive answer confirms the assumed direction. If the assumed cut arrow was drawn away from the isolated section, the member is in tension.

The remaining two member forces can then be found from:

$$\sum F_x=0,\qquad \sum F_y=0$$

## 5. Choosing between joints and sections

| Situation | Efficient approach |
|---|---|
| All member forces are required | Method of joints |
| One or two members near the middle are required | Method of sections |
| A zero-force member can be identified first | Inspect joints before either method |
| A section has three unknowns, two intersecting at one point | Take moments about their intersection to solve the third |
| A joint has only one or two unknowns | Method of joints |
| The cut would cross four unknown members | Choose another cut or solve some members first |

## 6. A useful consistency check

At a joint where two solved members and one unknown member meet, resolve all forces and verify:

$$\sum F_x=0,\qquad \sum F_y=0$$

For the whole truss, also verify:

$$\sum F_x=0,\qquad \sum F_y=0,\qquad \sum M_O=0$$

A member-force answer that satisfies one local equation but violates whole-truss equilibrium is not a valid solution.

## 7. Conceptual exam traps

**Trap 1: A zero-force member is structurally unnecessary.**

False. It may be required for stability or for another load case.

**Trap 2: Every section should cut exactly three members.**

False. A cut may cross one, two or three unknown member forces. The aim is to isolate the required forces with enough independent equations.

**Trap 3: A negative answer means the calculation failed.**

False. Under the tension-first convention, a negative result indicates compression.

**Trap 4: The shortest cut is always the best cut.**

False. Choose the cut that gives the simplest free body and useful moment centres.

## 8. Practice — choose the method

### Problem A

A truss has 24 members. The examiner asks for forces in all members.

**Answer:** Use method of joints after calculating reactions and identifying zero-force members.

### Problem B

A truss has 24 members. Only the force in one central diagonal is required. A cut can cross that diagonal and two other members.

**Answer:** Method of sections is likely more efficient.

### Problem C

A cut crosses three unknown members. Two unknown lines of action intersect at O. Which force can be isolated by taking moments about O?

**Answer:** The third member force, provided its line of action does not pass through O and its perpendicular distance is nonzero.

## 9. Before moving to virtual work

You should now be able to:
- Calculate support reactions.
- Identify zero-force members.
- Solve trusses by joints.
- Select sections efficiently.
- Use moments to eliminate unknown forces.
- Interpret tension and compression correctly.

---
**Next:** Principle of virtual work — the energy-based condition for equilibrium.
