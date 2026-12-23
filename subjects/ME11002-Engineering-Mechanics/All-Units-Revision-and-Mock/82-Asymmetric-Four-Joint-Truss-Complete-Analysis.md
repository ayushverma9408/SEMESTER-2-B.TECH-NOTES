# Lesson 82 — Asymmetric Four-Joint Truss: Complete Analysis

## 1. Geometry and why the truss is asymmetric

Consider a pin-jointed truss with four joints:

- $A=(0,0)$ m;
- $B=(4,0)$ m;
- $C=(8,0)$ m;
- $D=(3,4)$ m.

Members are AB, BC, AD, BD and CD. Joint A is pinned and joint C is on a roller. A 15 kN vertical downward load acts at D.

The geometry is deliberately non-symmetric: D is not above the midpoint of AC. This changes the support reactions and member forces.

Assume all members are straight, pin-connected, and carry only axial force.

## 2. Step 1 — check determinacy

There are four joints, five members and three support-reaction components.

For a plane truss:

$$
m+r=2j.
$$

Here,

$$
5+3=2(4)=8.
$$

The count is consistent with a statically determinate truss, provided the geometry is stable.

## 3. Step 2 — calculate support reactions

At A, reactions are $A_x$ and $A_y$. At C, the roller reaction is $C_y$.

Horizontal equilibrium of the whole truss:

$$
A_x=0.
$$

Vertical equilibrium:

$$
A_y+C_y=15. \\tag{1}
$$

Take moments about A. The load at D has a horizontal lever arm of 3 m, and C is 8 m from A:

$$
8C_y-15(3)=0.
$$

Therefore,

$$
\\boxed{C_y=5.625\\text{ kN}}.
$$

From equation (1):

$$
\\boxed{A_y=9.375\\text{ kN}}.
$$

## 4. Step 3 — analyse joint A

Assume member forces are tensile initially, meaning they pull away from the joint.

For member AD, the direction vector from A to D is $(3,4)$ and its length is 5 m. Its direction ratios are:

$$
\\cos\\theta_x=\\frac35=0.6,
\\qquad
\\cos\\theta_y=\\frac45=0.8.
$$

Vertical equilibrium at A:

$$
9.375+0.8F_{AD}=0.
$$

Thus,

$$
\\boxed{F_{AD}=-11.719\\text{ kN}}.
$$

The negative sign means AD is in compression.

Horizontal equilibrium at A:

$$
F_{AB}+0.6F_{AD}=0.
$$

Therefore,

$$
\\boxed{F_{AB}=7.031\\text{ kN tension}}.
$$

## 5. Step 4 — analyse joint C

The direction vector from C to D is $(-5,4)$ and its length is $\\sqrt{41}$.

Vertical equilibrium at C:

$$
5.625+\\frac4{\\sqrt{41}}F_{CD}=0.
$$

Hence,

$$
\\boxed{F_{CD}=-9.004\\text{ kN}},
$$

so CD is in compression.

Horizontal equilibrium at C:

$$
-F_{BC}-\\frac5{\\sqrt{41}}F_{CD}=0.
$$

Therefore,

$$
\\boxed{F_{BC}=7.031\\text{ kN tension}}.
$$

## 6. Step 5 — analyse joint B

At joint B, members AB and BC are collinear, and there is no external load or support reaction at B.

The non-collinear member BD is therefore a zero-force member:

$$
\\boxed{F_{BD}=0}.
$$

This follows from vertical equilibrium at B. It is not a guess based on the drawing.

## 7. Final member-force table

| Member | Axial force | Nature |
|---|---:|---|
| AB | 7.031 kN | Tension |
| BC | 7.031 kN | Tension |
| AD | 11.719 kN | Compression |
| CD | 9.004 kN | Compression |
| BD | 0 | Zero-force member |

## 8. Independent check at joint D

At D, the compression in AD acts away from A, with components approximately $(+7.031,+9.375)$ kN.

The compression in CD acts away from C, with components approximately $(-7.031,+5.625)$ kN.

Together with the 15 kN downward load:

- horizontal components cancel;
- vertical components add to 15 kN upward and balance the applied load.

Thus joint D is in equilibrium.

## 9. Common exam traps

1. Using a midpoint load lever arm when D is at x = 3 m.
2. Using the wrong direction ratios for CD.
3. Calling a negative assumed tensile force a negative physical tension; it means compression.
4. Declaring BD zero without checking that no external force acts at B and that AB and BC are collinear.
5. Forgetting to verify equilibrium at the final joint.
6. Confusing a zero-force member with a member that can always be removed from the structure.

## 10. Challenge practice

### Problem A

Move the 15 kN vertical load from D to a point load at B. Find the support reactions.

**Answer check:** $A_y=C_y=7.5$ kN and $A_x=0$.

### Problem B

If the load at D is doubled to 30 kN, what happens to every member force and support reaction?

**Answer:** Every force doubles in magnitude, with the same tension/compression nature, because the truss is linear and statically determinate.

### Problem C

Why can the method of joints start at A or C?

**Answer:** Each of those joints has only two unknown member forces after the support reactions are known. Starting at a joint with three or more unknown member forces would not give enough independent equations.

## 11. Exam workflow

**Check geometry and determinacy → solve whole-truss reactions → choose a joint with at most two unknowns → use direction ratios → classify signs → apply zero-force rules carefully → verify the last joint.**
