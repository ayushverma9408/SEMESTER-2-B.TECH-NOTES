# Lesson 94 — Sliding Rod Between Perpendicular Walls: Constraint Kinematics

## 1. Physical picture

A rigid rod of fixed length slides with one end on a horizontal floor and the other on a vertical wall. The two ends cannot move independently: when the lower end moves away from the corner, the upper end must descend.

This is a constrained-motion problem. The geometry gives the position constraint; differentiating it gives velocity and acceleration relations.

## 2. Geometry and notation

Let L be the fixed rod length, x the horizontal distance of the lower end from the corner, and y the vertical height of the upper end.

The right triangle gives

$$x^2+y^2=L^2. \\tag{1}$$

Differentiate with respect to time:

$$2x\\dot x+2y\\dot y=0.$$

Therefore,

$$\\boxed{xv_A+yv_B=0} \\tag{2}$$

where v_A = dx/dt and v_B = dy/dt. If the lower end moves right, the upper end has negative velocity, meaning it moves down.

Differentiate again:

$$\\dot x^2+x\\ddot x+\\dot y^2+y\\ddot y=0.$$

Hence,

$$\\boxed{a_B=-\\frac{v_A^2+x a_A+v_B^2}{y}.}$$

Do not omit the squared-velocity terms. They appear because the directions of motion are changing.

## 3. Worked problem

A 5 m uniform rod has one end on a smooth horizontal floor and the other against a smooth vertical wall. At an instant, the lower end is 3 m from the corner and moves right at 2 m/s. Its rightward acceleration is 1 m/s².

Find the velocity and acceleration of the upper end.

### Step 1 — Find the height

$$y=\\sqrt{L^2-x^2}=\\sqrt{25-9}=4\\text{ m}.$$

### Step 2 — Find the upper-end velocity

Use Equation (2):

$$3(2)+4v_B=0.$$

$$\\boxed{v_B=-1.5\\text{ m/s}.}$$

The upper end moves downward at 1.5 m/s.

### Step 3 — Find the upper-end acceleration

$$a_B=-\\frac{2^2+3(1)+(-1.5)^2}{4}.$$

$$a_B=-\\frac{4+3+2.25}{4}.$$

$$\\boxed{a_B=-2.3125\\text{ m/s}^2.}$$

The upper end accelerates downward at 2.3125 m/s².

## 4. Why the acceleration is not simply proportional

Velocity follows a first-derivative constraint. Acceleration follows a second derivative and contains both the imposed horizontal acceleration term and the geometric terms involving squared velocities.

A common mistake is to differentiate x v_A + y v_B = 0 but forget that x and y also vary with time.

## 5. A useful limiting check

At the instant the rod is vertical, x=0 and y=L. Equation (2) gives v_B=0 for finite v_A. The upper end is instantaneously at rest at the wall, even though the lower end may be moving.

At the instant the rod is horizontal, y=0. The formula for v_B becomes singular: this signals a geometric singularity in the chosen coordinates, not an infinite physical speed that can be accepted without examining the motion.

## 6. Practice problem

A 10 m rod has its lower end 6 m from the corner. The lower end moves right at 3 m/s and has rightward acceleration 0.5 m/s². Find the upper-end velocity and acceleration.

**Answer check**

$$y=\\sqrt{10^2-6^2}=8\\text{ m}.$$

$$v_B=-\\frac{6(3)}{8}=-2.25\\text{ m/s}.$$

$$a_B=-\\frac{3^2+6(0.5)+(-2.25)^2}{8}$$

$$\\boxed{a_B=-2.1328\\text{ m/s}^2\\text{ (approximately)}.}$$

## 7. Exam checklist

1. Write the fixed-length geometry before differentiating.
2. Use a consistent positive direction for x and y.
3. Differentiate the full product terms.
4. Substitute the instantaneous position before calculating.
5. State whether each negative result means upward, downward, left or right.
