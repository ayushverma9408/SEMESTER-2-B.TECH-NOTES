# Lesson 11 — Unit I Advanced Solved Problems

This lesson combines force resolution, moments, equilibrium, friction, ladders, wedges, connected bodies and belt friction. Each problem is original and designed to test modelling decisions before calculation.

## Problem 1 — Force at an angle on a rough horizontal surface

A 500 N block rests on a horizontal floor. A force P acts at $20^\circ$ above the horizontal, pulling to the right. The coefficient of static friction is 0.30. Find the force P required for impending motion to the right.

### Model and FBD

At impending rightward motion, friction acts left. The upward component of P reduces the normal reaction.

Vertical equilibrium:

$$N+P\sin20^\circ-500=0$$

$$N=500-P\sin20^\circ$$

At limiting friction:

$$F=\mu N=0.30(500-P\sin20^\circ)$$

Horizontal equilibrium:

$$P\cos20^\circ=F$$

Substitute:

$$P\cos20^\circ=0.30(500-P\sin20^\circ)$$

$$P(\cos20^\circ+0.30\sin20^\circ)=150$$

$$P=\frac{150}{\cos20^\circ+0.30\sin20^\circ}$$

$$P\approx145.8\text{ N}$$

**Check:** The normal reaction is positive:

$$N=500-145.8\sin20^\circ\approx450.1\text{ N}$$

The limiting friction is about 135.0 N, matching the horizontal component of P.

## Problem 2 — A block on an incline with a horizontal pull

A 300 N block is on a plane inclined at $25^\circ$. A horizontal force P acts to the right. The coefficient of static friction is 0.20. Find P for impending upward motion along the plane.

### Step 1: Resolve the horizontal force

Relative to the plane:
- Component up the plane: $P\cos25^\circ$.
- Component into the plane: $P\sin25^\circ$.

The weight components are:
- Down the plane: $300\sin25^\circ$.
- Into the plane: $300\cos25^\circ$.

### Step 2: Normal equation

$$N=300\cos25^\circ+P\sin25^\circ$$

### Step 3: Along-plane equation

Impending upward motion means friction acts down the plane:

$$P\cos25^\circ=300\sin25^\circ+0.20N$$

Substitute N:

$$P\cos25^\circ=300\sin25^\circ+0.20(300\cos25^\circ+P\sin25^\circ)$$

$$P(\cos25^\circ-0.20\sin25^\circ)=300(\sin25^\circ+0.20\cos25^\circ)$$

$$P\approx257.0\text{ N}$$

**Reasoning check:** A horizontal push has a component into the plane. This increases N and therefore increases friction. That is why the coefficient term appears with a minus sign on the left after rearrangement.

## Problem 3 — Ladder with an applied load

A uniform 4 m ladder weighs 200 N and rests against a smooth vertical wall. Its foot is 2.4 m from the wall. A 400 N person stands 3 m along the ladder from the foot. Find the minimum coefficient of friction required at the floor.

### Geometry

The ladder forms a 2.4-3.2-4 triangle.

The ladder centre is 2 m along the ladder, so its horizontal distance from the foot is:

$$x_L=2\left(\frac{2.4}{4}\right)=1.2\text{ m}$$

The person's horizontal distance is:

$$x_P=3\left(\frac{2.4}{4}\right)=1.8\text{ m}$$

The top height is 3.2 m.

### Moments about the foot

$$3.2N_B=200(1.2)+400(1.8)$$

$$N_B=\frac{240+720}{3.2}=300\text{ N}$$

### Force equilibrium

Horizontal:

$$F_A=N_B=300\text{ N}$$

Vertical:

$$N_A=200+400=600\text{ N}$$

At the minimum coefficient:

$$\mu_{\min}=\frac{F_A}{N_A}=\frac{300}{600}=0.50$$

## Problem 4 — Connected block system: find whether it is at rest

A 120 N block on a horizontal table is connected over a smooth pulley to a hanging 30 N block. The coefficient of static friction under the table block is 0.20. Determine whether static equilibrium is possible.

For the hanging block, equilibrium would require:

$$T=30\text{ N}$$

For the table block:

$$N=120\text{ N}$$

Maximum friction:

$$F_{\max}=0.20(120)=24\text{ N}$$

The table block would need 30 N friction to balance the tension, but only 24 N is available.

**Conclusion:** Static equilibrium is impossible. The hanging block tends to move down. Do not calculate acceleration unless kinetic friction is supplied.

## Problem 5 — Belt friction with power

A belt wraps around a pulley through $210^\circ$. The coefficient of friction is 0.25 and the slack-side tension is 150 N. At impending slip, find the tight-side tension and the power transmitted at a belt speed of 4 m/s.

Convert angle:

$$\theta=210^\circ\frac{\pi}{180^\circ}=\frac{7\pi}{6}\text{ rad}$$

Capstan relation:

$$T_1=150e^{0.25(7\pi/6)}$$

$$T_1\approx375.9\text{ N}$$

Power:

$$P=(T_1-T_2)v$$

$$P=(375.9-150)(4)$$

$$P\approx903.6\text{ W}$$

## Problem 6 — Force system and moment balance

A horizontal beam has a pin at A and a roller at B, 5 m apart. A 400 N downward load acts 1 m from A, and a 200 N downward load acts 4 m from A. Find the vertical reactions.

Take moments about A:

$$5B_y-400(1)-200(4)=0$$

$$B_y=\frac{400+800}{5}=240\text{ N}$$

Vertical equilibrium:

$$A_y+B_y-400-200=0$$

$$A_y=360\text{ N}$$

Check: reactions sum to 600 N, equal to the total downward load.

## Problem 7 — Decide whether friction is limiting

A 250 N block rests on a horizontal surface with $\mu_s=0.35$. A 60 N horizontal force acts to the right. Determine the actual static friction and the friction margin.

Normal reaction:

$$N=250\text{ N}$$

Maximum static friction:

$$F_{\max}=0.35(250)=87.5\text{ N}$$

Required friction:

$$F=60\text{ N}$$

Margin before the limiting value:

$$87.5-60=27.5\text{ N}$$

The block remains at rest. Friction is 60 N leftward, not 87.5 N.

## Problem-solving lessons

Across these problems, the decisive steps were:

1. Identify the actual or impending relative motion.
2. Choose axes aligned with the contact geometry.
3. Find the normal reaction before calculating limiting friction.
4. Use moments to eliminate unknown reactions where possible.
5. Test the friction inequality after solving.
6. Avoid calculating acceleration without kinetic-friction data.

---
**Next:** Unit I challenging mock test with a complete worked answer key.
