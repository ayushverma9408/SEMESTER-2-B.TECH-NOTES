# Lesson 58 — Unit II: Non-Symmetric Truss Analysis Challenge

> Symmetry can hide mistakes. This problem removes symmetry so that support reactions, member direction ratios and tension/compression signs must all be handled explicitly.

## Problem — Three-member triangular truss

A pin-jointed triangular truss has:
- $A=(0,0)$ m,
- $B=(6,0)$ m,
- $C=(2,3)$ m.

A is a pin support, B is a roller on a horizontal surface, and a 12 kN vertical downward load acts at C. Determine all three member forces.

## Step 1: Calculate support reactions

Unknown reactions are $A_x$, $A_y$ and $B_y$.

Horizontal equilibrium:

$$\sum F_x=0\Rightarrow A_x=0$$

Take moments about A. The load at C has a 2 m horizontal lever arm:

$$6B_y-12(2)=0$$

$$\boxed{B_y=4\text{ kN}}$$

Vertical equilibrium:

$$A_y+B_y-12=0$$

$$\boxed{A_y=8\text{ kN}}$$

## Step 2: Geometry and direction ratios

For member AC, the direction from A to C is (2,3), and its length is:

$$L_{AC}=\sqrt{2^2+3^2}=\sqrt{13}$$

For member BC, the direction from B to C is (-4,3), and its length is 5 m.

Assume both member forces are tensile initially. At joint C, the unit directions from C towards A and B are:

$$\mathbf u_{CA}=\left(-\frac{2}{\sqrt{13}},-\frac{3}{\sqrt{13}}\right)$$

$$\mathbf u_{CB}=\left(\frac45,-\frac35\right)$$

Let the assumed tensile forces be $F_{AC}$ and $F_{BC}$.

## Step 3: Equilibrium at joint C

Horizontal:

$$-\frac{2}{\sqrt{13}}F_{AC}+\frac45F_{BC}=0$$

Vertical:

$$-\frac{3}{\sqrt{13}}F_{AC}-\frac35F_{BC}-12=0$$

From the horizontal equation:

$$F_{BC}=\frac{5}{2\sqrt{13}}F_{AC}$$

Substitute into the vertical equation:

$$-\frac{3}{\sqrt{13}}F_{AC}-\frac{3}{2\sqrt{13}}F_{AC}=12$$

$$F_{AC}=-\frac{8\sqrt{13}}{3}\approx-9.615\text{ kN}$$

Then:

$$F_{BC}=-\frac{20}{3}\approx-6.667\text{ kN}$$

Both are negative relative to the tensile assumptions, so both inclined members are in compression.

$$\boxed{F_{AC}=9.615\text{ kN compression}}$$

$$\boxed{F_{BC}=6.667\text{ kN compression}}$$

## Step 4: Find the base member force

At joint A, the force from member AC is compressive. Its horizontal component has magnitude:

$$9.615\left(\frac{2}{\sqrt{13}}\right)=5.333\text{ kN}$$

Horizontal equilibrium requires the base member to pull the joint in the opposite direction:

$$\boxed{F_{AB}=5.333\text{ kN tension}}$$

Vertical check at A:

$$8-9.615\left(\frac{3}{\sqrt{13}}\right)=8-8=0$$

The joint balances.

## Why the negative signs matter

A negative member force does not mean the calculation failed. It means the actual force direction is opposite to the initial tensile assumption. In a truss:
- Tension pulls away from a joint.
- Compression pushes towards a joint.

## Challenge questions

1. If the 12 kN load were moved vertically above B instead of C, how would the support reactions change?
2. Why is it useful to solve support reactions before using the method of joints?
3. Verify the result at joint B using both horizontal and vertical equilibrium.

**Check for Question 3:** At B, the compression in BC contributes 4 kN horizontally towards the left and 3 kN vertically upward; the 5.333 kN tensile force in AB acts left from the joint under the assumed coordinate interpretation? Draw the joint carefully and assign action directions before checking. The support reaction at B is 4 kN upward. Your final FBD must satisfy both component equations.

---
**Next:** Lesson 59 combines centroid location and the second moment of area for a T-section.