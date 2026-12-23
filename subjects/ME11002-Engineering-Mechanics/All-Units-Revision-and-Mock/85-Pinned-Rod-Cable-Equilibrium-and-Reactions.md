# Lesson 85 — Pinned Rod: Cable Tension and Support Reactions

## 1. Problem and physical model

A uniform 4 m rod is pinned at A and held at 30° above the horizontal. Its weight is 200 N and acts at its midpoint. A 300 N vertical downward load acts at a point 3 m from A along the rod. A horizontal cable attached at the free end pulls towards the left.

Find the cable tension and the horizontal and vertical pin reactions.

This is a rigid-body equilibrium problem. The pin can exert two force components, but it cannot exert a couple moment.

## 2. Draw the free-body diagram

Isolate the rod. The external forces are:

- pin reactions \(A_x\) and \(A_y\);
- cable tension \(T\), horizontally left at the free end;
- rod weight 200 N, vertically downward at the midpoint;
- applied load 300 N, vertically downward at 3 m from A.

The rod length is 4 m and its angle is 30°.

For a point a distance \(s\) along the rod:

\[
x=s\cos30^\circ,\qquad y=s\sin30^\circ.
\]

Therefore:

- free end B: \(x_B=4\cos30^\circ=3.464\) m, \(y_B=2\) m;
- rod centre: \(x_G=2\cos30^\circ=1.732\) m;
- 300 N load: \(x_P=3\cos30^\circ=2.598\) m.

## 3. Use moments first

Take anticlockwise moments about A as positive. The pin reactions pass through A, so they create no moment about A.

The horizontal cable force acts at height 2 m. Its moment is anticlockwise:

\[
+2T.
\]

The two downward loads create clockwise moments:

\[
-200(1.732)-300(2.598).
\]

Equilibrium gives

\[
2T-200(1.732)-300(2.598)=0.
\]

Hence,

\[
T=\frac{200(1.732)+300(2.598)}{2}.
\]

\[
\boxed{T\approx562.9\text{ N}}
\]

## 4. Find the pin reactions

Horizontal equilibrium:

\[
\sum F_x=0:\quad A_x-T=0.
\]

\[
\boxed{A_x=562.9\text{ N to the right}}
\]

Vertical equilibrium:

\[
\sum F_y=0:\quad A_y-200-300=0.
\]

\[
\boxed{A_y=500\text{ N upward}}
\]

The pin reaction magnitude is

\[
R_A=\sqrt{A_x^2+A_y^2}
\approx752.9\text{ N}.
\]

Its direction above the horizontal is

\[
\theta=\tan^{-1}\left(\frac{500}{562.9}\right)
\approx41.6^\circ.
\]

## 5. Independent equilibrium check

The cable's anticlockwise moment is approximately

\[
2(562.9)=1125.8\text{ N m}.
\]

The clockwise moments are

\[
200(1.732)+300(2.598)\approx1125.8\text{ N m}.
\]

The moments balance. The horizontal and vertical force equations also balance.

## 6. What makes this an exam trap?

1. The load's distance is measured along the rod, but its moment arm for a vertical force is the **horizontal** distance.
2. The cable's moment arm is the vertical height of its line of action, not the rod length.
3. A pin reaction has two components, not an unknown reaction couple.
4. Taking moments about A eliminates both pin-reaction components immediately.

## 7. Challenge practice

A 5 m uniform rod is pinned at A and inclined at 40° above the horizontal. Its weight is 250 N at the centre. A 400 N downward load acts 4 m from A. A horizontal cable at the free end pulls left.

Find the cable tension and pin reactions.

**Answer check:**

\[
T=\frac{250(2.5\cos40^\circ)+400(4\cos40^\circ)}
{5\sin40^\circ}
\approx 580.4\text{ N}.
\]

\[
A_x\approx580.4\text{ N},\qquad A_y=650\text{ N}.
\]

## 8. Exam workflow

**Isolate the rod → mark all force directions → calculate coordinates → take moments about the pin → solve cable tension → use horizontal and vertical equilibrium → check units and signs.**
