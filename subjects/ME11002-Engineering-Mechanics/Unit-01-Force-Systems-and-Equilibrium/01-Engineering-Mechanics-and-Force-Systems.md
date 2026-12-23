# Lesson 01 — Introduction to Engineering Mechanics and Force Systems

## 1. What is engineering mechanics?

Engineering mechanics studies how forces affect bodies. It helps us answer two broad questions:

- **Statics:** Will a body remain at rest or in equilibrium under the forces acting on it?
- **Dynamics:** How will a body move when forces act on it?

This unit begins with statics. The central skill is learning to represent forces clearly and decide whether their effects balance.

## 2. Basic terms

- **Particle:** An idealized body whose size and rotation can be ignored in the problem.
- **Rigid body:** An idealized body whose shape and dimensions do not change under the forces considered.
- **Force:** A push or pull that can change motion or produce a turning effect.
- **Line of action:** The infinite straight line along which a force acts.
- **Point of application:** The point where the force is applied.
- **Resultant:** A single force (and, where necessary, a couple) that has the same external effect as a given force system.

A force is a vector. It has magnitude, direction and a line of action. Its SI unit is the newton (N).

## 3. Scalar and vector quantities

A scalar has magnitude only: mass, time, temperature and energy are examples.

A vector has magnitude and direction: force, displacement, velocity and acceleration are examples.

In a two-dimensional Cartesian coordinate system, a force can be resolved into horizontal and vertical components.

If a force of magnitude $F$ makes an angle $\theta$ measured counterclockwise from the positive x-axis:

$$F_x=F\cos\theta,\qquad F_y=F\sin\theta$$

Therefore,

$$\vec F=F_x\hat i+F_y\hat j$$

Here, $\hat i$ is the unit vector along positive x and $\hat j$ is the unit vector along positive y.

**Sign convention:** right and upward are positive; left and downward are negative. Angles and signs must be interpreted consistently.

## 4. Example: resolving a force

A force of 100 N acts at $30^\circ$ above the positive x-axis. Find its components.

$$F_x=100\cos30^\circ=86.60\text{ N}$$

$$F_y=100\sin30^\circ=50.00\text{ N}$$

So the force is equivalent, for vector addition, to 86.60 N to the right and 50.00 N upward.

If the same 100 N force acts $30^\circ$ below the positive x-axis, the x-component stays positive but the y-component becomes negative.

## 5. Adding coplanar forces

For forces in one plane, add their x-components and y-components separately:

$$R_x=\sum F_x,\qquad R_y=\sum F_y$$

The magnitude and direction of the resultant are:

$$R=\sqrt{R_x^2+R_y^2}$$

$$\theta=\tan^{-1}\left(\frac{R_y}{R_x}\right)$$

Use the signs of $R_x$ and $R_y$ to identify the correct quadrant. A calculator's inverse tangent alone may not identify the quadrant correctly.

### Worked example

Two forces act at a point: 30 N to the right and 40 N upward.

$$R_x=30,\qquad R_y=40$$

$$R=\sqrt{30^2+40^2}=50\text{ N}$$

$$\theta=\tan^{-1}(40/30)=53.13^\circ$$

The resultant is 50 N at $53.13^\circ$ above the positive x-axis.

## 6. Types of force systems

- **Collinear:** all forces act along the same straight line.
- **Concurrent:** all lines of action pass through one point.
- **Parallel:** all forces have parallel lines of action.
- **Coplanar:** all forces lie in one plane.
- **Non-coplanar:** forces do not all lie in one plane.
- **General force system:** forces may have different directions and lines of action.

A system can belong to more than one category. For example, a set of concurrent forces in a plane is both concurrent and coplanar.

## 7. Why free-body diagrams matter

Before writing equilibrium equations, isolate the body being studied and show every external force and couple acting on it. This is called a **free-body diagram (FBD)**.

A good FBD:
1. Shows only the chosen body, separated from its surroundings.
2. Replaces supports and contacts with their reaction forces.
3. Shows applied loads, weight and any applied couple.
4. Labels known magnitudes, directions and unknown reactions.
5. Uses clear axes and a consistent sign convention.

Do not include internal forces between parts of the same isolated body unless the body has been split into separate parts.

## 8. Common mistakes

- Using sine for the horizontal component when the angle is measured from the x-axis.
- Forgetting the negative sign for a leftward or downward component.
- Adding force magnitudes directly when the forces are not collinear.
- Drawing a reaction force in the wrong direction and then changing signs inconsistently.
- Confusing a force's magnitude with one of its components.

## 9. Quick revision

- A force is a vector measured in newtons.
- Resolve a force into perpendicular components before adding forces.
- Add x-components together and y-components together.
- Use the component signs to determine the resultant's quadrant.
- Draw an FBD before applying statics equations.

## 10. Practice questions

1. Resolve a 200 N force acting at $60^\circ$ above the positive x-axis.
2. Two forces of 12 N rightward and 5 N leftward act along one line. Find the resultant.
3. Two perpendicular forces of 6 N and 8 N act at a point. Find the resultant magnitude.
4. Explain the difference between a concurrent and a parallel force system.
5. Why must support reactions be shown on a free-body diagram?

### Answers

1. $F_x=100$ N, $F_y=173.21$ N.
2. $12-5=7$ N rightward.
3. $R=\sqrt{6^2+8^2}=10$ N.
4. Concurrent forces have lines of action meeting at one point; parallel forces have parallel lines of action.
5. A support can exert forces on the body. Replacing the support by its reactions accounts for those external interactions after isolation.

## 11. Exam-style check

**A 50 N force acts at $120^\circ$ counterclockwise from the positive x-axis. Find its components.**

$$F_x=50\cos120^\circ=-25\text{ N}$$

$$F_y=50\sin120^\circ=43.30\text{ N}$$

The negative x-component indicates a leftward component; the positive y-component indicates an upward component.

---
**Next:** Moment of a force and couples.
