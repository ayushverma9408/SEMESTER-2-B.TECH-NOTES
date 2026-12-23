# Lesson 14 — Zero-Force Members and Truss Inspection

> **Core skill:** A zero-force member carries no axial force for the particular loading case being analysed. Recognising one can remove unnecessary unknowns from a long truss calculation.

## 1. What is a zero-force member?

A **zero-force member** is a truss member whose axial force is zero under the given loading and support conditions.

It does not mean the member is useless. It may:
- Stabilise the truss.
- Maintain its shape.
- Carry load under a different loading arrangement.
- Reduce the unsupported length of another member.

Never remove a member permanently just because its force is zero in one load case.

## 2. Rule 1 — two non-collinear members at an unloaded joint

If a joint has only two non-collinear members connected to it, and there is no external load or support reaction at that joint, both member forces are zero.

<AsyncImage query="zero force member truss two non collinear members unloaded joint diagram" aspectRatio="16:9" fit="contain"/>

Why?

At the joint, there are only two unknown member forces in different directions. For their vector sum to be zero, each must be zero.

Mathematically:

$$\sum F_x=0,\qquad \sum F_y=0$$

Two non-parallel force vectors cannot cancel unless both have zero magnitude.

## 3. Rule 2 — three members, two collinear, unloaded joint

If three members meet at a joint, two are collinear, and there is no external load or support reaction at that joint, the third non-collinear member is a zero-force member.

<AsyncImage query="zero force member truss three members two collinear unloaded joint labeled diagram" aspectRatio="16:9" fit="contain"/>

The two collinear member forces can balance each other along their common line. There is no other force to balance the perpendicular component, so the third member's force must be zero.

## 4. Worked example — identify zero-force members

Consider a truss joint J connected to:
- Member JA, horizontal to the left.
- Member JB, horizontal to the right.
- Member JC, vertical upward.

There is no external load or support reaction at J.

The two horizontal members are collinear. The vertical member is not.

From vertical equilibrium:

$$\sum F_y=0\Rightarrow F_{JC}=0$$

From horizontal equilibrium, the horizontal member forces are equal in magnitude and opposite in direction:

$$F_{JA}=F_{JB}$$

**Conclusion:** JC is a zero-force member. The horizontal members may still carry nonzero force.

## 5. A second example — two-member unloaded joint

Joint K connects only members KL and KM, which are not collinear. There is no external load or support reaction at K.

Equilibrium requires:

$$F_{KL}=0,\qquad F_{KM}=0$$

Both members are zero-force members for this loading case.

## 6. A step-by-step inspection strategy

Use this sequence before solving a large truss:

1. Look for unloaded joints with only two non-collinear members.
2. Mark both members as zero-force members.
3. Look for unloaded joints with three members, two of which are collinear.
4. Mark the third member as zero.
5. Re-inspect the neighbouring joints after removing the known zero forces from the equations.
6. Repeat until no further rule applies.
7. Analyse the remaining members using method of joints or sections.

This repeated inspection can reveal zero-force members that were not obvious in the original truss.

## 7. Important exceptions and traps

The rules require an **unloaded joint**. If a joint has an external force, support reaction or applied couple, do not apply the simple rules without analysing equilibrium.

Also:
- A member can be zero under one load case and nonzero under another.
- Two members being collinear does not make either one zero.
- A zero-force member can still be essential for structural stability.
- Do not confuse a zero-force member with a member that is in compression.

## 8. Challenging practice

### Problem A

At an unloaded joint, two members meet at an angle of $60^\circ$. What are their forces?

**Answer:** Both are zero-force members because the two directions are non-collinear and no third force acts at the joint.

### Problem B

Three members meet at an unloaded joint. Members 1 and 2 lie along the same straight line; member 3 is perpendicular to them. Which member is zero?

**Answer:** Member 3.

### Problem C

A joint has two collinear members and a third non-collinear member. A 5 kN vertical load acts at that joint. Can the third member automatically be declared zero?

**Answer:** No. The external load changes the equilibrium equations. The third member may be needed to balance the load.

### Problem D

A zero-force diagonal is identified in a roof truss under a symmetric vertical loading. Can it be removed from the actual structure?

**Answer:** No. It may be needed for stability or for a different loading case such as wind or an asymmetric load.

## 9. Exam method

In a long truss question, write the zero-force member rules at the top of your rough work. Mark zero members on the diagram before calculating reactions or joint forces. This reduces algebra and helps avoid solving unnecessary simultaneous equations.

---
**Next:** Method of joints — systematic calculation of every member force.
