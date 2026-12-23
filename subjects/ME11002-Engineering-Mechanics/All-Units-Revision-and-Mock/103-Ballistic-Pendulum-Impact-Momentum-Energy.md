# Lesson 103 — Ballistic Pendulum: Impact, Momentum and Energy

## 1. The key idea: split the event into two stages

A ballistic pendulum is a classic example where momentum and energy must be used in different stages.

**Stage 1: impact.** A projectile embeds in a stationary suspended block. During the short collision, use conservation of linear momentum along the impact direction. Mechanical kinetic energy is not conserved because the impact is perfectly inelastic.

**Stage 2: upward swing.** The combined mass rises. After impact, use conservation of mechanical energy as it swings upward, assuming negligible air resistance and pivot friction.

Do not use one energy equation across the collision.

## 2. Worked problem

A projectile of mass 0.020 kg strikes a stationary suspended block of mass 2.00 kg and remains embedded in it. The impact occurs when the block is at the lowest point of its swing, and the projectile travels horizontally. Assume the block is suspended by a light vertical string (or an ideal massless two-force link) and the impact duration is short. Immediately after impact, the combined body swings upward through a vertical height of 0.10 m.

Find:
1. the speed of the combined body immediately after impact;
2. the initial speed of the projectile;
3. the kinetic energy lost during impact.

Use g = 9.81 m/s².

## 3. Stage 2 — speed immediately after impact

Let V be the speed just after impact. As the combined mass rises through height h, its kinetic energy converts into gravitational potential energy:

$$\frac12(M+m)V^2=(M+m)gh.$$

Cancel the combined mass:

$$V=\sqrt{2gh}.$$

$$V=\sqrt{2(9.81)(0.10)}.$$

$$\boxed{V\approx1.401\text{ m/s}.}$$

## 4. Stage 1 — conservation of momentum

Let u be the projectile's speed immediately before impact. The block is initially at rest.

At the lowest point, the ideal vertical suspension can exert an impulsive force only along the vertical direction. Its horizontal impulse is therefore zero; neglecting any other horizontal external impulse during the short collision,

$$mu=(M+m)V.$$

Hence,

$$u=\frac{M+m}{m}V.$$

Substitute:

$$u=\frac{2.020}{0.020}(1.401).$$

$$\boxed{u\approx141.5\text{ m/s}.}$$

## 5. Kinetic energy lost during impact

Initial kinetic energy:

$$T_1=\frac12mu^2.$$

$$T_1\approx\frac12(0.020)(141.5)^2\approx200.2\text{ J}.$$

Kinetic energy immediately after impact:

$$T_2=\frac12(M+m)V^2.$$

Using V²=2gh,

$$T_2=(M+m)gh.$$

$$T_2=(2.020)(9.81)(0.10)\approx1.982\text{ J}.$$

Thus, the kinetic energy lost during impact is

$$\Delta T=T_1-T_2.$$

$$\boxed{\Delta T\approx198.2\text{ J}.}$$

The large loss is consistent with a perfectly inelastic collision: the projectile remains embedded in the block.

## 6. Why the two conservation laws differ

- During impact, momentum is conserved along the direction in which external impulse is negligible.
- Kinetic energy is not conserved during the inelastic collision.
- During the subsequent swing, mechanical energy is conserved if dissipative effects are neglected.
- The suspension impulse may be large vertically, but it has no horizontal component under the stated vertical-string/two-force-link assumption. Horizontal momentum is therefore conserved during the short impact.

## 7. Practice problem

A 0.010 kg projectile embeds in a stationary 1.50 kg suspended block. The combined body rises by 0.08 m. Find the projectile's initial speed and the kinetic energy lost during impact.

**Answer check**

$$V=\sqrt{2(9.81)(0.08)}\approx1.253\text{ m/s}.$$

$$u=\frac{1.510}{0.010}(1.253)\approx189.2\text{ m/s}.$$

$$T_1=\frac12(0.010)(189.2)^2\approx178.97\text{ J}.$$

$$T_2=(1.510)(9.81)(0.08)\approx1.185\text{ J}.$$

$$\boxed{\Delta T\approx177.8\text{ J}.}$$

## 8. Common exam traps

- Do not conserve kinetic energy during an embedding collision.
- Do not use momentum conservation over the entire upward swing.
- Use the combined mass in the post-impact energy equation.
- The height is measured from the lowest post-impact position to the highest position.
- State the direction along which the impact momentum equation is applied.
