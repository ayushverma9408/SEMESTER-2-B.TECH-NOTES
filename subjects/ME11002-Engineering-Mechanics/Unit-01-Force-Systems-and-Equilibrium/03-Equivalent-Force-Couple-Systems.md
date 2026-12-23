# Lesson 03 — Equivalent Force-Couple Systems

## 1. What does equivalent mean?

Two force systems are **externally equivalent** for a rigid body if they have the same resultant force and the same resultant moment about a reference point. They then produce the same overall translational and rotational effects on that rigid body.

This idea allows a complicated loading arrangement to be replaced by a simpler one.

For a coplanar force system:

$$\vec R=\sum \vec F$$

and about reference point O:

$$M_O=\sum M_O(\vec F)+\sum M_{\text{couple}}$$

Both the resultant force and the resultant moment must be preserved.

## 2. Resultant of a coplanar force system

Resolve every force into x- and y-components:

$$R_x=\sum F_x,\qquad R_y=\sum F_y$$

Then:

$$R=\sqrt{R_x^2+R_y^2}$$

The direction is found from the components, taking the correct quadrant into account.

Calculate the total moment about a convenient point:

$$M_O=\sum (x_iF_{y_i}-y_iF_{x_i})+\sum M_i$$

Here, $M_i$ represents any applied couple, with its sign determined by the chosen convention.

## 3. Moving a force to another point

A force may be moved from point A to point O on a rigid body if we add a couple equal to the moment of the original force about O.

The equivalent system at O is:
- The same force $\vec F$ applied at O.
- A couple $\vec M_O=\vec r_{OA}\times\vec F$.

This is called a **force-couple system**.

It is not correct to move a force to a different point and simply discard its turning effect.

## 4. Worked example: force moved to a reference point

A 30 N downward force acts at a point 2 m to the right of O. Replace it by an equivalent force-couple system at O.

The force remains 30 N downward.

The moment about O is:

$$M_O=(2)(-30)=-60\text{ N m}$$

Therefore, the equivalent system at O consists of:
- 30 N downward at O.
- A 60 N m clockwise couple.

## 5. Replacing several forces by one resultant and a couple

Suppose a body is acted on by:
- 10 N to the right at O.
- 20 N upward at a point 2 m to the right of O.
- A 5 N m clockwise applied couple.

Resultant force:

$$R_x=10,\qquad R_y=20$$

$$R=\sqrt{10^2+20^2}=22.36\text{ N}$$

Direction:

$$\theta=\tan^{-1}(20/10)=63.43^\circ$$

Total moment about O:

$$M_O=(2)(20)-5=35\text{ N m}$$

So the equivalent force-couple system at O is a 22.36 N resultant at $63.43^\circ$ above the positive x-axis and a 35 N m counterclockwise couple.

## 6. Can the force and couple be replaced by a single force?

For a general coplanar system with a nonzero resultant force, it may be possible to shift the line of action of the resultant so that it creates the same moment.

If the resultant is horizontal, for example, a vertical offset can create a moment. In general, choose a line of action whose perpendicular distance from O is:

$$d=\frac{|M_O|}{R}$$

The side of O and orientation must be chosen to give the correct moment sign.

If the resultant force is zero but the resultant moment is nonzero, the system reduces to a pure couple. It cannot be replaced by a single nonzero force.

If both resultant force and resultant moment are zero, the system is in equilibrium.

## 7. Special cases

| Resultant force | Resultant moment | Equivalent external effect |
|---|---|---|
| Nonzero | Nonzero | Force with a suitable line of action, or force-couple pair |
| Nonzero | Zero about O | Resultant force whose line of action passes through O |
| Zero | Nonzero | Pure couple |
| Zero | Zero | Equilibrium |

The second row is specifically about the moment measured at O.

## 8. A systematic procedure

1. Choose a convenient reference point.
2. Resolve all forces into x- and y-components.
3. Add components to find $R_x$ and $R_y$.
4. Calculate every force moment about the reference point.
5. Add all applied couples with signs.
6. Report the equivalent force and couple, or simplify further if possible.
7. Check units and signs.

## 9. Common mistakes

- Adding force magnitudes instead of components.
- Omitting a force's moment because its application point is not at the reference point.
- Forgetting an already-applied couple.
- Moving a force without adding its moment.
- Assuming zero resultant force always means equilibrium; a remaining couple may still rotate the body.

## 10. Practice questions

1. A 12 N downward force acts 3 m to the right of O. Write its equivalent force-couple system at O.
2. A 15 N upward force acts 2 m to the right of O. Find its moment about O.
3. A system has $R_x=6$ N and $R_y=8$ N. Find the resultant magnitude.
4. A system has zero resultant force and a 20 N m counterclockwise resultant couple. What is its equivalent form?
5. Why is a force not generally free to move to a new point on a rigid body?

### Answers

1. 12 N downward at O and 36 N m clockwise.
2. $M_O=2(15)=30$ N m counterclockwise.
3. $R=\sqrt{6^2+8^2}=10$ N.
4. A pure 20 N m counterclockwise couple.
5. Moving the force changes its moment about other points; an added couple is needed to preserve the original external effect.

## 11. Exam-style check

**A force system has $R_x= -3$ kN, $R_y=4$ kN and a total moment of 12 kN m counterclockwise about O. Find the resultant force magnitude and the perpendicular offset of its line of action from O.**

$$R=\sqrt{(-3)^2+4^2}=5\text{ kN}$$

$$d=\frac{12}{5}=2.4\text{ m}$$

The line of action must be positioned on the side that produces a counterclockwise moment about O.

---
**Next:** Free-body diagrams and equilibrium equations.
