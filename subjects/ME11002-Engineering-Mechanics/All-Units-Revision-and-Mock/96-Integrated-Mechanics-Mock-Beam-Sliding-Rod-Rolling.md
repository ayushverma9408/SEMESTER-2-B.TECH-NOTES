# Lesson 96 — Integrated Engineering Mechanics Mock: Beam, Sliding Rod and Rolling Cylinder

## 1. Instructions

This original mock combines statics, constrained kinematics and rolling-body kinetics.

- **Total:** 40 marks
- **Suggested time:** 75 minutes
- Use g = 9.81 m/s².
- Draw a free-body diagram or constraint sketch before writing equations.
- State directions and sign conventions.

## 2. Question 1 — beam under triangular loading (12 marks)

A 5 m simply supported beam carries a triangular downward load increasing linearly from zero at A to 3 kN/m at B. A 4 kN downward point load acts 2 m from A. Find the support reactions.

### Solution

The triangular resultant is

$$W=\frac12(5)(3)=7.5\text{ kN}.$$

It acts two-thirds of the span from A:

$$x_W=\frac23(5)=\frac{10}{3}\text{ m}.$$

Vertical equilibrium:

$$A_y+B_y=7.5+4=11.5\text{ kN}. \tag{1}$$

Moments about A:

$$5B_y-7.5\left(\frac{10}{3}\right)-4(2)=0.$$

$$\boxed{B_y=6.6\text{ kN},\quad A_y=4.9\text{ kN}.}$$

Check: both reactions are upward and add to the total downward load.

## 3. Question 2 — sliding rod constraint (12 marks)

A 5 m rod has one end on a horizontal floor and the other against a vertical wall. At an instant, its lower end is 3 m from the corner and moves right at 2 m/s. Its rightward acceleration is 1 m/s². Find the velocity and acceleration of the upper end.

### Solution

The geometry is

$$x^2+y^2=25.$$

At x=3 m,

$$y=\sqrt{25-9}=4\text{ m}.$$

Differentiate once:

$$xv_A+yv_B=0.$$

$$3(2)+4v_B=0,$$

$$\boxed{v_B=-1.5\text{ m/s}.}$$

Differentiate again:

$$v_A^2+x a_A+v_B^2+y a_B=0.$$

$$4+3(1)+2.25+4a_B=0.$$

$$\boxed{a_B=-2.3125\text{ m/s}^2.}$$

The upper end moves downward and accelerates downward.

## 4. Question 3 — rolling solid cylinder (12 marks)

A uniform solid cylinder of mass 10 kg and radius 0.20 m is pulled horizontally through its centre by a 30 N force. It rolls without slipping on a rough horizontal floor. Find its acceleration, angular acceleration, friction force and minimum coefficient of static friction.

### Solution

For a solid cylinder,

$$I_G=\frac12mR^2.$$

Take rightward acceleration and clockwise angular acceleration as positive. Friction acts leftward for the solution.

Translation:

$$P-f=ma.$$

Rotation about the centre:

$$fR=I_G\alpha.$$

Rolling constraint:

$$a=R\alpha.$$

Therefore,

$$f=\frac{I_G}{R^2}a=\frac12ma.$$

Substitute:

$$30-\frac12(10)a=10a.$$

$$\boxed{a=2.00\text{ m/s}^2\text{ right}.}$$

$$\boxed{\alpha=10.0\text{ rad/s}^2\text{ clockwise}.}$$

$$\boxed{f=10.0\text{ N left}.}$$

Since N=mg=98.1 N,

$$\boxed{\mu_{s,\min}=\frac{10}{98.1}=0.102.}$$

## 5. Question 4 — conceptual checks (4 marks)

**(a)** Why is the triangular-load resultant located closer to the larger-intensity end?

**Answer:** The load diagram is a triangle; its centroid lies one-third of the base from the larger-intensity side.

**(b)** Why does the sliding-rod acceleration equation contain velocity-squared terms?

**Answer:** They arise when differentiating the changing geometric coordinates a second time.

**(c)** Why must the rolling solution include a static-friction check?

**Answer:** The equations assume no slipping. If the required friction exceeds its available limit, that assumed motion is impossible.

**(d)** Does static friction always oppose the motion of the centre?

**Answer:** No. Its direction is determined by the tendency of relative slipping at the contact point.

## 6. Mark distribution

| Question | Marks |
|---|---:|
| Beam reactions | 12 |
| Sliding-rod kinematics | 12 |
| Rolling-cylinder kinetics | 12 |
| Conceptual checks | 4 |
| **Total** | **40** |

## 7. Final exam checklist

- Replace distributed loading by its correct resultant and location.
- Write the rigid-length constraint before differentiating.
- Include both velocity-squared terms in the second derivative.
- For rolling, combine translation, rotation and the no-slip constraint.
- Verify static-friction feasibility.
- Check units, signs and physical directions.

**The central skill in advanced mechanics is choosing the correct model first. Once the bodies, geometry and constraints are correct, the equations become systematic.**
