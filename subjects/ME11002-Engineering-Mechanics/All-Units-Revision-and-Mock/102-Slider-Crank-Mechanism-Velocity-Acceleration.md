# Lesson 102 — Slider-Crank Mechanism: Velocity and Acceleration Analysis

## 1. Why slider-crank problems are challenging

A slider-crank converts the rotation of a crank into the straight-line motion of a slider. The connecting rod both translates and rotates, so its angular velocity and angular acceleration cannot be ignored.

The most reliable sequence is:

1. Write the geometric closure equation.
2. Differentiate it once for slider velocity.
3. Differentiate it again for slider acceleration.
4. Use the connecting-rod angle to find its angular motion.

## 2. Geometry and notation

Let:
- crank length be r;
- connecting-rod length be l;
- crank angle be θ measured anticlockwise from the line of slider motion;
- slider position be x measured to the right from the crank centre.

For the usual in-line slider-crank geometry,

$$x=r\\cos\\theta+\\sqrt{l^2-r^2\\sin^2\\theta}. \\tag{1}$$

The rod angle β below the line of slider motion is

$$\\beta=-\\sin^{-1}\\left(\\frac{r\\sin\\theta}{l}\\right). \\tag{2}$$

## 3. Worked problem

A slider-crank has:
- crank length r = 0.10 m;
- connecting-rod length l = 0.40 m;
- crank angle θ = 60°;
- constant crank angular velocity ω = 10 rad/s anticlockwise;
- crank angular acceleration α = 4 rad/s² anticlockwise.

Find the slider velocity and acceleration, and the angular velocity and angular acceleration of the connecting rod.

## 4. Slider velocity

Differentiate Equation (1) with respect to θ:

$$\\frac{dx}{d\\theta}=-r\\sin\\theta-\\frac{r^2\\sin\\theta\\cos\\theta}{\\sqrt{l^2-r^2\\sin^2\\theta}}.$$

Since θ changes with time,

$$v_B=\\dot x=\\frac{dx}{d\\theta}\\omega.$$

At θ=60°,

$$\\frac{dx}{d\\theta}\\approx-0.09769\\text{ m/rad}.$$

Therefore,

$$\\boxed{v_B\\approx-0.977\\text{ m/s}.}$$

The negative sign means the slider is moving left.

## 5. Slider acceleration

Differentiate again:

$$a_B=\\ddot x=\\frac{d^2x}{d\\theta^2}\\omega^2+\\frac{dx}{d\\theta}\\alpha.$$

At the given position,

$$\\frac{d^2x}{d\\theta^2}\\approx-0.03751\\text{ m/rad}^2.$$

Thus,

$$a_B=(-0.03751)(10^2)+(-0.09769)(4).$$

$$\\boxed{a_B\\approx-4.142\\text{ m/s}^2.}$$

The slider acceleration is towards the left.

**Important:** The second term, (dx/dθ)α, is needed because the crank itself has angular acceleration. Omitting it is a common error.

## 6. Connecting-rod angular velocity

Differentiate Equation (2):

$$\\dot\\beta=-\\frac{r\\cos\\theta}{\\sqrt{l^2-r^2\\sin^2\\theta}}\\omega.$$

At θ=60°,

$$\\boxed{\\omega_{rod}\\approx-1.280\\text{ rad/s}.}$$

The rod rotates clockwise at this instant.

## 7. Connecting-rod angular acceleration

Differentiate β twice:

$$\\ddot\\beta=\\frac{d^2\\beta}{d\\theta^2}\\omega^2+\\frac{d\\beta}{d\\theta}\\alpha.$$

For the given geometry at 60°,

$$\\frac{d\\beta}{d\\theta}\\approx-0.12804,$$

$$\\frac{d^2\\beta}{d\\theta^2}\\approx0.21813.$$

Therefore,

$$\\ddot\\beta=(0.21813)(100)+(-0.12804)(4).$$

$$\\boxed{\\alpha_{rod}\\approx21.30\\text{ rad/s}^2\\text{ anticlockwise}.}$$

The connecting rod's angular acceleration is anticlockwise even though its instantaneous angular velocity is clockwise. Angular velocity and angular acceleration need not have the same direction.

## 8. Practice problem

A slider-crank has r=0.08 m, l=0.32 m and crank angle 45°. The crank rotates anticlockwise at a constant 8 rad/s. Find the slider velocity.

**Answer check**

For constant crank speed, use

$$v_B=\\left[-r\\sin\\theta-\\frac{r^2\\sin\\theta\\cos\\theta}{\\sqrt{l^2-r^2\\sin^2\\theta}}\\right]\\omega.$$

Substitution gives

$$\\boxed{v_B\\approx-0.616\\text{ m/s}.}$$

The slider moves left.

## 9. Exam checklist

- Define the crank angle and positive slider direction.
- Use geometric closure before writing velocity equations.
- Apply the chain rule when differentiating with respect to time.
- Include both terms in the acceleration equation.
- Distinguish angular velocity from angular acceleration of the connecting rod.
