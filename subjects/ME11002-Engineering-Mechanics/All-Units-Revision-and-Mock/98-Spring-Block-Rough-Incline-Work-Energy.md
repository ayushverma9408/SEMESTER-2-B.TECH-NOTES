# Lesson 98 — Block, Spring and Friction on an Inclined Plane

## 1. The central idea

A spring can first assist or resist motion depending on its deformation. Friction always opposes the actual or impending relative motion at the contact surface.

For a block moving down a rough incline while stretching a spring:

- gravity does positive work;
- kinetic friction does negative work;
- the spring does negative work.

The work-energy method handles all three without needing the acceleration at every instant.

## 2. Worked problem

A 5 kg block is projected down a 30° rough incline with initial speed 2 m/s. It is attached to a spring of stiffness 200 N/m, initially unstretched. The spring lies along the incline and stretches as the block moves down.

The coefficient of kinetic friction is 0.20. Find the distance travelled before the block first comes momentarily to rest.

Use g = 9.81 m/s².

## 3. Identify the work terms

Let s be the distance travelled down the incline.

### Work by gravity

The component of weight down the plane is

$$mg\\sin30^\\circ=5(9.81)(0.5)=24.525\\text{ N}.$$

Thus,

$$U_g=24.525s.$$

### Work by friction

Normal reaction:

$$N=mg\\cos30^\\circ=5(9.81)(0.8660)=42.478\\text{ N}.$$

Kinetic friction:

$$f_k=\\mu_kN=0.20(42.478)=8.496\\text{ N}.$$

It acts up the plane, so

$$U_f=-8.496s.$$

### Work by the spring

The spring force grows from zero to ks. Its work is

$$U_s=-\\frac12ks^2=-100s^2.$$

## 4. Apply work-energy

Initial kinetic energy:

$$T_1=\\frac12mv_0^2=\\frac12(5)(2^2)=10\\text{ J}.$$

At the first stopping point, final kinetic energy is zero:

$$T_1+U_g+U_f+U_s=T_2.$$

$$10+24.525s-8.496s-100s^2=0.$$

Therefore,

$$100s^2-16.029s-10=0.$$

Using the positive quadratic root,

$$s=\\frac{16.029+\\sqrt{16.029^2+4000}}{200}.$$

$$\\boxed{s\\approx0.406\\text{ m}.}$$

The negative root is not physically relevant because distance travelled down the incline is positive.

## 5. Physical interpretation

The block does not stop because friction alone balances gravity. It stops momentarily because the spring has stored enough energy to remove the block's kinetic energy after accounting for the net work of gravity and friction.

At the stopping instant, the block may subsequently reverse direction. The question asks only for its first stopping position.

## 6. A useful threshold check

If the block were released from rest with the spring initially unstretched, the non-zero turning point would satisfy

$$mg(\\sin\\theta-\\mu_k\\cos\\theta)s=\\frac12ks^2.$$

For s>0,

$$s=\\frac{2mg(\\sin\\theta-\\mu_k\\cos\\theta)}{k}.$$

This expression is positive only if gravity's component down the plane exceeds the kinetic-friction magnitude.

## 7. Practice problem

A 4 kg block is projected down a 30° incline at 1.5 m/s. It stretches an initially unstretched spring of stiffness 160 N/m. The coefficient of kinetic friction is 0.15. Find the first stopping distance.

**Answer check**

$$N=4(9.81)\\cos30^\\circ=33.98\\text{ N},$$

$$f_k=0.15(33.98)=5.097\\text{ N}.$$

Initial kinetic energy is 4.5 J and the net constant driving force is

$$4(9.81)\\sin30^\\circ-5.097=14.523\\text{ N}.$$

Energy equation:

$$4.5+14.523s-80s^2=0.$$

$$\\boxed{s\\approx0.323\\text{ m}.}$$

## 8. Common exam traps

- Do not use μN with N=mg on an incline; the normal reaction is mg cosθ here.
- Friction work is negative while the block moves down the plane.
- Spring energy is (1/2)ks², not ks.
- Select the physically meaningful positive root.
- A momentary stop does not automatically mean permanent equilibrium.
