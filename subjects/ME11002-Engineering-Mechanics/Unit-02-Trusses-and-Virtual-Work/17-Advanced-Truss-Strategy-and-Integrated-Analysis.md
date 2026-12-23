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

## 3. Worked problem — a cut chosen to isolate a diagonal

A truss is supported at A and E. A section through three members isolates the left portion. On that portion:
- The support reaction at A is 12 kN upward.
- A 20 kN vertical downward load acts 2 m to the right of A.
- The cut crosses a horizontal member whose line of action is 3 m above A.
- The required diagonal member crosses the cut at a point 4 m to the right and 3 m above A.
- The third cut member is vertical through the same point as the diagonal.
- The horizontal cut member and vertical cut member intersect at the diagonal's cut point.

Find the diagonal force, assuming its tension direction points away from the cut section.

### Step 1: Check the geometry

The diagonal from A to its cut point has horizontal projection 4 m and vertical projection 3 m:

$$L=\sqrt{4^2+3^2}=5\text{ m}$$

Its direction components are $4/5$ horizontally and $3/5$ vertically.

### Step 2: Take moments about the intersection of the horizontal and vertical cut-member lines

The horizontal and vertical cut forces pass through this point, so their moments are zero.

The 12 kN reaction at A has a perpendicular horizontal distance of 4 m. Its moment is clockwise:

$$M_A=-12(4)=-48\text{ kN m}$$

The 20 kN downward load acts 2 m from A, while the moment centre is 4 m from A. Its horizontal separation is 2 m, and its moment is counterclockwise:

$$M_W=20(2)=40\text{ kN m}$$

The diagonal force passes through the moment centre too, so this chosen centre would eliminate it as well. Therefore this is **not** a useful moment centre for finding the diagonal.

### Step 3: Choose a better moment centre

Instead, take moments about the intersection of the horizontal cut-member line and the diagonal force line. The horizontal cut force and diagonal force now have zero moment. The vertical cut force remains.

This illustrates the key strategy: a moment centre must eliminate the other unknowns, not the member you are trying to find.

**Exam lesson:** Before calculating a moment equation, mark every unknown line of action and check which ones pass through the chosen centre. A beautifully written equation about the wrong point may contain no information about the target force.

## 4. Choosing between joints and sections

| Situation | Efficient approach |
|---|---|
| All member forces are required | Method of joints |
| One or two members near the middle are required | Method of sections |
| A zero-force member can be identified first | Inspect joints before either method |
| A section has three unknowns, two intersecting at one point | Take moments about their intersection to solve the third |
| A joint has only one or two unknowns | Method of joints |
| The cut would cross four unknown members | Choose another cut or solve some members first |

## 5. A useful consistency check

At a joint where two solved members and one unknown member meet, resolve all forces and verify:

$$\sum F_x=0,\qquad \sum F_y=0$$

For the whole truss, also verify:

$$\sum F_x=0,\qquad \sum F_y=0,\qquad \sum M_O=0$$

A member-force answer that satisfies one local equation but violates whole-truss equilibrium is not a valid solution.

## 6. Conceptual exam traps

**Trap 1: A zero-force member is structurally unnecessary.**

False. It may be required for stability or for another load case.

**Trap 2: Every section should cut exactly three members.**

False. A cut may cross one, two or three unknown members. The aim is to isolate the required forces with enough independent equations.

**Trap 3: A negative answer means the calculation failed.**

False. Under the tension-first convention, a negative result indicates compression.

**Trap 4: The shortest cut is always the best cut.**

False. Choose the cut that gives the simplest free body and useful moment centres.

## 7. Practice — choose the method

### Problem A

A truss has 24 members. The examiner asks for forces in all members.

**Answer:** Use method of joints after calculating reactions and identifying zero-force members.

### Problem B

A truss has 24 members. Only the force in one central diagonal is required. A cut can cross that diagonal and two other members.

**Answer:** Method of sections is likely more efficient.

### Problem C

A cut crosses three unknown members. Two unknown lines of action intersect at O. Which force can be isolated by taking moments about O?

**Answer:** The third member force, provided its moment arm about O is nonzero.

## 8. Before moving to virtual work

You should now be able to:
- Calculate support reactions.
- Identify zero-force members.
- Solve trusses by joints.
- Select sections efficiently.
- Use moments to eliminate unknown forces.
- Interpret tension and compression correctly.

---
**Next:** Principle of virtual work — the energy-based condition for equilibrium.
