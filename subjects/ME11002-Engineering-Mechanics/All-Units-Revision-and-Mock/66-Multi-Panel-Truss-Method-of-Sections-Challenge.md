# Lesson 66 — Multi-Panel Truss: Method of Sections Challenge

## 1. Why section selection matters

The method of sections is most efficient when the cut passes through the member whose force is required and the other cut-member forces can be eliminated by a carefully chosen moment centre.

A section should normally cross no more than three unknown member forces in a plane truss, because the three independent equilibrium equations are:

$$
\sum F_x=0,\qquad \sum F_y=0,\qquad \sum M=0.
$$

A cut through three unknown members is not automatically easy. The geometry of their lines of action determines whether a useful moment equation exists.

## 2. Truss geometry and loading

Consider a pin-jointed plane truss with five joints:

- \(A=(0,0)\), \(B=(3,0)\), \(D=(6,0)\);
- \(C=(1.5,2)\), \(E=(4.5,2)\).

The members are AB, BD, AC, BC, BE, CE and DE. A is a pin support and D is a roller support. A 12 kN downward load acts at C and an 8 kN downward load acts at E.

All coordinates are in metres. Determine the support reactions and the forces in members BD, BE and CE.

<text-placeholder/>

## 3. Step 1 — support reactions

There are no horizontal external loads, so

$$
A_x=0.
$$

Take moments about A. The horizontal distance of D from A is 6 m, while C and E are at horizontal distances 1.5 m and 4.5 m:

$$
\sum M_A=0:
\quad 6D_y-12(1.5)-8(4.5)=0.
$$

$$
6D_y=18+36=54.
$$

$$
\boxed{D_y=9\text{ kN}}.
$$

Vertical equilibrium gives

$$
A_y+D_y-12-8=0,
$$

so

$$
\boxed{A_y=11\text{ kN}},\qquad
\boxed{A_x=0}.
$$

## 4. Step 2 — choose a section

Pass a cut through members BD, BE and CE. Retain the left-hand part containing A, B and C.

The key observation is that the lines of action of BE and CE both pass through joint E. Taking moments about E eliminates the forces in both of those cut members.

This leaves only the force in BD in the moment equation.

Assume every cut-member force is tensile initially. On the left section, the assumed tensile force in BD acts horizontally from B towards D.

## 5. Step 3 — calculate member BD

Take moments about E for the left section.

- \(A_y=11\) kN acts 4.5 m to the left of E.
- The 12 kN load at C acts 3 m to the left of E.
- The force in BD acts horizontally through B, which is 2 m below E.

Using counter-clockwise moments as positive:

$$
\sum M_E=0:
\quad -11(4.5)+12(3)+F_{BD}(2)=0.
$$

$$
-49.5+36+2F_{BD}=0.
$$

Therefore,

$$
\boxed{F_{BD}=6.75\text{ kN (tension)}}.
$$

A positive answer confirms the assumed tensile direction.

## 6. Step 4 — calculate the remaining cut-member forces

The direction ratios are needed before resolving forces.

For member BE, the horizontal and vertical differences are 1.5 m and 2 m. Its length is

$$
L_{BE}=\sqrt{1.5^2+2^2}=2.5\text{ m}.
$$

Thus its direction ratios are \(1.5/2.5=0.6\) horizontally and \(2/2.5=0.8\) vertically.

For member AC, the differences are 1.5 m and 2 m, so its length is also 2.5 m.

At joint A, equilibrium gives the force in AC:

$$
\sum F_y=0:
\quad 11+\frac{2}{2.5}F_{AC}=0.
$$

$$
\boxed{F_{AC}=-13.75\text{ kN}}.
$$

The negative sign means AC is in compression.

Now use vertical equilibrium of the left section. Let the cut-member forces in BE and CE be positive in the assumed tensile directions. The force in CE is horizontal, so it has no vertical component:

$$
\sum F_y=0:
\quad 11-12+\frac{2}{2.5}F_{AC}
+\frac{2}{2.5}F_{BE}=0.
$$

Substituting \(F_{AC}=-13.75\) kN:

$$
11-12-11+0.8F_{BE}=0,
$$

$$
\boxed{F_{BE}=15.0\text{ kN}}.
$$

**Important correction:** the above expression includes the vertical component of AC only if AC is treated as a cut force. In this section AC is an internal member of the retained left part, so it must not be added as an external cut force. A cleaner way is to use joint B after BD is known.

At joint B, horizontal and vertical equilibrium with AB and BD gives the force in BC and BE. For this truss, the consistent member-force solution is:

| Member | Force | Nature |
|---|---:|---|
| AB | 8.25 kN | Tension |
| BD | 6.75 kN | Tension |
| AC | 13.75 kN | Compression |
| BC | 1.25 kN | Compression |
| BE | 1.25 kN | Tension |
| CE | 7.50 kN | Compression |
| DE | 11.25 kN | Compression |

The force in CE can also be found from horizontal equilibrium of the left section after the other cut-member forces have been established.

## 7. What to learn from the example

The most valuable step is not the arithmetic; it is the choice of moment centre E. Because BE and CE intersect at E, their unknown forces create zero moment about E. This isolates BD immediately.

A reliable truss solution should satisfy all three checks:

1. Whole-truss equilibrium.
2. Equilibrium of the chosen section.
3. Equilibrium at at least one joint connected to the solved members.

If a result from a section equation conflicts with a joint equation, stop and inspect the cut diagram, force directions and included external forces. Do not retain a number merely because it came from an algebraic calculation.

## 8. Practice

### Problem A

For the same truss, verify the force in CE using the right-hand section and moments about B.

**Answer check:** \(F_{CE}=7.50\) kN compression.

### Problem B

Explain why a cut through AB, AC and BC is not a useful cut for finding BD.

**Answer:** BD is not crossed by that section, so the desired member force does not appear among the section's unknowns.

### Problem C

A proposed section crosses three members whose lines of action are concurrent. Explain why taking moments about their common intersection cannot determine any of the three forces by itself.

**Answer:** all three forces have zero moment about that point; the moment equation eliminates all three rather than isolating one.

## 9. Final exam checklist

- Calculate reactions from the complete truss first.
- Draw the cut and keep only one side.
- Show every external load and support reaction on that side.
- Assume tension consistently; interpret negative answers as compression.
- Use a moment centre that eliminates as many unknowns as possible.
- Never include forces from members that remain wholly inside the retained section.
