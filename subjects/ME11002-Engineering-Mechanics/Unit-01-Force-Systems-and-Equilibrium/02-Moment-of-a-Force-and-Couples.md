# Lesson 02 — Moment of a Force and Couples

## 1. Why do we need moments?

A force can make a body translate, but it can also tend to rotate it. The turning effect of a force about a point or axis is called its **moment**.

Examples:
- Pushing a door near its handle is usually more effective at turning it than pushing near its hinge.
- A longer spanner gives a larger turning effect for the same applied force.
- A force directed through a hinge may produce no moment about that hinge.

## 2. Moment in two dimensions

The magnitude of the moment of a force about point O is:

$$M_O=F d_\perp$$

where:
- $F$ is the force magnitude in newtons.
- $d_\perp$ is the shortest perpendicular distance from O to the force's line of action, in metres.
- $M_O$ is measured in newton-metres (N m).

The perpendicular distance is called the **moment arm**. It is not necessarily the straight-line distance from O to the point where the force is applied.

### Sign convention

For a standard two-dimensional statics problem, take:
- Counterclockwise moment as positive.
- Clockwise moment as negative.

State the convention before calculating.

## 3. Moment using force components

For a force applied at position $(x,y)$ relative to O, with components $(F_x,F_y)$:

$$M_O=xF_y-yF_x$$

This is the two-dimensional form of the vector cross product $\vec M_O=\vec r\times\vec F$.

Here, $x$ and $y$ are in metres and force components are in newtons, so the answer is in N m.

### Worked example 1

A 20 N vertical downward force acts at a point 0.5 m to the right of O. Find its moment about O.

Take right as positive x and upward as positive y.

$$x=0.5,\quad y=0,\quad F_x=0,\quad F_y=-20$$

$$M_O=(0.5)(-20)-(0)(0)=-10\text{ N m}$$

The negative sign means the moment is clockwise.

### Worked example 2

A force has components $F_x=12$ N and $F_y=5$ N and is applied at $(2,1)$ m. Find its moment about O.

$$M_O=(2)(5)-(1)(12)=-2\text{ N m}$$

The moment is 2 N m clockwise.

## 4. Varignon's theorem

**Varignon's theorem:** The moment of a force about a point equals the sum of the moments of its components about that point.

This lets us resolve a force into x- and y-components and calculate their moments separately:

$$M_O=xF_y-yF_x$$

The theorem is useful when the perpendicular distance to the original force is difficult to identify.

## 5. Couple

A **couple** consists of two equal, opposite and parallel forces whose lines of action are separated by a perpendicular distance.

The resultant force of a couple is zero, but its resultant moment is not zero.

The magnitude of the couple moment is:

$$M=F d$$

where $d$ is the perpendicular distance between the two lines of action.

A couple produces rotation without a net translational force.

Examples include turning a steering wheel with two hands and applying a turning action to a jar lid.

## 6. Important properties of a couple

1. The resultant force is zero.
2. The couple moment is the same about every point in a given plane.
3. A couple is a free vector: it may be moved to another position on the same rigid body without changing its external effect.
4. The moment direction is perpendicular to the plane of the couple, according to the right-hand rule.

A single force is not a couple. A couple requires two equal and opposite forces with separated lines of action.

## 7. Worked example: couple moment

Two equal and opposite forces of 40 N act along parallel lines separated by 0.25 m.

$$M=Fd=40(0.25)=10\text{ N m}$$

The couple moment is 10 N m. Its clockwise or counterclockwise sense depends on the arrangement of the forces.

## 8. Moment of a force versus couple moment

| Moment of a force about a point | Couple moment |
|---|---|
| Depends on the chosen reference point | Same about every point |
| Comes from one force and its lever arm | Comes from two equal, opposite, separated forces |
| May accompany a nonzero resultant force | Resultant force is zero |
| Not generally a free vector | Is a free vector |

## 9. Common mistakes

- Measuring the moment arm along the force instead of perpendicular to it.
- Forgetting the sign convention.
- Using millimetres in a formula expecting metres without conversion.
- Assuming a couple has a nonzero resultant force.
- Believing that the moment of an ordinary force is independent of the reference point.

## 10. Practice questions

1. A 15 N force acts perpendicular to a 0.4 m lever arm. Find its moment magnitude.
2. A 25 N force acts vertically downward 0.8 m to the right of O. Find its signed moment.
3. A force has components $(8,6)$ N and is applied at $(3,2)$ m. Find its moment about O.
4. Two equal and opposite 60 N forces are separated by 0.3 m. Find the couple moment magnitude.
5. State two differences between a force moment and a couple moment.

### Answers

1. $M=15(0.4)=6$ N m.
2. $M_O=(0.8)(-25)=-20$ N m, clockwise.
3. $M_O=3(6)-2(8)=2$ N m, counterclockwise.
4. $M=60(0.3)=18$ N m.
5. A force moment depends on the reference point; a couple moment does not. A couple has zero resultant force, whereas a single force does not.

## 11. Exam-style check

**A 100 N force is applied at the end of a 0.5 m bar. The angle between the bar and the force is $30^\circ$. Find the moment magnitude about the other end.**

The perpendicular component of the force is $100\sin30^\circ=50$ N.

$$M=100(0.5)\sin30^\circ=25\text{ N m}$$

---
**Next:** Equivalent force-couple systems.
