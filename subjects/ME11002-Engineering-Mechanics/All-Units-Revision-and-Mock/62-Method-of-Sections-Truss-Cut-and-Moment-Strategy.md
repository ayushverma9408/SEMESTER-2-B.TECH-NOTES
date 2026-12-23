# Lesson 62 — Method of Sections: Truss Cut and Moment Strategy

> The method of sections is most efficient when the cut is chosen around the member you need and the moment centre eliminates other unknown cut forces.

## Problem — A triangular truss with an off-centre load

A pin-jointed triangular truss has supports at A=(0,0) m and B=(6,0) m, with apex C=(2,3) m. A 12 kN downward load acts at C. Find the force in member AC, BC and AB.

This lesson solves the same structure using a section-style whole-truss and joint strategy, then explains how to choose a section for larger trusses.

## Step 1: Whole-truss reactions

Let A be a pin and B a roller.

$$\sum M_A=0: 6B_y-12(2)=0$$

$$B_y=4\text{ kN}$$

$$\sum F_y=0: A_y+B_y-12=0$$

$$A_y=8\text{ kN},\qquad A_x=0$$

## Step 2: Geometry

For AC:

$$L_{AC}=\sqrt{2^2+3^2}=\sqrt{13}$$

For BC, the horizontal and vertical differences are 4 m and 3 m:

$$L_{BC}=\sqrt{4^2+3^2}=5\text{ m}$$

## Step 3: Joint C

Assume both inclined member forces are tensile. Their unit vectors from C towards A and B are:

$$\mathbf u_{CA}=\left(-\frac{2}{\sqrt{13}},-\frac{3}{\sqrt{13}}\right)$$

$$\mathbf u_{CB}=\left(\frac45,-\frac35\right)$$

Horizontal equilibrium:

$$-\frac{2}{\sqrt{13}}F_{AC}+\frac45F_{BC}=0$$

Vertical equilibrium:

$$-\frac{3}{\sqrt{13}}F_{AC}-\frac35F_{BC}-12=0$$

Solving:

$$\boxed{F_{AC}=9.615\text{ kN compression}}$$

$$\boxed{F_{BC}=6.667\text{ kN compression}}$$

At joint A, horizontal equilibrium gives:

$$\boxed{F_{AB}=5.333\text{ kN tension}}$$

## Step 4: How a section would be chosen in a larger truss

Imagine a larger determinate truss containing these members. To find a target member force:
1. Draw a cut crossing the target member and at most two other unknown members.
2. Isolate the side with fewer external loads and reactions.
3. Identify where the other two cut-member lines intersect.
4. Take moments about that intersection, if it is a finite point, to eliminate those two member forces.
5. Solve the target member force, then use force equilibrium if needed.

A cut that crosses three unknown members whose lines of action are concurrent can be a poor choice for a moment equation: all three may have zero moment about the common intersection.

## Step 5: Joint B sign check

At B:
- $B_y=4$ kN upward.
- The compressive force in BC pushes B away from C, giving components 5.333 kN right and 4 kN down.
- The tensile force in AB pulls B towards A, giving 5.333 kN left.

Both force sums are zero.

## Exam-level conceptual questions

1. Why is the whole-truss FBD usually done before the section cut?
2. What happens if a cut crosses four unknown member forces in a planar truss?
3. Why can a negative answer be physically meaningful?
4. Why should the selected side of a cut have as few external unknowns as possible?

**Answers:** 1. Support reactions are needed on the isolated section. 2. Three planar equilibrium equations are generally insufficient to determine four independent unknowns. 3. It indicates the actual force direction is opposite the assumed direction. 4. It reduces the number of simultaneous unknowns.

---
**Key lesson:** A clever section is an exercise in geometry and equilibrium, not simply drawing a line through the truss.