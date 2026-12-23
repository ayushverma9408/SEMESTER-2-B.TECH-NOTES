# Lesson 43 — Direct Central Impact and Coefficient of Restitution

> **Goal:** Solve one-dimensional collisions using conservation of momentum and the coefficient of restitution.

## 1. What is impact?

Impact is an interaction occurring over a short time interval, during which the contact forces may be large and cause abrupt changes in velocity.

In a **direct central impact**, the mass centres of the two bodies move along the same straight line before and after impact. The problem can be treated as one-dimensional.

## 2. Line of impact and sign convention

Choose one positive direction along the line of impact. Use signed velocities:
- Rightward velocity is positive if right is chosen positive.
- Leftward velocity is negative.
- Do not change the sign convention halfway through.

Let $u_1,u_2$ be velocities immediately before impact and $v_1,v_2$ immediately after impact.

## 3. Conservation of momentum

If external impulse is negligible during impact:

$$m_1u_1+m_2u_2=m_1v_1+m_2v_2$$

This gives one equation.

## 4. Coefficient of restitution

The coefficient of restitution $e$ is the ratio of relative speed of separation to relative speed of approach, measured along the line of impact:

$$\boxed{e=\frac{v_2-v_1}{u_1-u_2}}$$

This displayed form assumes body 1 approaches body 2 from behind along the chosen positive direction, so $u_1-u_2>0$ and separation has $v_2-v_1\geq0$. More generally, use magnitudes of the relative normal velocities.

For ordinary passive impacts:

$$0\leq e\leq1$$

- $e=1$: perfectly elastic impact in the normal direction.
- $e=0$: perfectly plastic impact in the normal direction; the bodies have equal normal velocities immediately after impact.
- $0<e<1$: partially elastic impact.

Momentum conservation plus restitution gives two equations for the two unknown final velocities.

## 5. Worked example — two colliding particles

A 2 kg particle moves right at 6 m/s and strikes a 3 kg particle initially at rest. The coefficient of restitution is 0.5. Find both velocities after impact.

Take right positive.

**Momentum:**

$$2(6)+3(0)=2v_1+3v_2$$

$$12=2v_1+3v_2\tag{1}$$

**Restitution:**

$$v_2-v_1=0.5(6-0)=3$$

Thus:

$$v_2=v_1+3$$

Substitute in (1):

$$12=2v_1+3(v_1+3)$$

$$5v_1=3\Rightarrow\boxed{v_1=0.6\text{ m/s}}$$

$$\boxed{v_2=3.6\text{ m/s}}$$

Both particles move right after impact, and particle 2 moves faster, so they separate.

## 6. Useful direct-impact formulae

For two bodies with signed initial velocities and the standard approach direction:

$$v_1=\frac{m_1u_1+m_2u_2-m_2e(u_1-u_2)}{m_1+m_2}$$

$$v_2=\frac{m_1u_1+m_2u_2+m_1e(u_1-u_2)}{m_1+m_2}$$

These are obtained by solving the momentum and restitution equations. The equation form should always be checked against the actual approach direction.

## 7. Worked example — one body initially moving left

A 1 kg particle moving right at 4 m/s approaches a 1 kg particle moving left at 2 m/s. The coefficient of restitution is 0.75. Find the velocities after impact.

Take right positive:

$$u_1=4,\qquad u_2=-2$$

Momentum:

$$4-2=v_1+v_2\Rightarrow v_1+v_2=2$$

Restitution:

$$v_2-v_1=0.75[4-(-2)]=4.5$$

Solving:

$$\boxed{v_1=-1.25\text{ m/s},\qquad v_2=3.25\text{ m/s}}$$

The first particle reverses direction. This is not an error: the signs show the physical directions.

## 8. Kinetic-energy loss in a direct impact

For a two-body direct impact with negligible external impulse, the loss of total kinetic energy is:

$$\boxed{\Delta T_{loss}=\frac12\mu(1-e^2)(u_1-u_2)^2}$$

where the reduced mass is:

$$\mu=\frac{m_1m_2}{m_1+m_2}$$

This formula assumes the relative approach speed is $|u_1-u_2|$. It shows that kinetic energy is conserved only when $e=1$ for a nonzero approach speed.

For the first example, $\mu=6/5=1.2$ kg and:

$$\Delta T_{loss}=\frac12(1.2)(1-0.25)(6^2)=16.2\text{ J}$$

## 9. Common exam traps

1. Using restitution as a ratio of absolute speeds rather than relative speeds.
2. Forgetting the negative sign of a body initially moving left.
3. Assuming momentum and kinetic energy are both conserved.
4. Applying the one-dimensional restitution equation directly to tangential components in an oblique impact.
5. Using post-impact velocities in the approach-speed term.

## 10. Practice

**A.** A 2 kg body at 5 m/s strikes a stationary 2 kg body. If $e=1$, find the final velocities.

Momentum: $10=2v_1+2v_2$. Restitution: $v_2-v_1=5$.

$$\boxed{v_1=0,\qquad v_2=5\text{ m/s}}$$

**B.** If two bodies have equal velocities immediately after direct impact, what is $e$?

**Answer:** $e=0$, provided their relative approach speed was nonzero.

**C.** Does $e=0.6$ mean 60% of the initial kinetic energy remains?

**Answer:** No. The coefficient relates relative speeds. Kinetic-energy loss depends on masses, relative approach speed and $1-e^2$.

---
**Next:** Lesson 44 extends impact analysis to two dimensions by resolving velocity into normal and tangential components.