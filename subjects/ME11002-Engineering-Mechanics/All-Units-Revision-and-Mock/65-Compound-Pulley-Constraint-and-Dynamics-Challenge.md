# Lesson 65 — Compound-Pulley Constraint and Dynamics Challenge

## 1. What makes this problem difficult?

In a compound-pulley problem, the tension in an ideal rope is the same in every segment of that rope, but the **acceleration of a movable pulley is not generally equal to the acceleration of the free end**.

The safe method is:

1. Draw the rope and mark every segment whose length can change.
2. Write the total rope-length equation.
3. Differentiate it once for velocity and twice for acceleration.
4. Draw a separate free-body diagram for each moving body.
5. Use Newton's second law with one consistent sign convention.

Assume massless, inextensible ropes and frictionless, massless pulleys unless stated otherwise.

## 2. The displacement constraint

Consider one movable pulley carrying block B. One end of the rope is fixed to the ceiling. The rope passes around the movable pulley, then over a fixed pulley, and its free end carries block A.

Let downward displacement of B be \(y_B\), and upward displacement of A be \(y_A\). The two rope segments supporting the movable pulley each lengthen by \(y_B\), while the free-end segment shortens by \(y_A\).

Ignoring constant portions of the rope,

$$
L=2y_B-y_A+\text{constant}.
$$

Since rope length is constant,

$$
2y_B-y_A=\text{constant}.
$$

Differentiating:

$$
2v_B-v_A=0
\quad\Rightarrow\quad
v_A=2v_B.
$$

Differentiating again:

$$
a_A=2a_B.
$$

The directions are opposite: if B moves downward, A moves upward. The factor 2 comes from the **two changing rope segments**, not from the number of pulleys visible in the sketch.

## 3. Worked problem — determine motion and rope tension

A 5 kg block A hangs from the free end of the rope. A 16 kg block B is attached to the movable pulley. The system is released from rest. Find:

- the direction of motion;
- the acceleration of each block;
- the rope tension.

Take \(g=9.81\text{ m/s}^2\). Assume ideal pulleys and rope.

### Step 1: Choose positive directions

Take A upward as positive and B downward as positive. The constraint is

$$
a_A=2a_B.
$$

Let \(a_B=a\). Then \(a_A=2a\).

### Step 2: FBD of block A

For A, tension acts upward and weight acts downward:

$$
T-m_Ag=m_Aa_A.
$$

Substitute \(m_A=5\) kg:

$$
T-49.05=5(2a),
$$

so

$$
T=49.05+10a. \tag{1}
$$

### Step 3: FBD of block B and its movable pulley

Two rope segments pull upward, so the total upward rope force is \(2T\). Weight acts downward:

$$
m_Bg-2T=m_Ba_B.
$$

Substitute \(m_B=16\) kg:

$$
156.96-2T=16a. \tag{2}
$$

### Step 4: Solve

Put equation (1) into equation (2):

$$
156.96-2(49.05+10a)=16a.
$$

$$
58.86=36a.
$$

Therefore,

$$
\boxed{a_B=1.635\text{ m/s}^2\text{ downward}}
$$

and

$$
\boxed{a_A=3.270\text{ m/s}^2\text{ upward}}.
$$

From equation (1),

$$
T=49.05+10(1.635)
$$

$$
\boxed{T=65.40\text{ N}}.
$$

### Step 5: Check the equations

For A:

$$
65.40-49.05=5(3.270)=16.35\text{ N}.
$$

For B:

$$
156.96-2(65.40)=16(1.635)=26.16\text{ N}.
$$

Both equations balance.

## 4. General result for this arrangement

For a free-end mass \(m_A\) and a movable-pulley load \(m_B\), with A moving opposite to B and \(a_A=2a_B\), the signed acceleration of B (downward positive) is

$$
\boxed{a_B=\frac{(m_B-2m_A)g}{m_B+4m_A}}.
$$

Interpretation:

- If \(m_B>2m_A\), B accelerates downward.
- If \(m_B<2m_A\), B accelerates upward.
- If \(m_B=2m_A\), the system has zero acceleration when released from rest.

This result assumes the same ideal arrangement and no additional applied forces.

## 5. Common traps

1. **Using \(a_A=a_B\):** wrong for this rope geometry. The correct ratio comes from rope length.
2. **Putting only \(T\) on the movable pulley:** two rope segments support it, so the upward force is \(2T\).
3. **Giving the two blocks the same positive direction:** choose directions that reflect the constraint, or retain signs consistently.
4. **Assuming the heavier block must descend:** pulley mechanical advantage changes the comparison. Here the relevant threshold is \(m_B=2m_A\).
5. **Using one FBD for the entire system too early:** separate FBDs make the tension and acceleration relation clear.

## 6. Challenge practice

### Problem A

A 4 kg block is attached to the free end and a 14 kg block to the movable pulley. Find the acceleration and tension after release.

**Answer check:** B moves downward; \(a_B=1.962\text{ m/s}^2\), \(a_A=3.924\text{ m/s}^2\), and \(T=54.94\text{ N}\) (approximately).

### Problem B

For the same arrangement, what mass \(m_B\) makes the system remain in equilibrium when released from rest if \(m_A=7\) kg?

**Answer:** \(m_B=2m_A=14\) kg.

### Problem C — reasoning

If the movable pulley is replaced by a rigid support that redirects the rope but does not move, what happens to the acceleration ratio? Explain from the rope-length equation rather than memorising a rule.

## 7. Exam method to remember

**Rope geometry → length equation → acceleration constraint → separate FBDs → Newton's equations → sign and unit check.**

Do not begin with force equations until the kinematic constraint is established.
