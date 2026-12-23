# Lesson 13 — Truss Fundamentals and Support Reactions

> **Unit II · Trusses and Virtual Work**
>
> Start every truss problem by understanding the structure, its supports and the external loads. Member-force calculations come only after the whole-truss equilibrium is established.

## 1. What is a truss?

A **truss** is an assembly of straight, slender members connected at their ends, usually by ideal pin joints. A plane truss carries loads in one plane.

The joints are called **nodes**. The straight pieces connecting nodes are **members**.

A simple roof truss or bridge truss transfers loads through axial forces in its members:
- **Tension:** a member is pulled and tends to elongate.
- **Compression:** a member is pushed and tends to shorten.

In the ideal pin-jointed model, members are two-force members. Their end forces act along the member axis.

<AsyncImage query="engineering statics simple pin jointed triangular plane truss labeled members joints diagram" aspectRatio="16:9" fit="contain"/>

## 2. Ideal assumptions used in elementary truss analysis

Unless a question says otherwise, the standard ideal truss model assumes:

1. Members are straight and connected by frictionless pins.
2. External loads and support reactions act at joints.
3. Member self-weight is negligible, or is replaced by equivalent joint loads.
4. Each member carries only axial tension or compression.
5. The truss and its loading are planar for a plane-truss problem.

**Why do these assumptions matter?**

If a member is loaded only at its two ends, with no intermediate load or couple, equilibrium requires the two end forces to be equal, opposite and collinear. That is why the member force acts along its axis.

If a load acts in the middle of a member, the member may also experience bending; the simple two-force-member model is no longer sufficient for that member.

## 3. Common support types in a plane truss

<AsyncImage query="2D statics support symbols pin roller fixed support reaction diagram" aspectRatio="16:9" fit="contain"/>

| Support | Reaction components in 2D |
|---|---|
| Roller on a horizontal surface | One vertical reaction |
| Pin or hinge | Horizontal and vertical reactions |
| Fixed support | Horizontal reaction, vertical reaction and a moment |

A pin does not resist a couple in the ideal 2D model. A roller supplies a reaction normal to its supporting surface.

## 4. Whole-truss equilibrium comes first

For a plane structure in static equilibrium:

$$\sum F_x=0,\qquad \sum F_y=0,\qquad \sum M_O=0$$

Here:
- $\sum F_x=0$: all horizontal forces balance.
- $\sum F_y=0$: all vertical forces balance.
- $\sum M_O=0$: clockwise and counterclockwise moments about point O balance.

For support reactions, treat the complete truss as one rigid body. Internal member forces cancel in equal-and-opposite pairs and do not appear in the whole-truss FBD.

## 5. Worked problem — reactions of a simply supported truss

A plane truss is supported by a pin at A and a roller at B. The horizontal distance AB is 6 m. Vertical downward loads of 10 kN and 20 kN act at joints 2 m and 5 m from A, respectively. Find the support reactions.

### Step 1: Identify unknown reactions

At A (pin): $A_x$ and $A_y$.

At B (roller): $B_y$.

There are no horizontal external loads, so:

$$\sum F_x=0\Rightarrow A_x=0$$

### Step 2: Take moments about A

Take counterclockwise moments as positive:

$$6B_y-10(2)-20(5)=0$$

$$6B_y=120$$

$$B_y=20\text{ kN}$$

### Step 3: Use vertical equilibrium

$$A_y+B_y-10-20=0$$

$$A_y=10\text{ kN}$$

**Answer:**

$$A_x=0,\qquad A_y=10\text{ kN},\qquad B_y=20\text{ kN}$$

### Step 4: Check

Upward reaction total:

$$10+20=30\text{ kN}$$

Downward load total:

$$10+20=30\text{ kN}$$

The vertical force balance is satisfied.

## 6. Determinacy and stability: an important warning

For a common, stable, pin-jointed plane truss, the count:

$$m+r=2j$$

is a useful determinacy check, where:
- $m$ = number of members.
- $r$ = number of external reaction components.
- $j$ = number of joints.

If $m+r=2j$, the truss may be statically determinate. If the counts differ, it is generally either statically indeterminate or deficient.

**But the count alone is not proof of stability.** A geometrically unstable arrangement can satisfy the equation. Check the actual geometry and support arrangement too.

A triangle is the simplest stable plane truss shape. A four-sided pin-jointed frame without a diagonal can change shape like a mechanism.

## 7. Common exam mistakes

- Counting a roller as two reaction components.
- Forgetting that a pin has both horizontal and vertical reactions.
- Taking moments with incorrect perpendicular distances.
- Including internal member forces in the whole-truss equilibrium.
- Assuming $m+r=2j$ guarantees stability.
- Treating a loaded member as a two-force member when the load acts between its joints.

## 8. Practice problems

### Problem A

A simply supported truss has span 8 m. A 12 kN downward load acts 2 m from the left support and an 8 kN downward load acts 6 m from the left support. Find the vertical reactions.

**Answer:** Taking moments about the left support gives the right reaction as 9 kN; the left reaction is 11 kN.

### Problem B

A plane truss has 7 joints, 11 members and 3 reaction components. Evaluate $m+r-2j$.

**Solution:**

$$m+r-2j=11+3-2(7)=0$$

The count is consistent with a statically determinate truss, but geometric stability must still be checked.

### Problem C

Why are member forces in an ideal pin-jointed truss axial?

**Answer:** Each ideal member has forces applied only at its two ends. For equilibrium, those two forces must be equal, opposite and collinear with the member.

## 9. Your pre-solution checklist

Before calculating any member force:

1. Mark every joint and member.
2. Identify the support type at each support.
3. Draw the complete-truss FBD.
4. Calculate all support reactions.
5. Check geometry and stability.
6. Only then start joint or section analysis.

---
**Next:** Zero-force members — recognising them before doing lengthy calculations.
