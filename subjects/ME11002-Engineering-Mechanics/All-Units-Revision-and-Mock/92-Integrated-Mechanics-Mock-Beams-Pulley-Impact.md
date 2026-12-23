# Lesson 92 — Integrated Engineering Mechanics Mock: Beam, Massive Pulley and Oblique Impact

## 1. Paper instructions

This original challenge paper combines beam equilibrium, connected-body dynamics with pulley inertia, and oblique impact.

- **Total:** 40 marks
- **Suggested time:** 75 minutes
- Use \(g=9.81\text{ m/s}^2\).
- State sign conventions clearly.
- Attempt the questions before checking the solutions.

## 2. Question 1 — beam with an applied couple (12 marks)

An 8 m simply supported beam carries a 12 kN downward load 2 m from A, a 6 kN downward load 6 m from A, and a 10 kN m clockwise couple. Find the vertical reactions.

### Solution

Vertical equilibrium:

\[
A_y+B_y=12+6=18\text{ kN}.
\]

Taking anticlockwise moments about A:

\[
8B_y-12(2)-6(6)-10=0.
\]

\[
\boxed{B_y=7.25\text{ kN}},\qquad
\boxed{A_y=10.75\text{ kN}}.
\]

## 3. Question 2 — blocks connected over a massive pulley (14 marks)

A 4 kg block on a smooth table is connected to a hanging 3 kg block over a uniform solid disk pulley of mass 2 kg and radius 0.20 m. Find the acceleration, both tensions and pulley angular acceleration.

### Solution

For the pulley:

\[
I=\frac12(2)(0.20)^2=0.04\text{ kg m}^2.
\]

The effective inertia term is

\[
\frac{I}{r^2}=\frac{0.04}{0.04}=1\text{ kg}.
\]

Thus,

\[
a=\frac{m_Bg}{m_A+m_B+I/r^2}
=\frac{3(9.81)}{4+3+1}.
\]

\[
\boxed{a=3.679\text{ m/s}^2}.
\]

\[
T_A=m_Aa=\boxed{14.72\text{ N}}.
\]

\[
T_B=m_B(g-a)=\boxed{18.39\text{ N}}.
\]

\[
\alpha=\frac{a}{r}=\boxed{18.40\text{ rad/s}^2}.
\]

## 4. Question 3 — oblique impact of smooth spheres (10 marks)

Two smooth spheres have masses 2 kg and 3 kg. Their normal velocities before impact are +6 m/s and −1 m/s. Their tangential velocities are +2 m/s and +1 m/s. The coefficient of restitution is 0.5.

Find both velocity vectors after impact.

### Solution

Normal momentum:

\[
2(6)+3(-1)=2v_{An}+3v_{Bn}.
\]

\[
2v_{An}+3v_{Bn}=9.
\tag{1}
\]

Restitution:

\[
v_{Bn}-v_{An}=0.5[6-(-1)]=3.5.
\tag{2}
\]

Solving (1) and (2):

\[
\boxed{v_{An}=-0.30\text{ m/s}},\qquad
\boxed{v_{Bn}=3.20\text{ m/s}}.
\]

Tangential components are unchanged:

\[
v_{At}=2\text{ m/s},\qquad v_{Bt}=1\text{ m/s}.
\]

Therefore,

\[
\boxed{\vec v_A=(-0.30\hat i+2\hat j)\text{ m/s}},
\]

\[
\boxed{\vec v_B=(3.20\hat i+1\hat j)\text{ m/s}}.
\]

## 5. Question 4 — conceptual reasoning (4 marks)

**(a)** Why are the two tensions different in a massive-pulley system?

**Answer:** Their difference creates the torque needed to angularly accelerate the pulley.

**(b)** Why does a smooth impact preserve tangential velocity components?

**Answer:** The contact impulse acts along the common normal, so there is no tangential impulse to change the tangential components.

## 6. Mark distribution

| Question | Marks |
|---|---:|
| Beam equilibrium | 12 |
| Massive pulley | 14 |
| Oblique impact | 10 |
| Conceptual reasoning | 4 |
| **Total** | **40** |

## 7. Final checklist

- Did you include the applied couple in the beam moment equation?
- Did you distinguish the two tensions around a massive pulley?
- Did you use \(I/r^2\) in the coupled acceleration equation?
- Did you apply restitution only along the line of impact?
- Did you preserve tangential components for smooth spheres?
- Did you check the final signs and units?

**A difficult mechanics question becomes manageable when each body, interaction, and constraint is modelled separately before equations are combined.**
