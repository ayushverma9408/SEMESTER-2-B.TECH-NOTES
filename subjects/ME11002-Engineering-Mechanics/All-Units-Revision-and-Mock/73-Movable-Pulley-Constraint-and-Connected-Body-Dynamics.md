# Lesson 73 — Movable Pulley Constraint and Connected-Body Dynamics

## 1. Why the acceleration relation is not 1:1

For a fixed pulley, the two ends of a single inextensible string move equal distances in opposite directions.

For a movable pulley, two string segments change length when the pulley moves. Therefore, the free end must move twice as far as the movable pulley.

This geometric constraint must be derived before writing Newton's equations.

## 2. Worked problem

A 6 kg block A rests on a smooth horizontal table. It is connected by a light string that passes around a smooth movable pulley carrying a 4 kg block B. The other end of the string is fixed to the ceiling.

Find the acceleration of each block and the string tension. Take \(g=9.81\text{ m/s}^2\). Assume the string remains taut.

## 3. Step 1 — derive the string constraint

Let \(y\) be the downward displacement of the movable pulley and \(x\) the displacement of A towards the fixed end of the string.

The two supporting segments each change by \(y\). The free segment changes by \(x\) in the opposite sense. Constant total string length gives

$$
x-2y=\text{constant}.
$$

Differentiate twice:

$$
v_A=2v_B,\qquad a_A=2a_B
$$

in magnitude, with A moving towards the fixed end as B moves downward.

**Do not assume equal accelerations.** The factor 2 comes from the two rope segments supporting the movable pulley.

## 4. Step 2 — free-body equations

For block A, take motion towards the fixed end as positive:

$$
T=m_Aa_A.
$$

For the movable pulley and block B together, take downward as positive. Two string segments pull upward, each with tension T:

$$
m_Bg-2T=m_Ba_B.
$$

The ideal movable pulley is massless, so its force balance transmits the two tensions to the attached block.

## 5. Step 3 — combine with the constraint

Since \(a_A=2a_B\),

$$
T=6(2a_B)=12a_B.
$$

Substitute into the equation for B:

$$
4(9.81)-2(12a_B)=4a_B.
$$

$$
39.24=28a_B.
$$

Therefore,

$$
\boxed{a_B=1.401\text{ m/s}^2\text{ downward}}
$$

and

$$
\boxed{a_A=2.803\text{ m/s}^2\text{ towards the fixed end}}.
$$

Tension is

$$
T=6a_A=6(2.803),
$$

so

$$
\boxed{T=16.82\text{ N}}.
$$

## 6. Checks

- The movable pulley is supported by \(2T=33.64\) N, less than B's weight of 39.24 N. Therefore B accelerates downward.
- A's acceleration is twice B's, consistent with the string geometry.
- The net force on B is \(39.24-33.64=5.60\) N, giving \(5.60/4=1.40\text{ m/s}^2\).

## 7. Common traps

1. Writing \(a_A=a_B\) as if the pulley were fixed.
2. Using only one tension force on the movable pulley.
3. Treating the pulley and attached block as separate moving bodies when the pulley is massless and rigidly attached.
4. Forgetting that the two supporting segments both change length.
5. Writing the constraint after solving the dynamics instead of before.

## 8. Challenge practice

### Problem A

If block A has mass 8 kg and B has mass 6 kg, with the same ideal arrangement, determine both accelerations and T.

**Answer check:** \(a_B=1.549\text{ m/s}^2\) downward, \(a_A=3.098\text{ m/s}^2\), \(T=24.78\text{ N}\).

### Problem B

If B moves downward by 0.15 m, how far does A move?

**Answer:** 0.30 m towards the fixed end.

### Problem C

Why is the upward force on the movable pulley \(2T\), not T?

**Answer:** Two separate string segments pull upward on the pulley, and each carries the same tension for an ideal massless string and smooth pulley.

## 9. Exam method

**Draw the rope path → write constant string length → differentiate for acceleration relation → draw FBDs → apply Newton's second law → solve simultaneously → check directions.**
