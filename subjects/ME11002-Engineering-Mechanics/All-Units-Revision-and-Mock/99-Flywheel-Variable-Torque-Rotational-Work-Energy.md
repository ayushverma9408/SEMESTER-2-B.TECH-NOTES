# Lesson 99 — Flywheel under Variable Torque: Rotational Work and Energy

## 1. Why use work-energy?

When torque varies with angular position, the angular-acceleration equation may not be constant. Rotational work-energy is often more direct:

$$T_1+U_{1\\to2}=T_2.$$

For a rigid body rotating about a fixed axis,

$$T=\\frac12I\\omega^2.$$

The work done by a torque is

$$U=\\int_{\\theta_1}^{\\theta_2}M(\\theta)\\,d\\theta.$$

The integral is the area under the torque-versus-angle graph.

## 2. Worked problem

A flywheel has constant mass moment of inertia 2 kg m² and initial angular speed 3 rad/s. A driving torque acts in the direction of rotation and varies with angular displacement according to

$$M(\\theta)=8+2\\theta\\text{ N m},$$

where θ is measured in radians from the initial position.

Find:
1. the angular speed after the flywheel turns through 4 rad;
2. the angular acceleration at that final position.

Neglect resistance.

## 3. Calculate the work done by torque

$$U=\\int_0^4(8+2\\theta)\\,d\\theta.$$

$$U=\\left[8\\theta+\\theta^2\\right]_0^4.$$

$$U=32+16=48\\text{ J}.$$

## 4. Apply rotational work-energy

Initial kinetic energy:

$$T_1=\\frac12(2)(3^2)=9\\text{ J}.$$

Final kinetic energy:

$$T_2=T_1+U=9+48=57\\text{ J}.$$

Therefore,

$$\\frac12(2)\\omega_2^2=57.$$

$$\\boxed{\\omega_2=\\sqrt{57}=7.55\\text{ rad/s}.}$$

## 5. Angular acceleration at θ = 4 rad

For rotation about a fixed axis,

$$\\sum M=I\\alpha.$$

At θ=4 rad,

$$M(4)=8+2(4)=16\\text{ N m}.$$

Thus,

$$\\alpha_2=\\frac{16}{2}.$$

$$\\boxed{\\alpha_2=8\\text{ rad/s}^2.}$$

Notice that angular acceleration is not constant: it increases as θ increases.

## 6. Check by differentiating the energy relation

From

$$\\frac12I\\omega^2=\\frac12I\\omega_0^2+\\int_0^\\theta M(\\phi)\\,d\\phi,$$

differentiate with respect to time:

$$I\\omega\\alpha=M(\\theta)\\omega.$$

For non-zero ω,

$$I\\alpha=M(\\theta),$$

which is exactly the rotational equation of motion.

This shows that the work-energy and torque equations are consistent.

## 7. Practice problem

A rotor has I=5 kg m² and initial angular speed 2 rad/s. A torque M(θ)=10+θ N m acts in the direction of rotation over 3 rad. Find its final angular speed and final angular acceleration.

**Answer check**

$$U=\\int_0^3(10+\\theta)d\\theta=30+4.5=34.5\\text{ J}.$$

Initial kinetic energy:

$$T_1=\\frac12(5)(2^2)=10\\text{ J}.$$

Thus T₂=44.5 J:

$$\\frac12(5)\\omega_2^2=44.5.$$

$$\\boxed{\\omega_2=\\sqrt{17.8}=4.22\\text{ rad/s}.}$$

At θ=3 rad, M=13 N m:

$$\\boxed{\\alpha_2=\\frac{13}{5}=2.6\\text{ rad/s}^2.}$$

## 8. Common exam traps

- Torque work uses angular displacement in radians.
- Do not multiply final torque by total angle when torque varies.
- The moment of inertia is about the actual fixed axis.
- Work-energy gives angular speed; use ΣM=Iα to obtain instantaneous angular acceleration.
- Check whether the torque assists or opposes the rotation before assigning its sign.
