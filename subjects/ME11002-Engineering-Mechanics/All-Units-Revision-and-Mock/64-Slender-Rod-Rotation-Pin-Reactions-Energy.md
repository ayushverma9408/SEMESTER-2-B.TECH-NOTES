# Lesson 64 — Slender-Rod Rotation: Angular Acceleration, Energy and Pin Reactions

> A rotating rigid body can be analysed with a moment equation about the fixed pin, then checked using the centre-of-mass equations. The pin reaction is not generally equal to the rod's weight.

## Problem

A uniform slender rod of length 2 m and mass 6 kg is pinned at one end O. It is initially horizontal and released from rest. Find:
1. Its initial angular acceleration.
2. The initial pin reactions.
3. Its angular speed when it reaches the vertically downward position.
4. The vertical pin reaction at that instant.

Neglect air resistance and use $g=9.81$ m/s².

## Step 1: Mass moment of inertia about the pin

For a uniform slender rod:

$$I_G=\frac{1}{12}mL^2$$

Using the parallel-axis theorem:

$$I_O=I_G+m\left(\frac L2\right)^2$$

$$I_O=\frac{1}{12}mL^2+\frac14mL^2
=\frac13mL^2$$

For the given rod:

$$I_O=\frac13(6)(2^2)=8\text{ kg m}^2$$

## Step 2: Initial angular acceleration

Take moments about the fixed pin O. The pin reactions have zero moment about O.

$$\sum M_O=I_O\alpha$$

Initially, the weight acts at the midpoint, 1 m from O:

$$mg\left(\frac L2\right)=I_O\alpha$$

$$6(9.81)(1)=8\alpha$$

$$\boxed{\alpha=7.3575\text{ rad/s}^2}$$

The rod starts rotating clockwise.

## Step 3: Initial pin reactions

At release, angular velocity is zero, so the centre of mass has no normal (centripetal) acceleration at that instant. Its tangential acceleration is:

$$a_G=\alpha\frac L2=7.3575(1)=7.3575\text{ m/s}^2$$

It is vertically downward.

Horizontal force equation:

$$O_x=ma_{Gx}=0$$

Thus:

$$\boxed{O_x=0}$$

Take upward as positive vertically:

$$O_y-mg=-ma_G$$

$$O_y=6(9.81)-6(7.3575)$$

$$\boxed{O_y=14.715\text{ N upward}}$$

The upward reaction is smaller than the rod's weight because the centre of mass accelerates downward.

## Step 4: Angular speed at the bottom using energy

The centre of mass drops by L/2 = 1 m.

Loss in gravitational potential energy equals rotational kinetic energy about O:

$$mg\frac L2=\frac12I_O\omega^2$$

$$6(9.81)(1)=\frac12(8)\omega^2$$

$$\boxed{\omega=3.836\text{ rad/s}}$$

## Step 5: Pin reaction at the bottom

At the bottom, the centre of mass is 1 m below O. Its acceleration is centripetal and directed upward towards O:

$$a_G=\omega^2\frac L2$$

Using the energy result:

$$a_G=(3.836)^2(1)\approx14.715\text{ m/s}^2$$

Vertical force equation:

$$O_y-mg=ma_G$$

$$O_y=6(9.81)+6(14.715)$$

$$\boxed{O_y\approx147.15\text{ N upward}}$$

The reaction is much larger at the bottom because the rod must have a substantial upward centripetal acceleration.

## Important distinctions

- At release, $\omega=0$, so the centre has no centripetal acceleration; its acceleration is tangential.
- At the bottom, the rod's angular velocity is nonzero. The centre's acceleration is centripetal; its tangential component is zero at that instant because gravity's moment about O is zero.
- The pin reaction changes during the motion.
- Moment equation about a fixed point is especially useful because the unknown pin forces produce no moment about that point.

## Practice

1. Derive the initial angular acceleration for a uniform rod released from rest at an angle $\theta$ below the horizontal, with the centre of mass located at L/2 from the pin.
2. If the rod length is doubled but mass is unchanged, how does the initial angular acceleration change?
3. Explain why the pin reaction at the bottom is greater than the rod's weight.

**Answers:** 1. With the rod at angle θ below horizontal, the initial gravitational moment magnitude is $mg(L/2)\cos\theta$, so $\alpha=(3g/2L)\cos\theta$ while gravity tends to rotate it downward. 2. It halves because $\alpha=3g/(2L)$. 3. The pin must both support the weight and provide the upward centripetal acceleration.

---
**End of Lesson 64.**