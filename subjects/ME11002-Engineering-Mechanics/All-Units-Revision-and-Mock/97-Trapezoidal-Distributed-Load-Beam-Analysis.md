# Lesson 97 — Beam under a Trapezoidal Distributed Load

## 1. Why this problem is harder than a UDL

A trapezoidal load has a non-zero intensity at both ends. A reliable method is to split it into:

- a rectangle, representing the smaller uniform intensity;
- a triangle, representing the additional varying intensity.

This decomposition makes the resultant and its line of action straightforward.

## 2. Worked problem

An 8 m simply supported beam has supports at A and B. A downward distributed load varies linearly from 2 kN/m at A to 6 kN/m at B. A separate 10 kN downward point load acts 2 m from A.

Find:
1. the support reactions;
2. the shear force at x = 4 m;
3. the bending moment at x = 4 m.

## 3. Replace the trapezoid by two loads

### Rectangle

$$W_1=2(8)=16\\text{ kN},$$

acting at the midpoint, x=4 m.

### Triangle

The additional triangular intensity rises from 0 to 4 kN/m:

$$W_2=\\frac12(8)(4)=16\\text{ kN}.$$

Its centroid is two-thirds of the span from A:

$$x_2=\\frac23(8)=\\frac{16}{3}\\text{ m}.$$

The total distributed load is 32 kN. Its moment about A is

$$16(4)+16\\left(\\frac{16}{3}\\right)=\\frac{448}{3}\\text{ kN m}.$$

## 4. Support reactions

Vertical equilibrium:

$$A_y+B_y=32+10=42\\text{ kN}. \\tag{1}$$

Moments about A:

$$8B_y-16(4)-16\\left(\\frac{16}{3}\\right)-10(2)=0.$$

Therefore,

$$B_y=\\frac{127}{6}=21.167\\text{ kN},$$

$$A_y=42-21.167=20.833\\text{ kN}.$$

Both reactions are upward.

## 5. Shear at x = 4 m

The distributed load from A to x=4 m consists of:

- rectangle: 2(4)=8 kN;
- triangle: (1/2)(4)(2)=4 kN.

Total partial load = 12 kN.

Using the left segment,

$$V(4)=A_y-10-12.$$

$$\\boxed{V(4)=-1.167\\text{ kN}.}$$

The negative sign indicates that the internal shear acts opposite to the chosen positive face convention.

## 6. Bending moment at x = 4 m

The partial rectangle resultant is 8 kN at x=2 m, so its lever arm from the cut is 2 m.

The partial triangle resultant is 4 kN. Its centroid is two-thirds of 4 m from A, i.e. x=8/3 m. Its lever arm from the cut is 4/3 m.

Taking moments of the left segment about the cut:

$$M(4)=20.833(4)-10(2)-8(2)-4\\left(\\frac43\\right).$$

$$\\boxed{M(4)=42.0\\text{ kN m}.}$$

This is a positive sagging moment under the adopted convention.

## 7. Independent equilibrium check

The total upward reaction is

$$20.833+21.167=42\\text{ kN},$$

equal to the total downward load.

The moment equation about A is also satisfied:

$$21.167(8)\\approx16(4)+16(5.333)+10(2).$$

Small differences are due to rounding.

## 8. Practice problem

A 6 m simply supported beam carries a trapezoidal downward load varying linearly from 1 kN/m at A to 5 kN/m at B. A 6 kN downward point load acts 2 m from A. Find the reactions.

**Answer check**

Rectangle resultant = 1(6)=6 kN at 3 m.

Triangle resultant = (1/2)(6)(4)=12 kN at 4 m from A.

$$A_y+B_y=24.$$

$$6B_y=6(3)+12(4)+6(2)=78.$$

$$\\boxed{B_y=13\\text{ kN},\\quad A_y=11\\text{ kN}.}$$

## 9. Exam traps

- The triangular part starts at zero additional intensity, not at the trapezoid's smaller intensity.
- The triangle centroid is two-thirds from its zero-intensity end.
- At an internal cut, use only the load portion lying on the chosen free-body segment.
- Check both force and moment equilibrium before accepting the reactions.
