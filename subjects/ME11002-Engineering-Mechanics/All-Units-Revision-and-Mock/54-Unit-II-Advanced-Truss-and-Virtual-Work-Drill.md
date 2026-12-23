# Lesson 54 — Unit II Advanced Truss and Virtual-Work Drill

> The challenge is to select a useful joint or section, establish member directions, and translate constraints into compatible virtual displacements.

## 1. Truss analysis: a disciplined sequence

For a pin-jointed plane truss:
1. Confirm the idealisation: straight two-force members, frictionless joints and loads applied at joints.
2. Find external support reactions using whole-truss equilibrium.
3. Inspect for zero-force members.
4. Start at a joint with no more than two unknown member forces.
5. Assume unknown member forces are tensile (pulling away from the joint).
6. A negative answer means the member is in compression.
7. Use a section when only a few member forces are required.

For a determinate, stable plane truss, the common count is:

$$m+r=2j$$

where $m$ is the number of members, $r$ the number of reaction components and $j$ the number of joints. This count is necessary for the usual determinate case, but it does not by itself prove stability.

## 2. Worked problem — symmetric triangular truss

A triangular truss has supports A and B at the ends of a 4 m horizontal base. The apex C is directly above the midpoint, 3 m above the base. A 10 kN downward load acts at C. Find the member forces.

The sloping member length is:

$$L=\sqrt{2^2+3^2}=\sqrt{13}\text{ m}$$

By symmetry:

$$A_y=B_y=5\text{ kN},\qquad A_x=0$$

At joint C, the two equal sloping member forces have equal vertical components:

$$2F\frac{3}{\sqrt{13}}=10$$

$$F=\frac{10\sqrt{13}}{6}=\boxed{6.01\text{ kN}}$$

The members AC and BC are in compression because they push upward on joint C.

At joint A, horizontal equilibrium gives:

$$F_{AB}=F\frac{2}{\sqrt{13}}$$

$$F_{AB}=\boxed{3.33\text{ kN tension}}$$

## 3. Method of sections: what makes a good cut?

A useful section:
- Crosses the member whose force is required.
- Crosses no more than three unknown member forces in a typical planar truss.
- Is chosen so that two cut-member lines intersect at a convenient moment centre, eliminating their forces from the moment equation.
- Leaves a side with simpler known loads and reactions.

**Important:** If two cut-member forces are eliminated by taking moments about their intersection, ensure the third force has a nonzero perpendicular lever arm.

## 4. Worked problem — virtual work with a lever

A rigid lever is pivoted at O. A downward load of 600 N acts 0.20 m to the left of O. A downward effort P acts 0.80 m to the right. Neglect lever weight and friction. Find P using virtual work.

For a small counterclockwise rotation $\delta\theta$, the left point moves downward and the right point moves upward; the vertical displacement magnitudes are proportional to distance from O:

$$\delta y_L=0.20\delta\theta,\qquad
\delta y_P=0.80\delta\theta$$

The load and effort do work with opposite signs. Equating total virtual work to zero:

$$600(0.20\delta\theta)-P(0.80\delta\theta)=0$$

Cancel the nonzero virtual rotation:

$$P=\frac{600(0.20)}{0.80}$$

$$\boxed{P=150\text{ N}}$$

This agrees with moment equilibrium about O. Virtual work is especially useful when several connected bodies have related displacements.

## 5. Connected bodies: virtual-work sign discipline

For an ideal system in equilibrium:

$$\sum_i \mathbf F_i\cdot\delta\mathbf r_i=0$$

For a force acting through a point whose virtual displacement is perpendicular to that force, its virtual work is zero.

For an ideal fixed pulley, the two cable ends move through equal distances in opposite directions. For a single movable pulley supported by two cable segments, the free end moves twice the pulley displacement. Always derive the ratio from the actual cable-length constraint.

## 6. Exam traps

- Confusing a negative member force with an invalid answer: it indicates compression under a tensile-positive assumption.
- Applying joint equilibrium before calculating support reactions when the joint has too many unknowns.
- Cutting through too many unknown members.
- Taking moments about a point that does not eliminate the intended unknowns.
- Giving all virtual displacements the same direction without respecting the constraints.

## Practice set

1. A 5 kN load acts at the apex of a symmetric triangular truss. Each inclined member has horizontal projection 3 m and vertical projection 4 m. Find the two inclined-member forces.
2. A lever has a 900 N load 0.25 m from the pivot and an effort 0.75 m from the pivot. Find the effort.
3. Explain why the equation $m+r=2j$ is not a complete proof of truss stability.

**Answers:** 1. Each inclined member is 3.125 kN compression; 2. 300 N; 3. Geometry can still form a mechanism or have dependent constraints even when the count matches.

---
**Next:** Lesson 55 integrates centroids and area moments of inertia.