# Lesson 100 — Integrated Engineering Mechanics Mock: Beam, Spring-Incline and Flywheel

## 1. Instructions

This original mock tests three different modelling skills: distributed-load equilibrium, work-energy with friction and a spring, and rotational work under variable torque.

- **Total:** 40 marks
- **Suggested time:** 75 minutes
- Use g = 9.81 m/s².
- Show sign conventions and intermediate steps.
- Attempt each question before reading its solution.

## 2. Question 1 — trapezoidal beam loading (12 marks)

An 8 m simply supported beam carries a downward distributed load varying linearly from 2 kN/m at A to 6 kN/m at B. A 10 kN downward point load acts 2 m from A.

Find the support reactions, shear force at x=4 m and bending moment at x=4 m.

### Solution

Split the trapezoid into a rectangle and a triangle.

Rectangle:

$$W_1=2(8)=16\text{ kN},\quad x_1=4\text{ m}.$$

Triangle:

$$W_2=\frac12(8)(4)=16\text{ kN},\quad x_2=\frac23(8)=5.333\text{ m}.$$

Vertical equilibrium:

$$A_y+B_y=16+16+10=42\text{ kN}.$$

Moments about A:

$$8B_y=16(4)+16(5.333)+10(2).$$

$$\boxed{B_y=21.167\text{ kN},\quad A_y=20.833\text{ kN}.}$$

At x=4 m, the partial distributed load is 8 kN from the rectangle and 4 kN from the triangle:

$$V(4)=20.833-10-8-4.$$

$$\boxed{V(4)=-1.167\text{ kN}.}$$

The partial-load moment about the cut is 8(2)+4(4/3)=21.333 kN m:

$$M(4)=20.833(4)-10(2)-21.333.$$

$$\boxed{M(4)=42.0\text{ kN m}.}$$

## 3. Question 2 — spring, friction and incline (14 marks)

A 5 kg block is projected down a 30° rough incline at 2 m/s. It is attached to an initially unstretched spring of stiffness 200 N/m along the incline. The coefficient of kinetic friction is 0.20. Find the distance travelled before it first comes momentarily to rest.

### Solution

Normal reaction:

$$N=mg\cos30^\circ=42.478\text{ N}.$$

Kinetic friction:

$$f_k=0.20(42.478)=8.496\text{ N}.$$

Gravity does work 24.525s J, friction does work −8.496s J, and the spring does work −100s² J.

Initial kinetic energy is 10 J. At the first stopping point:

$$10+24.525s-8.496s-100s^2=0.$$

$$100s^2-16.029s-10=0.$$

Taking the positive root,

$$\boxed{s\approx0.406\text{ m}.}$$

## 4. Question 3 — flywheel under variable torque (10 marks)

A flywheel has I=2 kg m² and initial angular speed 3 rad/s. A driving torque M(θ)=8+2θ N m acts through 4 rad. Find final angular speed and final angular acceleration.

### Solution

Work done:

$$U=\int_0^4(8+2\theta)d\theta=48\text{ J}.$$

Initial rotational kinetic energy:

$$T_1=\frac12(2)(3^2)=9\text{ J}.$$

Final energy:

$$T_2=9+48=57\text{ J}.$$

$$\frac12(2)\omega_2^2=57.$$

$$\boxed{\omega_2=7.55\text{ rad/s}.}$$

At θ=4 rad, torque is 16 N m:

$$\alpha_2=\frac{16}{2}=\boxed{8\text{ rad/s}^2}. $$

## 5. Question 4 — conceptual reasoning (4 marks)

**(a)** Why is a trapezoidal load conveniently split into a rectangle and triangle?

**Answer:** Each component has a simple resultant and a known centroid location, making the total force and moment easier to calculate.

**(b)** Why is spring work negative while a block stretches the spring?

**Answer:** The spring force acts opposite to the block's displacement, so it removes mechanical energy from the block.

**(c)** Why integrate a variable torque over angle?

**Answer:** Rotational work is the integral of torque with respect to angular displacement; a single final torque value cannot represent the work.

**(d)** Does zero velocity at a turning point imply zero acceleration?

**Answer:** No. The body can be momentarily at rest while acceleration is non-zero and points toward the subsequent motion.

## 6. Mark distribution

| Question | Marks |
|---|---:|
| Trapezoidal beam | 12 |
| Spring and rough incline | 14 |
| Variable-torque flywheel | 10 |
| Conceptual reasoning | 4 |
| **Total** | **40** |

## 7. Final checklist

- Decompose the trapezoid and locate both component resultants.
- Use the partial distributed load when analysing an internal beam section.
- Draw the incline forces and determine the direction of friction from the motion.
- Include spring energy as one-half k s squared.
- Integrate variable torque with respect to angle.
- Distinguish angular speed from angular acceleration.

**The common thread across these questions is modelling: identify the load, constraint or energy transfer before choosing the equation.**
