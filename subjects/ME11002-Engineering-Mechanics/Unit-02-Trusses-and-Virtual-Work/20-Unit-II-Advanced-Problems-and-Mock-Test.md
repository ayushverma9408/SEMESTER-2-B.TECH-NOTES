# Lesson 20 — Unit II Advanced Problems and Mock Test

> **Coverage:** Truss assumptions, support reactions, zero-force members, method of joints, method of sections and principle of virtual work.

This lesson combines the methods from Lessons 13–19. The problems are original practice questions, not reproduced textbook exercises.

## Part A — Concept and method selection

### Question 1 — 2 marks

A plane truss has 9 joints, 15 members and 3 external reaction components. Evaluate $m+r-2j$. What does the result tell you?

**Solution:**

$$m+r-2j=15+3-2(9)=0$$

The count is consistent with a statically determinate plane truss, but it does not by itself prove geometric stability.

### Question 2 — 2 marks

At an unloaded joint, three members meet. Two are collinear. Which member is a zero-force member?

**Solution:** The third, non-collinear member is a zero-force member, provided no external load or support reaction acts at that joint.

### Question 3 — 2 marks

A section cuts three unknown members. Two cut-member lines of action intersect at O. Which equilibrium equation is most useful first?

**Solution:** Take moments about O. The two forces whose lines pass through O have zero moment, allowing the third member force to be isolated if it has a nonzero moment arm.

## Part B — Numerical problems

### Question 4 — Support reactions (4 marks)

A simply supported truss has a span of 10 m. Downward loads of 8 kN and 12 kN act at 2 m and 7 m from the left support A. Find the vertical reactions.

**Solution:**

Let the reactions be $A_y$ and $B_y$.

Taking moments about A:

$$10B_y-8(2)-12(7)=0$$

$$10B_y=100$$

$$B_y=10\text{ kN}$$

Vertical equilibrium:

$$A_y+B_y-8-12=0$$

$$A_y=10\text{ kN}$$

**Answer:** $A_y=10$ kN upward and $B_y=10$ kN upward.

### Question 5 — Method of joints (5 marks)

A symmetric triangular truss has a 6 m horizontal base and a 4 m height. A vertical downward load of 12 kN acts at the apex. The base joints are supported by a pin and a roller. Find the two inclined member forces and the bottom chord force.

**Solution:**

By symmetry:

$$A_y=B_y=6\text{ kN},\qquad A_x=0$$

For either inclined member:

$$L=\sqrt{3^2+4^2}=5\text{ m}$$

Thus the horizontal and vertical direction ratios are $3/5$ and $4/5$.

At the apex, symmetry gives equal inclined member forces $F$.

Vertical equilibrium:

$$2F\left(\frac45\right)+12=0$$

$$F=-7.5\text{ kN}$$

The negative sign under the tension-first convention means compression.

At a base joint, horizontal equilibrium gives:

$$F_{\text{bottom}}=7.5\left(\frac35\right)=4.5\text{ kN}$$

**Answer:** Both inclined members carry 7.5 kN compression; the bottom chord carries 4.5 kN tension.

### Question 6 — Method of sections (5 marks)

A section through three members has two unknown member-force lines intersecting at O. The third unknown member is horizontal and its perpendicular distance from O is 2 m. The known external forces on the chosen section produce a net counterclockwise moment of 18 kN m about O. Find the third member force, using a sign convention in which its assumed direction produces a clockwise moment.

**Solution:**

Taking counterclockwise moments as positive:

$$18-2F=0$$

$$F=9\text{ kN}$$

The positive value means the assumed direction is correct. The member is in tension if the assumed cut-force arrow was drawn away from the section.

### Question 7 — Virtual work on a lever (4 marks)

A 450 N downward load acts 0.2 m to the right of pivot O. An upward effort $P$ acts 0.9 m to the right of O. Find $P$ using virtual work.

**Solution:**

For a small clockwise rotation $\delta\theta$, both points move downward; the vertical displacement magnitudes are $0.2\delta\theta$ and $0.9\delta\theta$.

$$450(0.2\delta\theta)-P(0.9\delta\theta)=0$$

$$P=\frac{90}{0.9}=100\text{ N}$$

### Question 8 — Movable pulley (4 marks)

An ideal single movable pulley supports a 720 N load. The pulley is supported by two segments of the same light inextensible string. Find the effort and state the displacement ratio.

**Solution:**

Let the load rise by $\delta y$. The free end moves by $2\delta y$.

$$P(2\delta y)-720(\delta y)=0$$

$$P=360\text{ N}$$

The free-end displacement is twice the load displacement. The ideal effort-to-load ratio is 1:2.

## Part C — Reasoning and error analysis

### Question 9 — 2 marks

A student obtains $-14$ kN for a member after assuming tension. What should be reported?

**Solution:** The member carries 14 kN compression. The negative sign indicates that the actual force direction is opposite to the assumed tension arrow.

### Question 10 — 2 marks

A smooth block moves virtually along a horizontal floor. Does the floor's normal reaction do virtual work?

**Solution:** No. The normal reaction is vertical and the permitted virtual displacement is horizontal, so the dot product is zero.

## Part D — One integrated challenge

### Question 11 — 8 marks

A simply supported truss has a 12 m span. A 15 kN downward load acts 4 m from the left support A and a 9 kN downward load acts 9 m from A.

1. Find the support reactions.
2. Explain why support reactions must be calculated before starting the method of joints.
3. State two checks that can be used to validate member-force results.

**Solution:**

Let the vertical reactions be $A_y$ and $B_y$. There is no horizontal external load, so $A_x=0$.

Taking moments about A:

$$12B_y-15(4)-9(9)=0$$

$$12B_y=141$$

$$B_y=11.75\text{ kN}$$

Vertical equilibrium:

$$A_y+11.75-15-9=0$$

$$A_y=12.25\text{ kN}$$

**Why reactions first?** The reactions are external forces acting at the truss joints. Joint equations contain these reactions, so they must be known or included as unknowns before solving member forces.

**Validation checks:**
- Check $\sum F_x=0$ and $\sum F_y=0$ at each solved joint.
- Check whole-truss force and moment equilibrium.
- Compare a member found by joints with a section calculation where possible.

## Quick formula sheet

| Topic | Key relation |
|---|---|
| Whole-truss equilibrium | $\sum F_x=0,\ \sum F_y=0,\ \sum M_O=0$ |
| Plane-truss count | $m+r=2j$ is a count check, not a stability proof |
| Member components | $F_x=F(a/L),\ F_y=F(b/L)$ |
| Method of joints | $\sum F_x=0,\ \sum F_y=0$ at each joint |
| Method of sections | $\sum F_x=0,\ \sum F_y=0,\ \sum M_O=0$ on one cut part |
| Virtual work | $\sum \vec F_i\cdot\delta\vec r_i+\sum M_j\delta\theta_j=0$ |
| Ideal movable pulley | Free-end displacement = 2 × load displacement |

## Final exam checklist

- [ ] Whole-truss FBD and support reactions.
- [ ] Zero-force member inspection.
- [ ] Correct direction ratios for diagonal members.
- [ ] Tension-first convention and compression interpretation.
- [ ] Efficient joint or section selection.
- [ ] Correct moment arms and signs.
- [ ] Admissible virtual displacement.
- [ ] String/link displacement constraints.
- [ ] Positive, negative and zero virtual-work contributions.
- [ ] Final units and equilibrium checks.

**Unit II core methods are now introduced.** Revisit the worked examples and practise drawing each FBD independently before looking at the solution.
