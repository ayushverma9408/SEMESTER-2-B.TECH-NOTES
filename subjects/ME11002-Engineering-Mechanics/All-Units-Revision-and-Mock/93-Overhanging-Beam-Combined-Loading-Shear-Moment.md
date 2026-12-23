# Lesson 93 — Overhanging Beam with Combined Loading

## 1. The modelling challenge

A beam problem becomes more difficult when a point load, a distributed load and an applied couple act together. The safest method is to:

1. Replace each distributed load by its resultant to calculate support reactions.
2. Keep the original load distribution when writing shear-force and bending-moment functions.
3. Check the shear and moment immediately to the left and right of concentrated actions.

Take upward forces and anticlockwise moments as positive.

## 2. Worked problem

A beam is supported at A and B, with A at x = 0 and B at x = 6 m. The beam overhangs B to C at x = 8 m.

- A 10 kN downward point load acts at x = 2 m.
- A triangular downward load acts from A to B, increasing from zero at A to 4 kN/m at B.
- A 5 kN m anticlockwise couple acts at x = 7 m.

Find the support reactions, and the shear force and bending moment at x = 4 m and x = 7 m.

## 3. Support reactions

The triangular load has resultant

$$W=\frac12(6)(4)=12\text{ kN}.$$

Its line of action is two-thirds of the base from the zero-intensity end:

$$x_W=\frac23(6)=4\text{ m from A}.$$

Vertical equilibrium gives

$$A_y+B_y=10+12=22\text{ kN}. \tag{1}$$

Taking moments about A, with the applied couple anticlockwise:

$$6B_y-10(2)-12(4)+5=0.$$

Therefore,

$$B_y=\frac{63}{6}=10.5\text{ kN},$$

$$A_y=22-10.5=11.5\text{ kN}.$$

Both reactions are upward.

## 4. Shear force at x = 4 m

At x = 4 m, the triangular load intensity is

$$w(4)=\frac{4}{6}(4)=\frac83\text{ kN/m}.$$

The load between A and x = 4 is itself triangular, so its resultant is

$$W_4=\frac12(4)\left(\frac83\right)=\frac{16}{3}\text{ kN}.$$

Using the left portion,

$$V(4)=A_y-10-W_4$$

$$=11.5-10-\frac{16}{3}=-3.833\text{ kN}.$$

The negative sign means the internal shear is opposite to the positive face convention used here.

## 5. Bending moment at x = 4 m

The resultant of the partial triangular load acts two-thirds of 4 m from A, i.e. 8/3 m from A. Its distance from the section is 4−8/3=4/3 m.

Taking moments of the left portion about the cut,

$$M(4)=11.5(4)-10(2)-\frac{16}{3}\left(\frac43\right).$$

$$\boxed{M(4)=19.389\text{ kN m}}.$$

This is a positive sagging moment under the adopted convention.

## 6. Section at x = 7 m

The left segment now includes the full triangular load, the 10 kN point load, and the support reaction at B.

The shear is

$$V(7)=A_y+B_y-10-12=-0?$$

Substituting the reactions gives

$$V(7)=11.5+10.5-10-12=0\text{ kN}.$$

The applied couple does not create a jump in shear.

For the bending moment, first take moments of the vertical forces about the cut:

$$M_{\text{forces}}=11.5(7)+10.5(1)-10(5)-12(3).$$

$$M_{\text{forces}}=80.5+10.5-50-36=5\text{ kN m}.$$

The applied 5 kN m couple is located at the section. A concentrated couple causes a jump in the bending-moment diagram equal to its magnitude; the exact value at the application point must therefore be specified as the left-hand or right-hand limit.

- Just to the left of x=7 m: the applied couple is not included in the left free-body segment, so the force-resultant moment is 5 kN m.
- Just to the right of x=7 m: the internal bending-moment value jumps by 5 kN m in the opposite diagram direction, according to the chosen sign convention.

**Important:** At a point couple, do not report one unqualified bending-moment value. State the side of the discontinuity and your sign convention.

## 7. Exam traps

- The triangular-load resultant is not at its midpoint. It lies one-third of the base from the larger-intensity end.
- Use the partial triangular area when cutting inside the distributed load.
- A point force causes a jump in shear; a concentrated couple causes a jump in bending moment.
- Do not treat a couple as a vertical force.

## 8. Practice

A 5 m simply supported beam carries a triangular downward load increasing from 0 to 3 kN/m over the full span and a 4 kN downward point load 2 m from A. Find the reactions.

**Answer check**

The triangular resultant is 7.5 kN at 10/3 m from A. Thus

$$A_y+B_y=11.5,$$

$$5B_y-7.5\left(\frac{10}{3}\right)-4(2)=0.$$

$$\boxed{B_y=6.6\text{ kN},\quad A_y=4.9\text{ kN}.}$$
