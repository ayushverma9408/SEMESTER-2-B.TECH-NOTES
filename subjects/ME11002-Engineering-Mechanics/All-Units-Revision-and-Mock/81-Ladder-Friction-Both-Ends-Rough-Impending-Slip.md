# Lesson 81 — Ladder with Friction at Both Ends: Impending Slip

## 1. Why this problem needs careful friction directions

When a ladder touches a rough floor and a rough wall, there are two normal reactions and two friction forces. The friction directions must be based on the *impending motion*.

For the case studied here, the foot is about to slide away from the wall and the top is about to slide downward. Therefore:

- floor friction acts towards the wall;
- wall friction acts upward.

At limiting equilibrium, each friction magnitude equals $\mu N$ if the same coefficient of friction applies at both contacts.

## 2. Worked problem

A uniform 5 m ladder rests against a vertical rough wall and a rough horizontal floor. Its weight is 300 N and acts at its midpoint. A person weighing 600 N stands 4 m along the ladder from its foot.

The ladder forms a 3-4-5 triangle with the wall and floor. The coefficient of friction is the same at both contacts. Find the minimum coefficient required for equilibrium when the ladder is on the point of slipping.

## 3. Step 1 — identify geometry and forces

The foot is 3 m horizontally from the wall and the top is 4 m above the floor.

Let:

- $N_A$ = normal reaction at the floor, upward;
- $F_A$ = floor friction, towards the wall;
- $N_B$ = wall normal reaction, horizontally away from the wall;
- $F_B$ = wall friction, upward;
- $\mu$ = limiting coefficient at both contacts.

At impending slip:

$$
F_A=\\mu N_A,\\qquad F_B=\\mu N_B.
$$

The ladder's midpoint is 2.5 m from its foot along the ladder. Its horizontal coordinate is $2.5(3/5)=1.5$ m.

The person is 4 m along the ladder, so the horizontal coordinate is $4(3/5)=2.4$ m.

## 4. Step 2 — force equilibrium

Horizontal equilibrium gives

$$
F_A-N_B=0
\\quad\\Rightarrow\\quad
N_B=\\mu N_A. \\tag{1}
$$

Vertical equilibrium gives

$$
N_A+F_B-300-600=0.
$$

Using $F_B=\\mu N_B$:

$$
N_A+\\mu N_B=900. \\tag{2}
$$

Substitute equation (1):

$$
N_A(1+\\mu^2)=900.
$$

Therefore,

$$
N_A=\\frac{900}{1+\\mu^2}. \\tag{3}
$$

## 5. Step 3 — take moments about the foot

Taking anticlockwise moments as positive, the wall normal and wall friction produce anticlockwise moments. The two weights produce clockwise moments.

$$
4N_B+3F_B=300(1.5)+600(2.4).
$$

Thus,

$$
4N_B+3F_B=1890. \\tag{4}
$$

Use $F_B=\\mu N_B$:

$$
N_B(4+3\\mu)=1890.
$$

But equation (1) and equation (3) give

$$
N_B=\\frac{900\\mu}{1+\\mu^2}.
$$

Hence,

$$
\\frac{900\\mu(4+3\\mu)}{1+\\mu^2}=1890.
$$

Simplifying:

$$
9\\mu^2+40\\mu-21=0.
$$

The physically meaningful positive root is

$$
\\boxed{\\mu=\\frac{-20+\\sqrt{589}}{9}\\approx0.4744}.
$$

## 6. Step 4 — calculate the contact reactions

Using the value of $\mu$:

$$
N_A=\\frac{900}{1+\\mu^2}
\\approx734.68\\text{ N}.
$$

$$
N_B=\\mu N_A\\approx348.51\\text{ N}.
$$

Therefore,

$$
F_A\\approx348.51\\text{ N},
\\qquad
F_B=\\mu N_B\\approx165.32\\text{ N}.
$$

Check vertical equilibrium:

$$
734.68+165.32=900\\text{ N}.
$$

Check moments:

$$
4(348.51)+3(165.32)\\approx1890\\text{ N m}.
$$

Both checks are satisfied.

## 7. Why the two friction forces are not equal

The same coefficient $\mu$ applies at both contacts, but the normal reactions are different. Since limiting friction is $\mu N$, the friction magnitudes need not be equal.

Here $N_A\\ne N_B$, so $F_A\\ne F_B$.

## 8. Common exam traps

1. Assuming the two friction forces are equal because the coefficient is the same.
2. Drawing wall friction downward when the top is about to slide down.
3. Using the ladder length instead of the horizontal lever arm in moments of vertical weights.
4. Forgetting that the person's distance is measured along the ladder.
5. Applying $F=\\mu N$ before establishing that the contact is at limiting equilibrium.
6. Omitting the positive-root check when solving the quadratic.

## 9. Challenge practice

### Problem A

The person moves to 3 m along the ladder. Keep all other data unchanged. Derive the new equation for $\mu$ and calculate its positive root.

**Answer check:** The moment equation becomes $4N_B+3F_B=300(1.5)+600(1.8)=1530$ N m. The positive root is approximately $\mu=0.3785$.

### Problem B

If the wall is smooth but the floor remains rough, which force becomes zero?

**Answer:** Wall friction $F_B=0$. The wall still exerts its horizontal normal reaction.

### Problem C

Why is taking moments about the foot efficient?

**Answer:** Both floor-contact forces pass through the foot, so their moments about that point are zero. This leaves only the wall reactions and the weights.

## 10. Exam sequence

**Mark impending motion → draw both contact normals and friction forces → write limiting-friction relations → use force equilibrium → take moments about a contact → solve the nonlinear equation → verify every equilibrium equation.**
