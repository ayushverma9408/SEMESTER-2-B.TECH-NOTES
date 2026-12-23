# Lesson 04 — Free-Body Diagrams and Equilibrium

## 1. What is equilibrium?

A rigid body is in **static equilibrium** when it has no linear acceleration and no angular acceleration. In a two-dimensional statics problem, this requires three independent equilibrium equations:

$$\sum F_x=0$$

$$\sum F_y=0$$

$$\sum M_O=0$$

The moment equation may be taken about any convenient point O.

These equations say:
- Horizontal forces balance.
- Vertical forces balance.
- Clockwise and counterclockwise moments balance.

A body can have zero net force but still rotate if the net moment is not zero. Therefore, all three equations are needed for a general coplanar rigid body.

## 2. What is a free-body diagram?

A free-body diagram (FBD) shows the isolated body and all external forces and couples acting on it.

The FBD is the bridge between the physical situation and the mathematical equations.

### Steps to draw an FBD

1. Choose the body to analyse.
2. Imagine cutting it free from its supports and surroundings.
3. Replace every support or contact by the appropriate reaction.
4. Add applied forces, the body's weight and applied couples.
5. Label known values and use symbols for unknown reactions.
6. Draw coordinate axes and state the sign convention.

Do not draw the support itself as a substitute for its reaction force.

## 3. Common support reactions in 2D

| Support or contact | Idealized reaction in a 2D model |
|---|---|
| Smooth surface | One normal reaction, perpendicular to the surface |
| Roller support | One reaction normal to the supporting surface |
| Pin or hinge | Two force components, usually $A_x$ and $A_y$ |
| Fixed support | Two force components and a reaction moment |
| Cable or rope | Tension along the cable, pulling away from the body |

These are idealized models. Always use the support model specified in the question.

## 4. Weight and normal reaction

Near Earth's surface, the weight of a body is:

$$W=mg$$

where $m$ is mass in kilograms and $g$ is gravitational acceleration, approximately $9.81\text{ m/s}^2$.

Weight acts vertically downward through the body's centre of gravity (for a uniform gravitational field).

A normal reaction acts perpendicular to the contact surface. It is not automatically equal to the weight; its value follows from equilibrium.

## 5. Worked example: block on a smooth horizontal floor

A 10 kg block rests on a smooth horizontal floor. Find the normal reaction.

Forces on the block:
- Weight $W=mg$ downward.
- Normal reaction $N$ upward.

Vertical equilibrium:

$$\sum F_y=0$$

$$N-W=0$$

$$N=mg=10(9.81)=98.1\text{ N}$$

There is no horizontal force, so horizontal equilibrium is also satisfied.

## 6. Worked example: simply supported beam with a central load

A simply supported beam of span 4 m carries a 200 N downward point load at its midpoint. Find the vertical reactions at the two supports. Assume both supports provide vertical reactions only.

Let the left and right reactions be $A_y$ and $B_y$.

Vertical equilibrium:

$$A_y+B_y-200=0$$

Take moments about A, with counterclockwise positive:

$$4B_y-200(2)=0$$

$$B_y=100\text{ N}$$

Then:

$$A_y=200-100=100\text{ N}$$

Both supports exert 100 N upward.

**Check:** The vertical forces sum to zero, and the moments about either support also sum to zero.

## 7. Choosing a useful moment centre

When taking moments about a point where unknown reaction forces act, those forces have zero moment about that point because their moment arms are zero.

This can eliminate unknowns and simplify the equations.

For example, for the beam above, taking moments about A eliminates $A_y$ immediately.

## 8. Three-dimensional note

For a general rigid body in three dimensions, equilibrium requires six scalar equations:

$$\sum F_x=\sum F_y=\sum F_z=0$$

$$\sum M_x=\sum M_y=\sum M_z=0$$

This lesson focuses on the coplanar two-dimensional equations used in introductory statics.

## 9. Common mistakes

- Forgetting the body's weight.
- Drawing a normal reaction parallel to the surface.
- Treating a pin support as providing a moment reaction in a basic 2D model.
- Taking moments using the full distance instead of the perpendicular distance.
- Writing only force equations and forgetting moment equilibrium.
- Assuming an unknown reaction must be positive. A negative answer means the actual direction is opposite to the assumed arrow.

## 10. Practice questions

1. State the three equilibrium equations for a coplanar rigid body.
2. A 5 kg block rests on a smooth horizontal floor. Find its normal reaction.
3. A 6 m simply supported beam carries a 300 N point load at its midpoint. Find its vertical support reactions.
4. How many reaction components are normally shown for a 2D pin support?
5. Why is it useful to take moments about a point where unknown reactions act?

### Answers

1. $\sum F_x=0$, $\sum F_y=0$, $\sum M_O=0$.
2. $N=mg=5(9.81)=49.05$ N.
3. By symmetry and moment equilibrium, each vertical reaction is 150 N upward.
4. Two force components: one horizontal and one vertical.
5. Those reactions have zero moment about that point, so they disappear from the moment equation.

## 11. Exam-style check

**A 5 m horizontal beam is supported by a pin at A and a roller at B. A 100 N downward load acts 2 m from A. Find the vertical reactions. Ignore the beam's weight.**

Take moments about A:

$$5B_y-100(2)=0$$

$$B_y=40\text{ N}$$

Vertical equilibrium:

$$A_y+B_y-100=0$$

$$A_y=60\text{ N}$$

There is no horizontal applied load, so $A_x=0$.

---
**Next:** Coulomb friction — limiting friction and angle of friction.
