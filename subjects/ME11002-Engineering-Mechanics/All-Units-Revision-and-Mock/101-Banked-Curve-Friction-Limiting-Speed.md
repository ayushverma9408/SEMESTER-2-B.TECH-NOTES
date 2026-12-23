# Lesson 101 — Banked Curve with Friction: Limiting Speed

## 1. The physical model

A vehicle moves around a banked curve of radius r. The road is inclined at angle θ to the horizontal. The normal reaction is perpendicular to the road, while friction acts along the road.

At the design speed, no friction is required. At a speed above the design speed, the vehicle tends to slide up the bank, so friction acts down the slope. At the limiting high speed, friction reaches μN.

This lesson derives the high-speed limit rather than memorising a formula.

## 2. Worked problem

A vehicle negotiates a banked curve of radius 50 m. The banking angle is 15° and the coefficient of static friction between tyres and road is 0.20.

Find:
1. the speed for which no lateral friction is required;
2. the maximum speed before outward slipping begins.

Use g = 9.81 m/s².

## 3. Draw the force directions

At the maximum speed:

- weight mg acts vertically downward;
- normal reaction N acts perpendicular to the road;
- limiting friction μN acts down the bank, towards the centre of the curve.

Resolve forces horizontally towards the centre and vertically upward.

Horizontal inward equation:

$$N\\sin\\theta+\\mu N\\cos\\theta=\\frac{mv^2}{r}. \\tag{1}$$

Vertical equilibrium:

$$N\\cos\\theta-\\mu N\\sin\\theta-mg=0. \\tag{2}$$

From Equation (2),

$$N(\\cos\\theta-\\mu\\sin\\theta)=mg.$$

Therefore,

$$N=\\frac{mg}{\\cos\\theta-\\mu\\sin\\theta}.$$

Substitute into Equation (1):

$$\\frac{v_{\\max}^2}{r}=g\\frac{\\sin\\theta+\\mu\\cos\\theta}{\\cos\\theta-\\mu\\sin\\theta}.$$

Hence,

$$\\boxed{v_{\\max}=\\sqrt{rg\\frac{\\sin\\theta+\\mu\\cos\\theta}{\\cos\\theta-\\mu\\sin\\theta}}.}$$

## 4. Numerical calculation

For the given data,

$$v_{\\max}=\\sqrt{50(9.81)\\frac{\\sin15^\\circ+0.20\\cos15^\\circ}{\\cos15^\\circ-0.20\\sin15^\\circ}}.$$

$$\\boxed{v_{\\max}\\approx15.57\\text{ m/s}.}$$

This is approximately 56.1 km/h.

## 5. Design speed: no friction

If friction is zero, the equations become

$$N\\sin\\theta=\\frac{mv_0^2}{r},$$

$$N\\cos\\theta=mg.$$

Dividing,

$$\\tan\\theta=\\frac{v_0^2}{rg}.$$

Thus,

$$v_0=\\sqrt{rg\\tan\\theta}.$$

For this curve,

$$\\boxed{v_0\\approx11.46\\text{ m/s}.}$$

The design speed is lower than the maximum speed because friction can help the vehicle negotiate the curve at higher speed.

## 6. What changes at low speed?

At speeds below the design speed, the vehicle tends to slide down the bank. Friction then acts up the bank. The friction direction is not a fixed property of the road: it depends on the impending relative motion.

## 7. Practice problem

A curve has radius 80 m, banking angle 10° and coefficient of static friction 0.15. Find the design speed and the maximum speed before outward slipping.

**Answer check**

$$v_0=\\sqrt{80(9.81)\\tan10^\\circ}\\approx11.76\\text{ m/s}.$$

$$v_{\\max}=\\sqrt{80(9.81)\\frac{\\sin10^\\circ+0.15\\cos10^\\circ}{\\cos10^\\circ-0.15\\sin10^\\circ}}.$$

$$\\boxed{v_{\\max}\\approx15.85\\text{ m/s}.}$$

## 8. Common exam traps

- Centripetal force is not an additional force; it is the net inward force.
- At maximum speed, friction acts down the bank.
- At the design speed, friction is zero.
- Resolve normal reaction and friction into both vertical and inward components.
- Check the denominator and the assumed friction direction before using the limiting formula.
