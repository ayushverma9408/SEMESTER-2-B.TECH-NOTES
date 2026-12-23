# Lesson 74 — Simply Supported Beam with UDL and Point Load

## 1. The full solution strategy

For a beam, reactions are found from whole-beam equilibrium. Shear force and bending moment are then built from the loads encountered as we move from left to right.

A useful sign convention is:

- positive shear: upward force on the left face of a cut;
- positive bending moment: sagging moment.

State your convention before drawing diagrams. Other conventions are possible, but mixing them is not.

## 2. Worked problem

A simply supported beam AB is 8 m long. It carries a uniformly distributed load of 4 kN/m over the entire span and a downward point load of 12 kN at a point 6 m from A.

Find:

1. support reactions;
2. shear force immediately to the left and right of the point load;
3. the location and value of maximum bending moment.

## 3. Step 1 — replace the UDL by its resultant

A UDL of intensity \(w\) over length \(L\) has resultant

$$
W=wL.
$$

Here,

$$
W=4(8)=32\text{ kN}.
$$

It acts at the midpoint of the loaded length, 4 m from A.

The beam also carries the 12 kN point load at \(x=6\) m.

## 4. Step 2 — calculate support reactions

Let vertical reactions be \(R_A\) and \(R_B\).

Vertical equilibrium:

$$
R_A+R_B=32+12=44\text{ kN}. \tag{1}
$$

Take moments about A:

$$
8R_B-32(4)-12(6)=0.
$$

$$
8R_B=200.
$$

Thus,

$$
\boxed{R_B=25\text{ kN}}.
$$

From equation (1):

$$
\boxed{R_A=19\text{ kN}}.
$$

Check: \(19+25=44\) kN, equal to the total downward load.

## 5. Step 3 — construct the shear-force function

For a section at distance x from A, before the point load (\(0\leq x<6\)):

$$
V(x)=R_A-wx=19-4x\text{ kN}.
$$

Immediately before the point load:

$$
V(6^-)=19-4(6)=-5\text{ kN}.
$$

A downward point load causes a sudden downward jump of 12 kN:

$$
V(6^+)=-5-12=-17\text{ kN}.
$$

For \(6<x\leq8\):

$$
V(x)=19-4x-12=7-4x.
$$

At \(8^-\):

$$
V(8^-)=-25\text{ kN}.
$$

The upward reaction at B then jumps the shear from -25 kN to zero.

## 6. Step 4 — bending-moment function

For \(0\leq x\leq6\):

$$
M(x)=R_Ax-\frac{wx^2}{2}
=19x-2x^2\text{ kN m}.
$$

At the point load location:

$$
M(6)=19(6)-2(6)^2
=42\text{ kN m}.
$$

For \(6\leq x\leq8\), include the point load:

$$
M(x)=19x-2x^2-12(x-6).
$$

At B, \(M(8)=0\), as required for a simple support.

## 7. Step 5 — locate maximum bending moment

Between A and the point load, shear is zero when

$$
19-4x=0.
$$

Therefore,

$$
\boxed{x=4.75\text{ m from A}}.
$$

After the point load, shear is negative throughout the remaining span. Thus the bending moment decreases after \(x=4.75\) m.

At the zero-shear point:

$$
M_{\max}=19(4.75)-2(4.75)^2.
$$

Hence,

$$
\boxed{M_{\max}=45.125\text{ kN m}}.
$$

## 8. Diagram checkpoints

| Position | Shear force |
|---|---:|
| A just right | +19 kN |
| \(x=4.75\) m | 0 |
| \(x=6^-\) m | -5 kN |
| \(x=6^+\) m | -17 kN |
| B just left | -25 kN |
| B just right | 0 |

The shear diagram is linear between concentrated loads because the UDL has constant intensity. The bending-moment diagram is parabolic over those same intervals.

## 9. Common exam traps

1. Placing the UDL resultant at the wrong location.
2. Forgetting the sudden shear jump at a point load.
3. Assuming maximum moment always occurs at the centre of the beam.
4. Finding maximum moment at zero shear without checking other intervals and boundaries.
5. Leaving a nonzero bending moment at a simple support.
6. Mixing kN, N, m and mm without converting units.

## 10. Challenge practice

### Problem A

For the same beam, move the 12 kN point load to \(x=3\) m. Find the reactions.

**Answer check:** \(R_A=23.5\) kN and \(R_B=20.5\) kN.

### Problem B

Why is the bending-moment diagram continuous at the point load even though the shear force jumps?

**Answer:** A finite concentrated force changes the slope of the bending-moment diagram, not the moment value instantaneously. A concentrated couple, in contrast, causes a moment-diagram jump.

### Problem C

What is the relationship between load intensity, shear and bending moment?

**Answer:** With the usual beam sign convention, \(dV/dx=-w\) and \(dM/dx=V\).

## 11. Exam sequence

**Replace distributed loads by resultants → whole-beam equilibrium → shear intervals and jumps → moment intervals → zero-shear candidates → compare values and verify support conditions.**
