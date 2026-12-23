# Lesson 69 — Connected Blocks, Incline Friction and Impending Slip

## 1. Why this is more than a standard pulley problem

When a block on a rough incline is connected to a hanging block, do not assume the system moves just because one weight looks larger.

First test whether static friction can hold the system. Only if the required static friction exceeds its limiting value should you switch to kinetic friction and calculate acceleration.

The order matters:

1. Assume equilibrium and calculate the friction required.
2. Compare it with \(f_{s,\max}=\mu_sN\).
3. If equilibrium is impossible, decide the actual direction of motion.
4. Use kinetic friction in Newton's equations.

## 2. Worked problem

A 10 kg block A rests on a \(30^\circ\) rough incline. It is connected by a light inextensible string passing over a smooth fixed pulley to a hanging 8 kg block B.

The coefficient of static friction between A and the incline is \(\mu_s=0.25\), and the coefficient of kinetic friction is \(\mu_k=0.20\).

Determine whether the system remains at rest. If it moves, find the acceleration and string tension. Take \(g=9.81\text{ m/s}^2\).

## 3. Step 1 — test equilibrium before assuming motion

If the system is at rest, block B has

$$
T=m_Bg=8(9.81)=78.48\text{ N}.
$$

For block A, the component of its weight down the plane is

$$
m_Ag\sin30^\circ=10(9.81)(0.5)=49.05\text{ N}.
$$

The tension tends to pull A up the plane. To keep A at rest, friction must act down the plane with magnitude

$$
f_s=T-m_Ag\sin30^\circ
$$

$$
f_s=78.48-49.05=29.43\text{ N}.
$$

The normal reaction is

$$
N=m_Ag\cos30^\circ
=84.96\text{ N}.
$$

Maximum available static friction:

$$
f_{s,\max}=\mu_sN
=0.25(84.96)=21.24\text{ N}.
$$

Since

$$
29.43>21.24,
$$

static equilibrium is impossible. The hanging block B moves downward and A moves up the incline.

**Important:** friction acts down the incline because it opposes A's impending upward motion.

## 4. Step 2 — use kinetic friction

Once sliding begins,

$$
f_k=\mu_kN=0.20(84.96)=16.99\text{ N}.
$$

Choose positive directions as:

- A: up the incline;
- B: vertically downward.

Both blocks have the same acceleration magnitude \(a\), because the connecting string has one moving segment at each block.

## 5. Step 3 — Newton's equation for block A

Along the incline:

$$
T-m_Ag\sin30^\circ-f_k=m_Aa.
$$

Substitute:

$$
T-49.05-16.99=10a.
$$

Therefore,

$$
T-66.04=10a. \tag{1}
$$

## 6. Step 4 — Newton's equation for block B

For the hanging block, downward is positive:

$$
m_Bg-T=m_Ba.
$$

$$
78.48-T=8a. \tag{2}
$$

Add equations (1) and (2):

$$
78.48-66.04=18a.
$$

Hence,

$$
\boxed{a=0.691\text{ m/s}^2}.
$$

Substitute into equation (2):

$$
T=78.48-8(0.691),
$$

so

$$
\boxed{T=72.95\text{ N}}.
$$

Thus B accelerates downward and A accelerates up the incline.

## 7. Physical checks

- The acceleration is positive in the directions selected after the slip test.
- The tension is less than the hanging block's weight because B accelerates downward.
- Kinetic friction is less than the maximum static friction because \(\mu_k<\mu_s\).
- The same acceleration magnitude applies to both blocks for this single fixed-pulley arrangement.

## 8. Common exam traps

1. **Starting with kinetic friction:** first establish that static equilibrium is impossible.
2. **Using \(f_s=\mu_sN\) in every static problem:** static friction is whatever value equilibrium requires, up to its maximum.
3. **Choosing friction direction from the hanging block alone:** determine the impending motion of the block on the incline.
4. **Giving the two blocks independent accelerations:** one inextensible string over a fixed pulley gives equal acceleration magnitudes.
5. **Adding friction to the hanging block's equation:** friction acts only at the contact between A and the incline.

## 9. Challenge practice

### Problem A

Keep the same geometry and masses, but let \(\mu_s=0.40\). Can the system remain at rest?

**Answer check:** Required static friction is 29.43 N; maximum available is \(0.40(84.96)=33.98\) N. Static equilibrium is possible.

### Problem B

For the original data, calculate the acceleration if \(\mu_k=0.10\).

**Answer check:** \(f_k=8.496\) N and \(a\approx1.162\text{ m/s}^2\), with B downward.

### Problem C — concept

If the hanging mass is slowly increased, what condition marks the first instant of impending motion?

**Answer:** The required static friction reaches its limiting value, \(f_s=\mu_sN\).

## 10. Exam sequence

**Equilibrium test → limiting static friction → direction of impending motion → kinetic friction → separate FBDs → Newton's equations → sign check.**
