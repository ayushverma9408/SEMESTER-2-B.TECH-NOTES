# ME11002 — Unit I Question Bank: Force Systems, Equilibrium and Friction

**Course:** Engineering Mechanics · **Unit:** I · **Syllabus duration:** 9 hours

**Official scope:** Equivalent force systems; equilibrium of rigid bodies; Coulomb friction and applications to wedges and belts.

**Question provenance:** Original practice and textbook-style questions aligned with the subject lessons and prescribed statics texts. No question below is claimed to be an exact textbook exercise or verified PYQ.

[Central exam-preparation hub](README.md) · [ME11002 course guide](course-guides/ME11002.md) · [Unit I subject lessons](../subjects/ME11002-Engineering-Mechanics/Unit-01-Force-Systems-and-Equilibrium/)

---

## 1. Syllabus checklist

- [ ] Force vectors, components and coplanar force systems.
- [ ] Resultant force and resultant moment.
- [ ] Moment of a force; Varignon's theorem.
- [ ] Couples and couple moment.
- [ ] Equivalent force-couple systems and shifting a force.
- [ ] Free-body diagrams and support reactions.
- [ ] Rigid-body equilibrium: \(\sum F_x=0,\sum F_y=0,\sum M=0\).
- [ ] Coulomb dry friction; static, limiting and kinetic friction.
- [ ] Angle of friction and angle of repose.
- [ ] Horizontal and inclined-plane friction.
- [ ] Wedges and connected-body friction.
- [ ] Belt friction and capstan equation.
- [ ] Integrated equilibrium problems with multiple contacts.

## 2. Formula and concept sheet

### 2.1 Force components and resultant

For a force \(F\) at angle \(\theta\) counterclockwise from +x:

$$F_x=F\cos\\theta,\\qquad F_y=F\\sin\\theta$$

$$R_x=\\sum F_x,\\qquad R_y=\\sum F_y$$

$$R=\\sqrt{R_x^2+R_y^2},\\qquad \\theta_R=\\operatorname{atan2}(R_y,R_x)$$

Use component signs to identify the correct quadrant.

### 2.2 Moment and couple

$$M_O=F d_\\perp$$

For position \((x,y)\) and force components \((F_x,F_y)\):

$$M_O=xF_y-yF_x$$

In the standard 2D sign convention, counterclockwise is positive and clockwise is negative.

Varignon's theorem: the moment of a force about a point equals the sum of the moments of its components about that point.

For a couple:

$$M_c=Fd$$

A couple has zero resultant force and a nonzero moment; its moment is independent of the reference point.

### 2.3 Equivalent force-couple system

For a coplanar system referred to point O:

$$\\vec R=\\sum\\vec F$$

$$M_O=\\sum M_O(\\vec F)+\\sum M_{couple}$$

When a force is shifted to a different point, retain the same force and add the moment of the original force about the new point.

### 2.4 Rigid-body equilibrium

$$\\sum F_x=0,\\qquad\\sum F_y=0,\\qquad\\sum M_O=0$$

Choose the moment centre strategically to eliminate unknown reactions where possible.

### 2.5 Coulomb friction

For static contact:

$$0\\leq F_s\\leq\\mu_sN$$

At impending slip:

$$F_{lim}=\\mu_sN$$

During sliding in the ideal Coulomb model:

$$F_k=\\mu_kN$$

Angle of friction:

$$\\tan\\phi=\\mu_s$$

Angle of repose for a block just about to slide on a plane:

$$\\tan\\theta_r=\\mu_s$$

**Critical rule:** Static friction is not automatically \(\mu_sN\). It takes the value required for equilibrium up to the limiting value.

### 2.6 Inclined plane

For a block of weight W on a plane at angle \(\theta\):

$$W_{parallel}=W\\sin\\theta,\\qquad W_{normal}=W\\cos\\theta$$

If no other force has a normal component:

$$N=W\\cos\\theta$$

For impending upward motion, friction acts down the plane. For impending downward motion, friction acts up the plane.

### 2.7 Belt friction

At impending slip:

$$\\frac{T_1}{T_2}=e^{\\mu\\beta}$$

- \(T_1\): tight-side tension.
- \(T_2\): slack-side tension.
- \(\mu\): coefficient of friction.
- \(\beta\): angle of contact in radians.

Power transmitted by a moving belt:

$$P=(T_1-T_2)v$$

The equality capstan relation is the limiting condition; do not use it automatically for a belt that is not at impending slip.

---

## 3. Free-body diagram and modelling checklist

Before writing equations:

1. Decide exactly which body or connected set of bodies is isolated.
2. Draw a clean outline of that body only.
3. Replace supports and contacts with idealized reaction forces.
4. Show weight through the centre of gravity where appropriate.
5. Show cable tension along the cable, pulling away from the body.
6. At a rough contact, show normal reaction perpendicular to the surface and friction tangential to it.
7. Decide the likely impending relative motion before assigning friction direction.
8. Mark dimensions, angles, axes and the positive moment convention.
9. For a multi-body system, draw a separate FBD for each body.
10. Check action-reaction pairs: they act on different bodies and must not both appear on the same isolated-body FBD.

### Standard 2D support models

| Support/contact | Idealized reaction |
|---|---|
| Smooth surface or roller | One normal reaction |
| Pin/hinge | Two force components |
| Fixed support | Two force components and a reaction moment |
| Cable | Tension along cable |
| Rough surface | Normal reaction and tangential friction |

Use the exact idealization stated in the question.

---

## 4. Worked examples

### Example 1 — Resultant of concurrent forces

**(ORIGINAL-PRACTICE)** Three forces act at a point: 100 N to the right, 60 N upward and 50 N to the left. Find the resultant.

$$R_x=100-50=50\\,N$$

$$R_y=60\\,N$$

$$R=\\sqrt{50^2+60^2}=78.10\\,N$$

$$\\theta=\\tan^{-1}(60/50)=50.19^\\circ$$

**Answer:** \(78.10\\,N\), \(50.19^\\circ\) above the positive x-axis.

### Example 2 — Moment of a force

**(ORIGINAL-PRACTICE)** A force with components \(F_x=12\\,N\), \(F_y=-20\\,N\) acts at \((x,y)=(0.4,0.3)\\,m\). Find its moment about O.

$$M_O=xF_y-yF_x$$

$$M_O=(0.4)(-20)-(0.3)(12)=-11.6\\,N\\,m$$

**Answer:** \(11.6\\,N\\,m\) clockwise.

### Example 3 — Equivalent force-couple system

**(ORIGINAL-PRACTICE)** A 250 N downward force acts 1.2 m to the right of O. Replace it by an equivalent system at O.

The force remains 250 N downward. Its moment is:

$$M_O=1.2(-250)=-300\\,N\\,m$$

**Answer:** 250 N downward at O and a 300 N m clockwise couple.

### Example 4 — Simply supported beam reactions

**(ORIGINAL-PRACTICE)** A 6 m simply supported beam carries a 12 kN point load 2 m from the left support A. Find vertical reactions.

$$A_y+B_y=12$$

Taking moments about A:

$$6B_y-12(2)=0$$

$$B_y=4\\,kN,\\qquad A_y=8\\,kN$$

**Check:** Vertical reactions sum to 12 kN.

### Example 5 — Static friction is not always limiting

**(ORIGINAL-PRACTICE)** A 300 N block rests on a horizontal floor. A 50 N horizontal force is applied. If \(\mu_s=0.25\), find friction and determine whether it slides.

$$N=300\\,N$$

$$F_{lim}=0.25(300)=75\\,N$$

Only 50 N friction is required for equilibrium, and \(50<75\).

**Answer:** Friction is 50 N opposite the applied force; the block remains at rest.

### Example 6 — Angle of repose

**(ORIGINAL-PRACTICE)** A block is just about to slide on a rough plane inclined at \(28^\\circ\). Find \(\mu_s\).

$$\\mu_s=\\tan28^\\circ$$

$$\\boxed{\\mu_s\\approx0.532}$$

### Example 7 — Block on an incline

**(ORIGINAL-PRACTICE)** A 500 N block rests on a \(20^\\circ\) incline. The coefficient of static friction is 0.30. Determine whether it can remain at rest.

$$N=500\\cos20^\\circ=469.85\\,N$$

Friction required to prevent downward sliding:

$$F_{req}=500\\sin20^\\circ=171.01\\,N$$

Maximum static friction:

$$F_{lim}=0.30(469.85)=140.96\\,N$$

Since \(F_{req}>F_{lim}\), static equilibrium is impossible.

**Answer:** The block cannot remain at rest under the stated conditions; it tends to slide down.

### Example 8 — Belt friction

**(ORIGINAL-PRACTICE)** A belt wraps \(180^\\circ\) around a fixed pulley. If \(\mu=0.25\) and slack-side tension is 100 N, find tight-side tension at impending slip.

$$\\beta=180^\\circ=\\pi\\,rad$$

$$T_1=100e^{0.25\\pi}$$

$$\\boxed{T_1\\approx219.3\\,N}$$

### Example 9 — Wedge with friction

**(ORIGINAL-PRACTICE)** A wedge with a top surface inclined at \(\alpha=8^\\circ\), descending to the right, is driven right beneath a guided vertical load of 3 kN. The floor is smooth; \(\mu=0.15\) at the wedge-load contact. Neglect wedge weight. Find the horizontal force for impending upward movement of the load.

For this stated orientation and impending motion, friction on the load acts down the contact surface. The standard idealized relation is:

$$P=W\\tan(\\alpha+\\phi),\\qquad \\phi=\\tan^{-1}\\mu$$

$$\\phi=\\tan^{-1}(0.15)=8.531^\\circ$$

$$P=3\\tan(8^\\circ+8.531^\\circ)\\,kN$$

$$\\boxed{P\\approx0.949\\,kN}$$

The relation depends on the stated wedge orientation, contact friction and smooth floor assumptions. A different direction of impending motion changes the friction directions and equations.

---

## 5. Practice set A — concepts and short answers

1. **(2 marks)** Define a resultant force and explain what is meant by a coplanar force system.
2. **(2 marks)** Distinguish concurrent and parallel force systems.
3. **(2 marks)** State Varignon's theorem.
4. **(2 marks)** Define the moment arm of a force.
5. **(2 marks)** What is a couple? State two of its properties.
6. **(3 marks)** Explain why a force cannot be shifted to a different point on a rigid body without an additional moment.
7. **(3 marks)** State the three scalar equilibrium equations for a coplanar rigid body.
8. **(3 marks)** Draw/describe the idealized reactions at a pin, roller, fixed support and cable.
9. **(2 marks)** Distinguish static friction from kinetic friction.
10. **(2 marks)** Why is static friction not always equal to \(\mu_sN\)?
11. **(2 marks)** Define limiting friction.
12. **(2 marks)** Define angle of friction and angle of repose.
13. **(3 marks)** Explain how to determine the direction of friction before solving a problem.
14. **(3 marks)** Why should separate FBDs be drawn for a wedge and the supported load?
15. **(3 marks)** Define tight-side and slack-side tension in a belt.
16. **(2 marks)** Why must the belt wrap angle be in radians in the capstan equation?

## 6. Practice set B — numerical and multi-step questions

17. **(4 marks)** Two forces of 80 N and 120 N act at a point at \(30^\\circ\) and \(140^\\circ\), respectively, measured counterclockwise from +x. Find resultant magnitude and direction.
18. **(4 marks)** A 75 N downward force acts 0.8 m to the right of O. Find its signed moment about O.
19. **(5 marks)** A 200 N force acts at point A, whose position relative to O is \((0.5,0.4)\\,m\). The force is directed \(30^\\circ\) below +x. Find the moment about O.
20. **(5 marks)** A force system has resultant components \(R_x=300\\,N\), \(R_y=400\\,N\) and resultant moment \(M_O=600\\,N\\,m\) counterclockwise. Find the magnitude of the resultant and the perpendicular offset needed for a single-force representation, if applicable.
21. **(5 marks)** A 5 m beam is simply supported at A and B. It carries 2 kN at 1 m from A and 4 kN at 3 m from A. Find the vertical reactions.
22. **(5 marks)** A 600 N block rests on a horizontal floor. A horizontal pull of 120 N is applied. If \(\mu_s=0.25\), find the friction force and state whether equilibrium is possible.
23. **(5 marks)** A 400 N block is on a \(25^\\circ\) rough incline. If \(\mu_s=0.50\), determine whether it remains at rest without an applied force parallel to the plane.
24. **(5 marks)** A 700 N block on a horizontal floor is pulled by a force \(P\) at \(20^\\circ\) above horizontal. If \(\mu_s=0.30\), find P for impending rightward motion.
25. **(5 marks)** A 500 N block is on a \(20^\\circ\) incline. A force P acts parallel and up the plane. If \(\mu_s=0.25\), find P for impending upward motion.
26. **(5 marks)** A rope wraps \(210^\\circ\) around a fixed post. If \(\mu=0.20\) and \(T_2=150\\,N\), find \(T_1\) at impending slip.
27. **(5 marks)** A belt has tight-side tension 900 N and slack-side tension 300 N. Its wrap angle is \(180^\\circ\). Find the minimum coefficient of friction for impending slip.
28. **(5 marks)** A belt transmits power at 8 m/s. Tight- and slack-side tensions are 700 N and 250 N. Find power transmitted.
29. **(6 marks)** A 4 m uniform ladder weighs 180 N and rests against a smooth vertical wall. Its foot is 2.4 m from the wall. A 300 N load acts 3 m along the ladder from the foot. Find the minimum coefficient of friction required at the floor.
30. **(6 marks)** A 2 kN guided vertical load is supported by a wedge whose top surface is \(10^\\circ\) to the horizontal and descends toward the right. The wedge is driven right; the floor is smooth and \(\mu=0.20\) at the load contact. Neglect wedge weight. Determine the driving force for impending upward movement.
31. **(6 marks)** A 150 N block on a rough horizontal table is connected over a smooth pulley to a hanging 40 N block. If \(\mu_s=0.20\), determine whether static equilibrium is possible. Draw separate FBDs.
32. **(6 marks)** A 3 m horizontal beam is pinned at A and supported by a vertical roller at B. A 2 kN downward load acts at 1 m from A, and a 1 kN m clockwise couple acts on the beam. Find the support reactions.
33. **(6 marks)** A 600 N block on a \(30^\\circ\) incline is acted on by a horizontal force P directed so that its component is up the plane and into the plane. If \(\mu_s=0.20\), find P for impending upward motion.
34. **(6 marks)** A belt wraps \(240^\\circ\) around a pulley. The tight-side tension is 1.2 kN and the coefficient of friction is 0.25. Find the limiting slack-side tension.
35. **(8 marks)** A uniform 5 m ladder weighs 250 N and rests against a smooth vertical wall. Its foot is 3 m from the wall. A 500 N person stands 4 m along the ladder from the foot. Find the minimum coefficient of friction at the floor and verify all equilibrium equations.

---

## 7. Answer key and worked numerical checks

| Q | Answer / key reasoning |
|---|---|
| 17 | \(R_x=80\\cos30^\\circ+120\\cos140^\\circ\\approx-43.10\\,N\); \(R_y=80\\sin30^\\circ+120\\sin140^\\circ\\approx117.13\\,N\). \(R\\approx124.81\\,N\), direction about \(110.2^\\circ\). |
| 18 | \(M_O=-(75)(0.8)=-60\\,N\\,m\), clockwise. |
| 19 | \(F_x=200\\cos30^\\circ=173.21\\,N\), \(F_y=-100\\,N\). \(M_O=0.5(-100)-0.4(173.21)\\approx-119.28\\,N\\,m\). |
| 20 | \(R=500\\,N\); offset \(d=|M_O|/R=1.20\\,m\). Choose the side/orientation giving a counterclockwise moment. |
| 21 | \(A_y+B_y=6\); moments about A: \(5B_y=2(1)+4(3)=14\). \(B_y=2.8\\,kN\), \(A_y=3.2\\,kN\). |
| 22 | \(N=600\\,N\), \(F_{lim}=150\\,N\). Required friction is 120 N, so friction is 120 N and equilibrium is possible. |
| 23 | \(W\\sin25^\\circ=169.05\\,N\); \(N=362.52\\,N\); \(F_{lim}=181.26\\,N\). Static equilibrium is possible. |
| 24 | \(N=700-P\\sin20^\\circ\); \(P\\cos20^\\circ=0.30N\). \(P=210/(\\cos20^\\circ+0.30\\sin20^\\circ)\\approx201.5\\,N\). |
| 25 | \(N=500\\cos20^\\circ\); \(P=500\\sin20^\\circ+0.25N\\approx288.5\\,N\). |
| 26 | \(\beta=210\\pi/180=3.665\\,rad\); \(T_1=150e^{0.20(3.665)}\\approx312.2\\,N\). |
| 27 | \(\mu=\\ln(900/300)/\\pi\\approx0.350\). |
| 28 | \(P=(700-250)(8)=3600\\,W=3.60\\,kW\). |
| 29 | Ladder geometry: height 3.2 m. Moments about foot: \(3.2N_B=180(1.2)+300(1.8)=756\), so \(N_B=236.25\\,N\). Thus floor friction \(=236.25\\,N\), floor normal \(=480\\,N\), and \(\mu_{min}=0.4922\). |
| 30 | \(P=W\\tan(10^\\circ+\\tan^{-1}0.20)\\approx0.780\\,kN\), for the stated orientation and impending upward load motion. |
| 31 | Required table friction would be 40 N; maximum static friction \(=0.20(150)=30\\,N\). Static equilibrium is impossible. |
| 32 | Let \(A_x,A_y,B_y\). \(\sum F_x=0\\Rightarrow A_x=0\). Moments about A: \(3B_y-2(1)-1=0\\Rightarrow B_y=1\\,kN\). Then \(A_y=1\\,kN\). |
| 33 | Resolve horizontal P: up-plane component \(P\\cos30^\\circ\), into-plane component \(P\\sin30^\\circ\). \(N=600\\cos30^\\circ+P\\sin30^\\circ\). At impending upward motion: \(P\\cos30^\\circ=600\\sin30^\\circ+0.20N\). \(P\\approx527.3\\,N\). |
| 34 | \(\beta=240^\\circ=4\\pi/3\\,rad\). \(T_2=1200e^{-0.25(4\\pi/3)}\\approx419.5\\,N\). |
| 35 | Ladder geometry is 3-4-5. Height 4 m; ladder weight acts 1.5 m horizontally from foot; person acts 2.4 m horizontally from foot. Moments about foot: \(4N_B=250(1.5)+500(2.4)=1575\), so \(N_B=393.75\\,N\). Horizontal equilibrium gives floor friction \(393.75\\,N\); vertical equilibrium gives floor normal \(750\\,N\). Thus \(\mu_{min}=0.525\). |

---

## 8. Unit I mock test — 50 marks

**Suggested time:** 75 minutes. This is an original practice assessment, not an official paper or verified PYQ.

### Section A — short answers (5 × 2 = 10)

1. State Varignon's theorem.
2. Define a couple and write its moment.
3. State the three equations of 2D rigid-body equilibrium.
4. Distinguish static and limiting friction.
5. Write the capstan equation and state the required unit for wrap angle.

### Section B — standard numerical problems (4 × 5 = 20)

6. A 100 N force acts at \(40^\\circ\) above +x and a 60 N force acts vertically downward. Find the resultant.
7. A 400 N downward force acts 0.75 m to the right of O. Find the moment about O.
8. A 5 m simply supported beam carries 3 kN at 2 m from A and 1 kN at 4 m from A. Find support reactions.
9. A 450 N block rests on a \(22^\\circ\) incline with \(\mu_s=0.35\). Determine whether it remains at rest.

### Section C — integrated problems (2 × 10 = 20)

10. A uniform 4 m ladder weighs 200 N and rests against a smooth vertical wall. Its foot is 2.4 m from the wall. A 350 N person stands 3 m along the ladder from its foot. Find the minimum coefficient of friction at the floor. Show the FBD and all equilibrium equations.

11. A wedge with a top surface inclined at \(10^\\circ\), descending toward the right, is driven right under a guided 4 kN vertical load. The floor is smooth and \(\mu=0.18\) at the wedge-load contact. Neglect wedge weight. Determine the horizontal driving force for impending upward movement of the load. State the direction of friction on the load.

### Mock answer outline

1. Moment of a force equals the sum of moments of its components about the same point.
2. Equal, opposite, parallel forces separated by distance d; \(M=Fd\).
3. \(\sum F_x=0,\sum F_y=0,\sum M=0\).
4. Static friction adjusts up to \(\mu_sN\); limiting friction is the maximum just before slip.
5. \(T_1/T_2=e^{\mu\\beta}\), with \(\beta\) in radians.
6. \(R_x=100\\cos40^\\circ=76.60\\,N\); \(R_y=100\\sin40^\\circ-60=4.28\\,N\); \(R\\approx76.72\\,N\), direction about \(3.20^\\circ\) above +x.
7. \(-300\\,N\\,m\), clockwise.
8. \(A_y+B_y=4\); \(5B_y=3(2)+1(4)=10\); \(B_y=2\\,kN\), \(A_y=2\\,kN\).
9. Required friction \(=450\\sin22^\\circ\\approx168.55\\,N\); maximum \(=0.35(450\\cos22^\\circ)\\approx145.82\\,N\). It slides down.
10. Ladder height \(3.2\\,m\). Person horizontal distance \(=3(2.4/4)=1.8\\,m\); ladder CG horizontal distance \(=1.2\\,m\). \(3.2N_B=200(1.2)+350(1.8)=870\), \(N_B=271.875\\,N\). Floor normal \(=550\\,N\), friction \(=271.875\\,N\), so \(\mu_{min}=0.4943\).
11. \(\phi=\\tan^{-1}(0.18)=10.204^\\circ\). \(P=4\\tan(10^\\circ+10.204^\\circ)\\approx1.47\\,kN\). Friction on the load acts down the contact surface for the stated impending upward motion.

---

## 9. Common exam mistakes

1. Taking \(\tan^{-1}(R_y/R_x)\) without checking the resultant quadrant.
2. Using the straight-line distance instead of perpendicular moment arm.
3. Forgetting the moment when shifting a force to another point.
4. Treating a couple as a single force.
5. Omitting one of the three 2D equilibrium equations.
6. Drawing the support itself instead of its reaction.
7. Assuming a roller reaction is vertical even when its surface is inclined.
8. Setting friction equal to \(\mu_sN\) before establishing impending slip.
9. Making friction oppose the applied force rather than impending relative motion.
10. Forgetting that a pull away from a surface reduces normal reaction.
11. Using the same FBD for two connected bodies when separate equations are needed.
12. Reversing action-reaction forces on a wedge/load pair.
13. Using degrees rather than radians in the capstan equation.
14. Interchanging tight-side and slack-side tension.
15. Applying a wedge formula without checking wedge orientation and direction of impending motion.
16. Reporting a negative reaction without interpreting whether the assumed contact remains valid.

## 10. Self-assessment tracker

| Skill | Learn | Standard problems | Multi-step problems |
|---|---:|---:|---:|
| Force components/resultant | [ ] | [ ] | [ ] |
| Moments and Varignon | [ ] | [ ] | [ ] |
| Couples and equivalent systems | [ ] | [ ] | [ ] |
| FBDs and support reactions | [ ] | [ ] | [ ] |
| Rigid-body equilibrium | [ ] | [ ] | [ ] |
| Coulomb friction | [ ] | [ ] | [ ] |
| Inclined-plane friction | [ ] | [ ] | [ ] |
| Wedges and connected bodies | [ ] | [ ] | [ ] |
| Belt friction | [ ] | [ ] | [ ] |
| Integrated ladder/contact problems | [ ] | [ ] | [ ] |

**Completion standard:** Draw correct FBDs without notes, derive equilibrium equations with consistent signs, distinguish required from limiting friction, and solve wedge/belt problems with the correct geometry and assumptions.
