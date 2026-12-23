# Lesson 84 — Engineering Mechanics Integrated Advanced Mock (Lessons 81–83)

## 1. Instructions

This is an original practice paper combining friction, truss analysis and centroid/MOI. It is designed to test modelling and equation selection.

- **Total:** 40 marks
- **Suggested time:** 75 minutes
- Show free-body diagrams and sign conventions.
- Use $g=9.81\\text{ m/s}^2$ where needed.

Attempt the questions before reading the solutions.

## 2. Question 1 — ladder with two rough contacts (14 marks)

A 5 m ladder forms a 3-4-5 triangle with a rough floor and rough vertical wall. The ladder weighs 300 N and a 600 N person stands 4 m along the ladder from its foot. The coefficient of friction is the same at both contacts. Find the minimum coefficient required for limiting equilibrium.

### Solution

Let $N_A,F_A$ be the floor normal and friction, and $N_B,F_B$ the wall normal and friction.

For impending motion, the foot tends to move away from the wall and the top tends to move downward. Thus floor friction acts towards the wall and wall friction acts upward.

At limiting equilibrium:

$$
F_A=\\mu N_A,\\qquad F_B=\\mu N_B.
$$

Horizontal equilibrium:

$$
F_A=N_B
\\quad\\Rightarrow\\quad N_B=\\mu N_A.
$$

Vertical equilibrium:

$$
N_A+F_B=900.
$$

Therefore,

$$
N_A(1+\\mu^2)=900,
\\qquad
N_A=\\frac{900}{1+\\mu^2}.
$$

Take moments about the foot. The ladder weight has horizontal lever arm 1.5 m, and the person has horizontal lever arm 2.4 m:

$$
4N_B+3F_B=300(1.5)+600(2.4)=1890.
$$

Substitute $N_B=\\mu N_A$ and $F_B=\\mu N_B$:

$$
\\frac{900\\mu(4+3\\mu)}{1+\\mu^2}=1890.
$$

This reduces to

$$
7\\mu^2+40\\mu-21=0.
$$

Taking the positive root:

$$
\\boxed{\\mu\\approx0.4744}.
$$

## 3. Question 2 — asymmetric four-joint truss (14 marks)

A truss has joints A(0,0), B(4,0), C(8,0), and D(3,4), with members AB, BC, AD, BD and CD. A is a pin, C is a roller, and a 15 kN downward load acts at D.

Find the support reactions and all member forces, identifying tension and compression.

### Solution

Whole-truss equilibrium:

$$
A_x=0,\\qquad A_y+C_y=15.
$$

Taking moments about A:

$$
8C_y-15(3)=0
\\quad\\Rightarrow\\quad C_y=5.625\\text{ kN}.
$$

Therefore,

$$
A_y=9.375\\text{ kN}.
$$

At joint A, member AD has direction ratios 3/5 and 4/5:

$$
9.375+\\frac45F_{AD}=0
\\quad\\Rightarrow\\quad
F_{AD}=-11.719\\text{ kN}.
$$

Thus AD is in compression. Horizontal equilibrium gives

$$
F_{AB}+\\frac35F_{AD}=0
\\quad\\Rightarrow\\quad
F_{AB}=7.031\\text{ kN tension}.
$$

At C, member CD has direction ratios $-5/\\sqrt{41}$ and $4/\\sqrt{41}$:

$$
5.625+\\frac4{\\sqrt{41}}F_{CD}=0,
$$

so

$$
F_{CD}=-9.004\\text{ kN},
$$

which is compression. Horizontal equilibrium at C gives

$$
F_{BC}=7.031\\text{ kN tension}.
$$

At B, AB and BC are collinear and no external force acts there, so

$$
F_{BD}=0.
$$

| Member | Result |
|---|---:|
| AB | 7.031 kN tension |
| BC | 7.031 kN tension |
| AD | 11.719 kN compression |
| CD | 9.004 kN compression |
| BD | Zero-force member |

## 4. Question 3 — semicircular lamina (8 marks)

A uniform semicircular lamina has radius 75 mm. Find the centroid and centroidal moments $I_{x,G}$ and $I_{y,G}$.

### Solution

By symmetry, $\\bar x=0$. The centroid distance above the diameter is

$$
\\bar y=\\frac{4R}{3\\pi}
=\\frac{4(75)}{3\\pi}.
$$

Thus,

$$
\\boxed{\\bar y=31.831\\text{ mm}}.
$$

The centroidal horizontal moment is

$$
I_{x,G}=R^4\\left(\\frac\\pi8-\\frac{8}{9\\pi}\\right)
$$

and the centroidal vertical moment is

$$
I_{y,G}=\\frac{\\pi R^4}{8}.
$$

For $R=75$ mm:

$$
\\boxed{I_{x,G}\\approx3.473\\times10^6\\text{ mm}^4}
$$

$$
\\boxed{I_{y,G}\\approx1.243\\times10^7\\text{ mm}^4}.
$$

## 5. Question 4 — short conceptual analysis (4 marks)

**(a)** Why are the friction forces at the ladder's two contacts not necessarily equal?

**Answer:** Their limiting values are $\\mu N_A$ and $\\mu N_B$. The normal reactions differ, so the friction magnitudes differ even though the coefficient is the same.

**(b)** Why is member BD a zero-force member in the stated truss?

**Answer:** At joint B, AB and BC are collinear, there is no external load or support reaction, and BD is the only non-collinear member. Vertical equilibrium therefore requires its force to be zero.

## 6. Marking and final checks

| Question | Marks |
|---|---:|
| Ladder friction | 14 |
| Truss | 14 |
| Semicircular lamina | 8 |
| Conceptual analysis | 4 |
| **Total** | **40** |

Before finalising, check:

1. Friction directions follow the stated impending motion.
2. Every moment uses the perpendicular distance to its line of action.
3. Truss member signs are interpreted as tension or compression.
4. The centroid is measured from the stated reference axis.
5. Area moments have units of length to the fourth power.

**A correct numerical answer is not enough: the free-body diagram, assumptions and equilibrium checks must also be correct.**
