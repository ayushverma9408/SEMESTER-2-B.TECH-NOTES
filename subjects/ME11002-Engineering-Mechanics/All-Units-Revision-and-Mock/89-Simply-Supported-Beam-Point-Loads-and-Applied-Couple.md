# Lesson 89 — Simply Supported Beam: Point Loads and an Applied Couple

## 1. Why couples need special attention

A concentrated force creates a moment that depends on its distance from the reference point. A pure couple already has a moment and has no single line of action. Its moment is the same about every point.

## 2. Worked problem

A simply supported beam AB is 8 m long. A is a pin and B is a roller. The beam carries:

- a 12 kN downward point load 2 m from A;
- a 6 kN downward point load 6 m from A;
- a 10 kN m clockwise applied couple at 5 m from A.

Find the vertical reactions at A and B. Neglect the beam's self-weight.

Take upward forces as positive and anticlockwise moments as positive.

## 3. Step 1 — vertical equilibrium

Let the reactions be \(A_y\) and \(B_y\).

\[
A_y+B_y-12-6=0
\]

\[
A_y+B_y=18\text{ kN}.
\tag{1}
\]

There is no horizontal load, so \(A_x=0\).

## 4. Step 2 — moments about A

The 12 kN force creates a clockwise moment, as does the 6 kN force. The applied clockwise couple is negative:

\[
8B_y-12(2)-6(6)-10=0.
\]

\[
8B_y=12+36+10=58.
\]

\[
\boxed{B_y=7.25\text{ kN upward}}.
\]

From equation (1),

\[
A_y=18-7.25.
\]

\[
\boxed{A_y=10.75\text{ kN upward}}.
\]

## 5. Step 3 — check by taking moments about B

Anticlockwise positive about B:

- the 12 kN load is 6 m to the left, giving \(+72\) kN m;
- the 6 kN load is 2 m to the left, giving \(+12\) kN m;
- the clockwise couple gives \(-10\) kN m;
- the reaction at A is 8 m to the left and upward, giving \(-8A_y\).

Thus,

\[
72+12-10-8(10.75)=0.
\]

The equation balances.

## 6. Important conceptual points

1. A pure couple contributes to the moment equation but not to the force equation.
2. A clockwise applied couple is negative under an anticlockwise-positive convention.
3. A roller on a horizontal surface supplies one vertical reaction; a pin supplies horizontal and vertical components.
4. If a calculated support reaction is negative, its actual direction is opposite to the assumed direction.

## 7. Challenge practice

A 6 m simply supported beam carries 8 kN downward at 1 m from A, 5 kN downward at 4 m from A, and a 6 kN m anticlockwise couple at midspan.

Find the vertical support reactions.

**Answer check:**

\[
A_y+B_y=13\text{ kN}.
\]

Taking moments about A:

\[
6B_y-8(1)-5(4)+6=0.
\]

\[
\boxed{B_y=3.67\text{ kN},\qquad A_y=9.33\text{ kN}}.
\]

## 8. Exam workflow

**Draw the beam FBD → replace supports by correct reactions → write force equilibrium → take moments about a support → include the applied couple with its sign → verify about the other support.**
