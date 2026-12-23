# Lesson 104 — Integrated Mechanics Mock: Banked Curve, Slider-Crank and Impact

## 1. Instructions

This original mock tests three different areas of Engineering Mechanics: friction on a banked curve, rigid-body mechanism kinematics and a two-stage impact-energy problem.

- **Total:** 40 marks
- **Suggested time:** 75 minutes
- Use g = 9.81 m/s².
- State directions and sign conventions.
- Attempt the questions before reading the worked solutions.

## 2. Question 1 — banked curve with friction (12 marks)

A vehicle negotiates a banked curve of radius 50 m. The banking angle is 15° and the coefficient of static friction is 0.20.

Find the design speed (no friction) and the maximum speed before outward slipping.

### Solution

At design speed, friction is zero:

$$v_0=\\sqrt{rg\\tan\\theta}.$$

$$v_0=\\sqrt{50(9.81)\\tan15^\\circ}.$$

$$\\boxed{v_0\\approx11.46\\text{ m/s}.}$$

At maximum speed, friction acts down the bank:

$$v_{max}=\\sqrt{rg\\frac{\\sin\\theta+\\mu\\cos\\theta}{\\cos\\theta-\\mu\\sin\\theta}}.$$

$$\\boxed{v_{max}\\approx15.57\\text{ m/s}.}$$

## 3. Question 2 — slider-crank kinematics (14 marks)

A slider-crank has crank length 0.10 m, connecting-rod length 0.40 m, crank angle 60°, crank angular velocity 10 rad/s anticlockwise and crank angular acceleration 4 rad/s² anticlockwise.

Find slider velocity and acceleration.

### Solution

Slider position:

$$x=r\\cos\\theta+\\sqrt{l^2-r^2\\sin^2\\theta}.$$

Differentiate:

$$v_B=\\frac{dx}{d\\theta}\\omega.$$

At the given instant,

$$\\frac{dx}{d\\theta}\\approx-0.09769\\text{ m/rad}.$$

Thus,

$$\\boxed{v_B\\approx-0.977\\text{ m/s}.}$$

For acceleration:

$$a_B=\\frac{d^2x}{d\\theta^2}\\omega^2+\\frac{dx}{d\\theta}\\alpha.$$

Using d²x/dθ²≈−0.03751 m/rad²,

$$a_B=(-0.03751)(100)+(-0.09769)(4).$$

$$\\boxed{a_B\\approx-4.142\\text{ m/s}^2.}$$

Both velocity and acceleration are directed left at this instant.

## 4. Question 3 — ballistic pendulum (10 marks)

A 0.020 kg projectile embeds in a stationary 2.00 kg suspended block. The combined body rises 0.10 m after impact. Find the projectile's initial speed and the kinetic energy lost during impact.

### Solution

First use energy for the upward swing:

$$V=\\sqrt{2gh}=\\sqrt{2(9.81)(0.10)}.$$

$$V\\approx1.401\\text{ m/s}.$$

Then use momentum during impact:

$$mu=(M+m)V.$$

$$u=\\frac{2.020}{0.020}(1.401).$$

$$\\boxed{u\\approx141.5\\text{ m/s}.}$$

Initial projectile kinetic energy is approximately 200.2 J. Post-impact kinetic energy is

$$T_2=(M+m)gh\\approx1.982\\text{ J}.$$

Therefore,

$$\\boxed{\\Delta T\\approx198.2\\text{ J}.}$$

## 5. Question 4 — conceptual checks (4 marks)

**(a)** Why is friction directed down the bank at maximum speed?

**Answer:** At high speed the vehicle tends to slide outward and up the bank. Friction opposes that impending relative motion.

**(b)** Why does slider acceleration contain a term involving crank angular acceleration?

**Answer:** The chain rule gives a contribution from the time variation of crank angular velocity as well as the geometric second derivative.

**(c)** Why is kinetic energy not conserved during the projectile-block impact?

**Answer:** The projectile embeds in the block, making the collision perfectly inelastic; some mechanical energy is transformed into other forms.

**(d)** Which conservation law is used for the upward swing?

**Answer:** Mechanical energy conservation, assuming negligible dissipative effects.

## 6. Mark distribution

| Question | Marks |
|---|---:|
| Banked curve | 12 |
| Slider-crank kinematics | 14 |
| Ballistic pendulum | 10 |
| Conceptual checks | 4 |
| **Total** | **40** |

## 7. Final exam checklist

- Draw the force directions before resolving banked-curve forces.
- Distinguish design speed from limiting speed.
- Write the slider-crank geometry before differentiating.
- Use the chain rule for both velocity and acceleration.
- Separate the impact stage from the swing stage.
- Use momentum for the inelastic impact and energy for the subsequent rise.

**A strong mechanics solution is not a collection of memorised formulas. It is a sequence of correct physical models, each applied to the stage where its assumptions hold.**
