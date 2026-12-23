# Lesson 56 — ME11002 Full-Subject Mock Examination

<badge>100 marks · Suggested time: 3 hours</badge>

> Original practice paper covering all four units. It is designed to test method selection, clear diagrams, equations and numerical accuracy. It is not an official university paper.

## Instructions

- Attempt all four questions.
- Each question carries 25 marks.
- Draw FBDs and state assumptions.
- Use $g=9.81$ m/s².
- Show the governing equations before substituting numbers.

---

## Question 1 — Force systems, beam equilibrium and friction (25 marks)

**(a) Beam reactions (8 marks).** A 4 m simply supported beam carries a 6 kN point load 1 m from the left support and a UDL of 2 kN/m over its full length. Find the support reactions.

**(b) Inclined pull with friction (9 marks).** A 500 N block is pulled on a horizontal rough floor by a force P at 30° above the horizontal. If $\mu_s=0.30$, find P at impending motion and the normal reaction.

**(c) Belt friction (8 marks).** A belt wraps 180° around a drum. If $\mu=0.25$ and slack-side tension is 400 N, find the limiting tight-side tension.

### Solution 1

**(a)** Replace the UDL by 8 kN at the beam midpoint.

$$4R_B=6(1)+8(2)=22$$

$$R_B=5.5\text{ kN},\qquad R_A=14-5.5$$

$$\boxed{R_A=8.5\text{ kN},\quad R_B=5.5\text{ kN}}$$

**(b)** Vertical equilibrium gives $N=500-P\sin30^\circ$. At impending motion, $P\cos30^\circ=0.30N$.

$$P(0.8660)=0.30(500-0.5P)$$

$$\boxed{P=147.64\text{ N},\quad N=426.18\text{ N}}$$

**(c)** With $\theta=\pi$ rad:

$$T_1=T_2e^{\mu\theta}=400e^{0.25\pi}$$

$$\boxed{T_1\approx876.1\text{ N}}$$

---

## Question 2 — Trusses, virtual work and centroid (25 marks)

**(a) Truss (10 marks).** A symmetric triangular truss has a 4 m base and an apex 3 m above the midpoint. A 10 kN downward load acts at the apex. Find the two inclined-member forces and the base-member force.

**(b) Virtual work (5 marks).** A lever has a 600 N downward load 0.20 m to the left of its pivot and a downward effort P 0.80 m to the right of the pivot. Find P.

**(c) Composite centroid (10 marks).** An L-shape consists of a 20 mm × 100 mm vertical rectangle from x=0 to 20 mm and a 80 mm × 20 mm horizontal rectangle from x=20 to 100 mm, both measured from the bottom-left corner. Find its centroid.

### Solution 2

**(a)** Each inclined member has length $\sqrt{13}$ m. By symmetry, each support reaction is 5 kN. At the apex:

$$2F\frac{3}{\sqrt{13}}=10$$

$$\boxed{F=6.01\text{ kN compression}}$$

At a support joint, horizontal equilibrium gives:

$$F_{base}=F\frac{2}{\sqrt{13}}$$

$$\boxed{F_{base}=3.33\text{ kN tension}}$$

**(b)** Virtual work or moment equilibrium about the pivot:

$$P(0.80)=600(0.20)$$

$$\boxed{P=150\text{ N}}$$

**(c)** Areas and centroids are 2000 mm² at (10,50) and 1600 mm² at (60,10).

$$\bar x=\frac{2000(10)+1600(60)}{3600}$$

$$\bar y=\frac{2000(50)+1600(10)}{3600}$$

$$\boxed{(\bar x,\bar y)=(32.22,32.22)\text{ mm}}$$

---

## Question 3 — Area moment of inertia and particle kinematics/kinetics (25 marks)

**(a) Rectangle MOI (6 marks).** Find the centroidal $I_x$ of a rectangle 40 mm wide and 80 mm high.

**(b) Variable acceleration (9 marks).** A particle has acceleration $a(t)=6t-4$ m/s², initial velocity 2 m/s and initial position zero. Find velocity and displacement at t=2 s.

**(c) Connected bodies (10 marks).** A 4 kg block on a rough horizontal table is connected over a smooth pulley to a hanging 3 kg block. The coefficient of kinetic friction is 0.2. Find acceleration and tension.

### Solution 3

**(a)**

$$I_x=\frac{bh^3}{12}=\frac{40(80)^3}{12}$$

$$\boxed{I_x=1.7067\times10^6\text{ mm}^4}$$

**(b)** Integrate acceleration:

$$v=3t^2-4t+C$$

At t=0, v=2, so $C=2$:

$$v(2)=12-8+2=\boxed{6\text{ m/s}}$$

Integrate velocity:

$$s=t^3-2t^2+2t$$

$$s(2)=8-8+4=\boxed{4\text{ m}}$$

**(c)** Friction on the 4 kg block:

$$f_k=0.2(4)(9.81)=7.848\text{ N}$$

For the two-body system:

$$a=\frac{3(9.81)-7.848}{4+3}$$

$$\boxed{a=3.083\text{ m/s}^2}$$

Tension:

$$T=4a+7.848$$

$$\boxed{T=20.18\text{ N}}$$

---

## Question 4 — Work-energy, impact and rolling (25 marks)

**(a) Particle work-energy (7 marks).** A 20 kg block starts from rest and is pulled horizontally by a constant 100 N force over 10 m. Kinetic friction is 25 N. Find its final speed.

**(b) Direct central impact (9 marks).** A 2 kg body moving at 8 m/s strikes a stationary 3 kg body. The coefficient of restitution is 0.5. Find both final velocities and kinetic-energy loss.

**(c) Rolling cylinder (9 marks).** A uniform solid cylinder starts from rest and rolls without slipping through a vertical drop of 2 m. Find its speed at the bottom.

### Solution 4

**(a)** Net work:

$$U=(100-25)(10)=750\text{ J}$$

Work-energy:

$$750=\frac12(20)v^2$$

$$\boxed{v=\sqrt{75}=8.66\text{ m/s}}$$

**(b)** Momentum:

$$16=2v_1+3v_2$$

Restitution:

$$v_2-v_1=0.5(8)=4$$

Solving:

$$\boxed{v_1=0.8\text{ m/s},\quad v_2=4.8\text{ m/s}}$$

Reduced mass is $\mu=1.2$ kg. Energy loss:

$$\Delta T=\frac12(1.2)(1-0.5^2)(8)^2$$

$$\boxed{\Delta T=28.8\text{ J}}$$

**(c)** For a solid cylinder, $I_G=\frac12mR^2$ and $\omega=v/R$.

$$mgh=\frac12mv^2+\frac12\left(\frac12mR^2\right)\frac{v^2}{R^2}$$

$$mgh=\frac34mv^2$$

$$v=\sqrt{\frac43(9.81)(2)}$$

$$\boxed{v=5.12\text{ m/s}}$$

---

## Final answer table

| Part | Answer |
|---|---|
| 1(a) | $R_A=8.5$ kN, $R_B=5.5$ kN |
| 1(b) | $P=147.64$ N, $N=426.18$ N |
| 1(c) | $T_1\approx876.1$ N |
| 2(a) | Inclined members 6.01 kN compression; base 3.33 kN tension |
| 2(b) | $P=150$ N |
| 2(c) | Centroid (32.22, 32.22) mm |
| 3(a) | $I_x=1.7067\times10^6$ mm⁴ |
| 3(b) | $v=6$ m/s, $s=4$ m |
| 3(c) | $a=3.083$ m/s², $T=20.18$ N |
| 4(a) | $v=8.66$ m/s |
| 4(b) | $v_1=0.8$ m/s, $v_2=4.8$ m/s; loss 28.8 J |
| 4(c) | $v=5.12$ m/s |

## Suggested self-assessment

- **85–100:** Strong overall preparation. Reattempt the paper under timed conditions and focus on concise derivations.
- **70–84:** Good preparation. Review the topics where your model selection or signs were wrong.
- **50–69:** Revisit the relevant unit lessons and redo the numerical questions without the solutions.
- **Below 50:** Rebuild fundamentals systematically: FBDs, equilibrium, constraints, centroid tables and energy/momentum principles.

**End of full-subject mock.** Use the unit-wise notes for topic study and this paper for integrated practice.