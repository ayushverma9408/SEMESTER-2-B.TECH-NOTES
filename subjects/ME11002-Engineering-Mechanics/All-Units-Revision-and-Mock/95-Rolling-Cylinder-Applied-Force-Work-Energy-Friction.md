# Lesson 95 — Rolling Cylinder with an Applied Force: Dynamics and Energy Cross-Check

## 1. The key decision

For rolling without slipping, translation and rotation are linked:

$$a_G=R\alpha,\qquad v_G=R\omega.$$

The direction of friction should not be guessed. Assume a direction, write both the translation and rotation equations, and let the sign of the answer determine the actual direction.

## 2. Worked problem

A uniform solid cylinder of mass 10 kg and radius 0.20 m rests on a rough horizontal floor. A horizontal force of 30 N is applied through its centre towards the right. The cylinder rolls without slipping.

Find:

1. the acceleration of its centre;
2. the angular acceleration;
3. the friction force and its direction;
4. the minimum coefficient of static friction required.

Use g = 9.81 m/s².

## 3. Free-body diagram reasoning

The horizontal forces are:

- applied force P = 30 N to the right;
- static friction f at the contact point, initially assumed to act to the left.

The normal reaction and weight cancel vertically.

For a solid cylinder,

$$I_G=\frac12mR^2=\frac12(10)(0.20)^2=0.20\text{ kg m}^2.$$

## 4. Translation equation

Taking right as positive,

$$P-f=ma_G. \tag{1}$$

## 5. Rotation equation

The applied force passes through the centre, so it produces no moment about G. Friction produces the torque.

Taking clockwise rotation as positive,

$$fR=I_G\alpha. \tag{2}$$

For rolling to the right, clockwise angular acceleration is positive and

$$a_G=R\alpha. \tag{3}$$

From (2) and (3),

$$fR=I_G\frac{a_G}{R}.$$

$$f=\frac{I_G}{R^2}a_G=\frac12ma_G.$$

Substitute into Equation (1):

$$P-\frac12ma_G=ma_G.$$

$$a_G=\frac{P}{(3/2)m}=\frac{30}{15}.$$

$$\boxed{a_G=2.00\text{ m/s}^2\text{ to the right}.}$$

Then

$$\boxed{\alpha=\frac{2}{0.20}=10.0\text{ rad/s}^2\text{ clockwise}.}$$

And

$$f=\frac12(10)(2)=\boxed{10\text{ N to the left}.}$$

The positive result agrees with the assumed friction direction.

## 6. Static-friction check

The normal reaction is

$$N=mg=98.1\text{ N}.$$

For no slipping,

$$f\leq\mu_sN.$$

Thus,

$$\mu_s\geq\frac{10}{98.1}.$$

$$\boxed{\mu_{s,\min}=0.102.}$$

If the available coefficient is below this value, the no-slip solution is not physically possible.

## 7. Work-energy cross-check

Suppose the cylinder starts from rest and rolls 2 m without slipping under the same constant force.

The applied force does work

$$W_P=Ps=30(2)=60\text{ J}.$$

Static friction does no net work at the instantaneous contact point for ideal rolling on a stationary floor. The work becomes translational plus rotational kinetic energy:

$$60=\frac12mv^2+\frac12I_G\omega^2.$$

Using ω=v/R and I_G=mR²/2,

$$60=\frac12mv^2+\frac14mv^2=\frac34mv^2.$$

$$v^2=\frac{60}{7.5}=8.$$

$$\boxed{v=2.828\text{ m/s}.}$$

The dynamics result gives a=2 m/s², so

$$v^2=2as=2(2)(2)=8,$$

which agrees exactly.

## 8. Practice problem

A solid cylinder of mass 6 kg and radius 0.15 m is pulled horizontally through its centre by a 24 N force. It rolls without slipping on a horizontal floor. Find a, α, friction and the minimum μs.

**Answer check**

For a solid cylinder, I/R² = m/2.

$$a=\frac{24}{(3/2)(6)}=\boxed{2.667\text{ m/s}^2}.$$

$$\alpha=\frac{2.667}{0.15}=\boxed{17.78\text{ rad/s}^2}.$$

$$f=\frac12ma=\boxed{8.00\text{ N left}}.$$

$$\mu_{s,\min}=\frac{8}{6(9.81)}=\boxed{0.136}. $$

## 9. Common exam traps

- A force through the centre has zero moment about the centre.
- Static friction can point opposite to the applied force; it supplies the torque needed for rolling.
- The rolling condition is a kinematic constraint, not a force law.
- Always verify that the required static friction is within its limit.
- Use energy as an independent check, not as a replacement for the friction feasibility test.
