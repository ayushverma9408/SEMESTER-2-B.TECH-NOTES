# Lesson 12 — Unit I Challenging Mock Test and Worked Solutions

<text color="secondary">ME11002 Engineering Mechanics · Unit I · Practice assessment · 50 marks</text>

This is an original practice paper designed to test modelling, FBDs, equilibrium, friction and multi-step reasoning. It is not an official university question paper.

## Instructions

- Draw a free-body diagram for every mechanics problem.
- State the assumed direction of impending motion before assigning limiting friction.
- Use $g=9.81\text{ m/s}^2$ where needed.
- Convert belt wrap angles to radians.
- Show intermediate steps and units.

## Section A — Concepts and short calculations (5 × 2 = 10 marks)

### Q1. Static friction

A 100 N block rests on a horizontal floor. A 20 N horizontal force is applied. The coefficient of static friction is 0.40. Find the friction force.

### Q2. Moment

A 50 N downward force acts 0.6 m to the right of point O. Find the signed moment about O, taking counterclockwise as positive.

### Q3. Angle of repose

A block is just about to slide on a rough plane at $30^\circ$. Find the coefficient of static friction.

### Q4. Belt friction

State the capstan equation and the unit that must be used for the wrap angle.

### Q5. Equivalent force-couple system

What additional quantity must be introduced when a force is shifted to a different point on a rigid body?

## Section B — Standard-to-challenging problems (4 × 5 = 20 marks)

### Q6. Pulling a block at an angle

A 400 N block rests on a horizontal floor. A force P acts at $30^\circ$ above the horizontal. The coefficient of static friction is 0.25. Find P for impending rightward motion.

### Q7. Inclined plane

A 500 N block rests on a $20^\circ$ rough plane. The coefficient of static friction is 0.30. Determine whether it can remain at rest without any external force parallel to the plane.

### Q8. Ladder

A uniform 5 m ladder weighs 250 N and rests against a smooth wall. Its foot is 3 m from the wall. A 500 N person stands 4 m along the ladder from the foot. Find the minimum coefficient of friction at the floor.

### Q9. Belt friction

A rope wraps through $180^\circ$ around a fixed post. The coefficient of friction is 0.30 and the slack-side tension is 120 N. Find the maximum tight-side tension at impending slip.

## Section C — Integrated reasoning (2 × 10 = 20 marks)

### Q10. Connected blocks and friction limits

A 150 N block A rests on a horizontal rough table and is connected over a smooth pulley to a hanging 50 N block B. The coefficient of static friction between A and the table is 0.25.

1. Draw separate FBDs.
2. Find the maximum available static friction.
3. Determine whether the system can remain at rest.
4. State what additional information is needed to calculate acceleration after sliding begins.

### Q11. Wedge with friction

A wedge with a top surface inclined at $12^\circ$ to the horizontal and descending toward the right is driven to the right beneath a guided vertical load of 4 kN. The floor under the wedge is smooth. The coefficient of friction between wedge and load is 0.20. Neglect wedge weight.

1. Identify the direction of friction on the load.
2. Derive the horizontal driving force.
3. Calculate its value.

---

# Worked Answer Key

## Section A

### A1. Static friction

Normal reaction:

$$N=100\text{ N}$$

Maximum static friction:

$$F_{\max}=0.40(100)=40\text{ N}$$

The applied force is only 20 N, so static friction adjusts to 20 N.

**Answer:** 20 N to the left. It is not at limiting friction.

### A2. Moment

The downward force to the right of O produces clockwise rotation:

$$M_O=-(50)(0.6)=-30\text{ N m}$$

**Answer:** $-30$ N m.

### A3. Angle of repose

At limiting equilibrium:

$$\mu_s=\tan30^\circ=0.577$$

### A4. Belt friction

$$\frac{T_1}{T_2}=e^{\mu\theta}$$

The wrap angle $\theta$ must be in radians.

### A5. Force relocation

Add a couple equal to the moment of the original force about the new point. This preserves the external effect on the rigid body.

## Section B

### B6. Pulling at an angle

At impending rightward motion, friction acts left.

Vertical equilibrium:

$$N=400-P\sin30^\circ$$

Limiting friction:

$$F=0.25N$$

Horizontal equilibrium:

$$P\cos30^\circ=0.25(400-P\sin30^\circ)$$

Rearrange:

$$P(\cos30^\circ+0.25\sin30^\circ)=100$$

$$P=\frac{100}{0.8660+0.125}$$

$$P\approx100.9\text{ N}$$

Check:

$$N=400-100.9(0.5)\approx349.6\text{ N}$$

$$F_{\max}=0.25(349.6)\approx87.4\text{ N}$$

The horizontal component of P is approximately 87.4 N, as required.

### B7. Block on an incline

Down-plane weight component:

$$W\sin20^\circ=500(0.3420)=171.0\text{ N}$$

Normal reaction:

$$N=500\cos20^\circ=469.85\text{ N}$$

Maximum friction:

$$F_{\max}=0.30(469.85)=140.96\text{ N}$$

Since the required friction 171.0 N exceeds 140.96 N, equilibrium is impossible. The block tends to slide down the plane.

### B8. Ladder

The ladder forms a 3-4-5 triangle. The top is 4 m above the floor.

The ladder's centre is 2.5 m along the ladder, so its horizontal distance from the foot is:

$$x_L=2.5\left(\frac{3}{5}\right)=1.5\text{ m}$$

The person's horizontal distance is:

$$x_P=4\left(\frac{3}{5}\right)=2.4\text{ m}$$

Take moments about the foot A:

$$4N_B=250(1.5)+500(2.4)$$

$$N_B=\frac{375+1200}{4}=393.75\text{ N}$$

Horizontal equilibrium:

$$F_A=393.75\text{ N}$$

Vertical equilibrium:

$$N_A=250+500=750\text{ N}$$

At limiting equilibrium:

$$\mu_{\min}=\frac{393.75}{750}=0.525$$

### B9. Belt friction

Convert angle:

$$\theta=180^\circ=\pi\text{ rad}$$

Use the capstan equation:

$$T_1=120e^{0.30\pi}$$

$$T_1\approx307.9\text{ N}$$

## Section C

### C10. Connected blocks

**FBD of B:** Tension T upward and weight 50 N downward. If the system is at rest:

$$T=50\text{ N}$$

**FBD of A:** Normal reaction upward, weight downward, tension horizontally toward the pulley, and friction opposite the impending motion.

Normal reaction:

$$N=150\text{ N}$$

Maximum static friction:

$$F_{\max}=0.25(150)=37.5\text{ N}$$

For A to remain at rest, friction would need to balance the 50 N tension. Since:

$$50>37.5$$

static equilibrium is impossible. Block B tends to move downward.

To calculate acceleration after sliding begins, the coefficient of **kinetic** friction is required. The static coefficient alone does not determine the sliding friction in the usual Coulomb model.

### C11. Wedge

The wedge moves to the right and raises the guided load. The load tends to move upward relative to the wedge surface. Therefore, friction on the load acts down the inclined contact surface.

Let N be the normal reaction and $\mu N$ the limiting friction.

Vertical equilibrium of the load:

$$N\cos\alpha-\mu N\sin\alpha=W$$

Thus:

$$N=\frac{W}{\cos\alpha-\mu\sin\alpha}$$

Horizontal driving force:

$$P=N(\sin\alpha+\mu\cos\alpha)$$

Therefore:

$$P=W\frac{\sin\alpha+\mu\cos\alpha}{\cos\alpha-\mu\sin\alpha}$$

Equivalently, with $\phi=\tan^{-1}\mu$:

$$P=W\tan(\alpha+\phi)$$

Now:

$$\phi=\tan^{-1}(0.20)=11.31^\circ$$

$$P=4\tan(12^\circ+11.31^\circ)\text{ kN}$$

$$P\approx1.72\text{ kN}$$

---

## Self-assessment

| Score | Interpretation |
|---|---|
| 40–50 | Strong command of Unit I; practise unfamiliar configurations |
| 32–39 | Good foundation; revisit the questions where FBD or friction direction was difficult |
| 22–31 | Revise equilibrium and friction modelling before attempting another mock |
| Below 22 | Rework Lessons 01–10 slowly, drawing every FBD yourself |

## Final Unit I checklist

- [ ] Resolve forces into components correctly.
- [ ] Calculate moments using perpendicular distances or components.
- [ ] Replace a force at a new point with an equivalent force-couple system.
- [ ] Draw complete FBDs for rigid bodies and connected bodies.
- [ ] Write all three planar equilibrium equations.
- [ ] Distinguish static friction from limiting friction.
- [ ] Determine friction direction from impending relative motion.
- [ ] Solve inclined-plane and angled-force problems.
- [ ] Analyse ladders and wedges using separate FBDs.
- [ ] Apply the capstan equation using radians.
- [ ] Verify every contact's friction limit and physical consistency.

**Unit I practice sequence complete.** Before moving to Unit II, try the mock test without looking at the worked solutions.
