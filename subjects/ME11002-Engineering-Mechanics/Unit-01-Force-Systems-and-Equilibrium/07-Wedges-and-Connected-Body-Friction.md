# Lesson 07 — Wedges and Connected-Body Friction

> **Problem-solving focus:** A wedge is a separate rigid body. Draw an FBD for the load and another for the wedge. The contact forces must be equal and opposite, but their components depend on the contact geometry.

## 1. What is a wedge?

A wedge is a simple machine with one or more inclined contact surfaces. A horizontal force applied to a wedge can produce a much larger force in another direction.

Wedges are used to:
- Raise or lower heavy loads.
- Separate or tighten components.
- Adjust and hold machine parts.
- Convert horizontal motion into vertical motion.

The mechanical advantage comes from geometry, but friction can make insertion and removal much harder.

## 2. The two-body FBD rule

For a wedge supporting a load, isolate:

**Body 1: the load**
- Its weight.
- Any external force.
- Normal reaction from the wedge.
- Friction at the wedge-load interface.
- Any wall or guide reaction.

**Body 2: the wedge**
- The applied driving force.
- Its weight, if relevant.
- The equal-and-opposite contact force from the load.
- The floor normal and floor friction, if the floor is rough.

The force exerted by the wedge on the load and the force exerted by the load on the wedge are an action-reaction pair. They are equal in magnitude and opposite in direction, but act on different bodies.

## 3. Wedge angle and friction angle

For a contact with coefficient of friction $\mu$:

$$\phi=\tan^{-1}\mu$$

The friction force acts along the contact surface, while the normal reaction acts perpendicular to it.

At impending sliding, the resultant contact reaction is inclined at angle $\phi$ to the normal. This is often a faster way to draw the resultant contact force, but only after the direction of impending relative motion has been identified.

## 4. Worked problem — driving a wedge under a vertical load

A wedge has a top surface inclined at $\alpha=10^\circ$ to the horizontal and **descending toward the right**. It is driven horizontally to the right beneath a 5 kN vertical load. With this orientation, translating the wedge right raises the guided load. The floor under the wedge is smooth. The coefficient of friction between the wedge and load is $\mu=0.20$. Find the horizontal force required for impending upward movement of the load. Neglect the wedge's weight and assume the load is guided so that it moves vertically.

### Step 1: Identify relative motion

As the wedge moves right, its inclined surface raises the load. The load tends to move upward relative to the wedge's contact surface. Friction on the load acts down the contact surface.

### Step 2: Define contact forces

Let $N$ be the normal reaction at the wedge-load interface. The limiting friction is:

$$F=\mu N$$

### Step 3: Equilibrium of the load

Resolve the contact forces into horizontal and vertical components. With the chosen geometry:

$$N\cos\alpha-\mu N\sin\alpha=W$$

Therefore:

$$N=\frac{W}{\cos\alpha-\mu\sin\alpha}$$

### Step 4: Horizontal force on the wedge

The horizontal component of the contact force opposing wedge insertion is:

$$P=N(\sin\alpha+\mu\cos\alpha)$$

Substitute for $N$:

$$P=W\frac{\sin\alpha+\mu\cos\alpha}{\cos\alpha-\mu\sin\alpha}$$

Using $\phi=\tan^{-1}\mu$, this can also be written:

$$P=W\tan(\alpha+\phi)$$

### Step 5: Numerical result

$$\phi=\tan^{-1}(0.20)=11.31^\circ$$

$$P=5\tan(10^\circ+11.31^\circ)\text{ kN}$$

$$P\approx1.95\text{ kN}$$

**Answer:** Approximately 1.95 kN of horizontal force is required under the stated idealized assumptions.

**Interpretation:** The applied force is much smaller than the supported load because the wedge trades a longer horizontal travel for a smaller lifting force. Friction increases the required driving force.

## 5. Why wedge questions are easy to get wrong

- Treating the wedge and load as one body when the contact force is needed.
- Drawing the friction force in the same direction on both interacting bodies.
- Using the wedge angle from the vertical when the formula assumes it is measured from the horizontal.
- Ignoring the friction between wedge and floor when the floor is rough.
- Forgetting wedge weight when the question says it is significant.
- Using a raising formula for a lowering or withdrawal problem.

## 6. Connected bodies with friction

A connected-body problem may involve two blocks, a string, a pulley and one or more rough surfaces.

The reliable approach is:
1. Draw a separate FBD for every block.
2. Mark the tension direction along the string.
3. Decide the possible direction of motion of each block.
4. Draw friction opposite the relative sliding tendency at each contact.
5. Use the same string tension on both sides only for an ideal massless string over an ideal frictionless pulley.
6. Apply equilibrium equations to each body.
7. Add limiting-friction equations only at contacts that are actually at impending slip.

Do not assume every contact is simultaneously at limiting friction unless the problem states or the analysis establishes that condition.

## 7. Worked problem — two blocks connected over a smooth pulley

A 100 N block A rests on a rough horizontal table and is connected by a light string over a smooth pulley to a hanging 40 N block B. The coefficient of static friction between A and the table is 0.30. Determine whether the system can remain at rest.

### FBD of block B

For equilibrium:

$$T=40\text{ N}$$

### FBD of block A

The normal reaction is:

$$N=100\text{ N}$$

Maximum static friction:

$$F_{\max}=0.30(100)=30\text{ N}$$

For horizontal equilibrium of A, the required friction would have to equal the tension:

$$F=T=40\text{ N}$$

But $40>30$. Static friction is insufficient.

**Conclusion:** The system cannot remain at rest; block B tends to move downward and block A to the right. This conclusion uses only the static-friction limit. A kinetic-friction coefficient would be needed to calculate the acceleration after sliding begins.

## 8. Challenging practice problems

### Problem A — Wedge formula interpretation

For a wedge raising a guided vertical load with a smooth floor, explain why the friction force at the load-wedge interface increases the required horizontal driving force.

**Answer:** Friction opposes the relative sliding needed to raise the load. Its horizontal component adds to the resistance against wedge insertion, so a larger driving force is needed.

### Problem B — Connected blocks: equilibrium test

A 150 N block on a horizontal table is connected over a smooth pulley to a hanging 35 N block. The coefficient of static friction under the table block is 0.25. Can the system remain at rest?

**Solution**

$$F_{\max}=0.25(150)=37.5\text{ N}$$

The hanging block would require a string tension of 35 N for equilibrium. Since $35<37.5$, static equilibrium is possible.

### Problem C — A common conceptual trap

In a two-body wedge problem, the friction force on the load points down the contact surface. What is the direction of the friction force on the wedge at the same contact?

**Answer:** It is equal and opposite to the friction force on the load, because the two are an action-reaction pair.

## 9. Exam method for wedge problems

Before calculating, write these four statements on your rough page:

1. Which body is about to move?
2. Which way does it move relative to the contact surface?
3. Which way does friction act on that body?
4. What is the equal-and-opposite contact force on the other body?

Then draw both FBDs and write equations. This small routine prevents most sign and direction errors.

---
**Next:** Belt friction and the capstan relation.
