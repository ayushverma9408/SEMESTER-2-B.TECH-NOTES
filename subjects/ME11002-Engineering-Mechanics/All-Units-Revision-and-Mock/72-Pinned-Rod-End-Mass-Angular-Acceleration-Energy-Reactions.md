# Lesson 72 — Pinned Rod with an End Mass: Rotation, Energy and Pin Reactions

## 1. The integrated idea

A uniform rod with a particle attached at its free end is a rigid system rotating about a fixed pin.

At release, gravity creates a moment about the pin and produces angular acceleration. As the system falls, gravitational potential energy becomes rotational kinetic energy. The pin reaction changes during the motion because the centre of mass has both tangential and normal acceleration components.

We will calculate the reactions at two distinct instants:

- immediately after release from the horizontal position;
- when the rod reaches the vertically downward position.

## 2. Worked problem

A uniform slender rod of length \(L=2\) m and mass 8 kg is pinned at one end O. A 4 kg particle is fixed to the rod at its free end. The system is released from rest from the horizontal position.

Find:

1. the initial angular acceleration;
2. the initial pin reaction;
3. the angular speed when the rod reaches the vertically downward position;
4. the pin reaction at that bottom position.

Take \(g=9.81\text{ m/s}^2\). Neglect air resistance.

## 3. Step 1 — moment of inertia about the pin

For the uniform rod:

$$
I_{O,\text{rod}}=\frac13mL^2
=\frac13(8)(2)^2
=10.667\text{ kg m}^2.
$$

For the particle at the free end:

$$
I_{O,\text{particle}}=m_pL^2
=4(2)^2=16\text{ kg m}^2.
$$

Total moment of inertia:

$$
\boxed{I_O=26.667\text{ kg m}^2}.
$$

## 4. Step 2 — initial angular acceleration

At the horizontal position, both weights create clockwise moments about O.

The rod's weight acts at its midpoint:

$$
M_{\text{rod}}=8g(1).
$$

The particle's weight acts at distance 2 m:

$$
M_{\text{particle}}=4g(2).
$$

Total clockwise moment:

$$
M_O=8(9.81)(1)+4(9.81)(2)
=156.96\text{ N m}.
$$

Use the rotational equation about the fixed pin:

$$
\sum M_O=I_O\alpha.
$$

Thus,

$$
\alpha=\frac{156.96}{26.667}
$$

$$
\boxed{\alpha=5.886\text{ rad/s}^2\text{ clockwise}}.
$$

## 5. Step 3 — initial pin reaction

The total mass is

$$
M=8+4=12\text{ kg}.
$$

The combined centre of mass is measured from O:

$$
r_G=\frac{8(1)+4(2)}{12}
=\frac43\text{ m}.
$$

Immediately after release, angular velocity is zero. Therefore, the centre of mass has no normal (centripetal) acceleration at that instant. Its acceleration is tangential and downward:

$$
a_G=\alpha r_G
=5.886\left(\frac43\right)
=7.848\text{ m/s}^2.
$$

There is no horizontal acceleration initially, so

$$
\boxed{O_x=0}.
$$

Taking upward as positive:

$$
O_y-12g=-12(7.848).
$$

Therefore,

$$
\boxed{O_y=23.544\text{ N upward}}.
$$

The pin reaction is not equal to the total weight because the centre of mass is accelerating downward.

## 6. Step 4 — angular speed at the bottom using energy

As the rod falls from horizontal to vertically downward:

- the rod's centre of mass drops by \(L/2=1\) m;
- the end particle drops by \(L=2\) m.

Loss in gravitational potential energy:

$$
\Delta V=8g(1)+4g(2)
=156.96\text{ J}.
$$

The system starts from rest, so all this energy becomes rotational kinetic energy:

$$
\frac12I_O\omega^2=156.96.
$$

Hence,

$$
\omega=\sqrt{\frac{2(156.96)}{26.667}}
$$

$$
\boxed{\omega=3.431\text{ rad/s}}.
$$

## 7. Step 5 — pin reaction at the bottom

At the vertically downward position, the gravitational line of action passes through O. Therefore, the net gravitational moment about O is zero and the angular acceleration is zero at that instant.

The centre of mass has only normal acceleration, directed upward towards O:

$$
a_G=\omega^2r_G.
$$

$$
a_G=(3.431)^2\left(\frac43\right)
\approx15.696\text{ m/s}^2\text{ upward}.
$$

Horizontal acceleration is zero, so \(O_x=0\).

Vertical force equation:

$$
O_y-12g=12a_G.
$$

Thus,

$$
O_y=12(9.81)+12(15.696)
$$

$$
\boxed{O_y=306.07\text{ N upward}}.
$$

The reaction is much larger at the bottom because the pin must provide the centripetal acceleration of the rotating system's centre of mass.

## 8. Comparison of the two instants

| Quantity | Just after release | At bottom |
|---|---:|---:|
| Angular speed | 0 | 3.431 rad/s |
| Angular acceleration | 5.886 rad/s² clockwise | 0 |
| \(O_x\) | 0 | 0 |
| \(O_y\) | 23.544 N upward | 306.07 N upward |

The two instants have different acceleration patterns. At release, acceleration is tangential; at the bottom, it is normal.

## 9. Common exam traps

1. Using \(I_G\) instead of \(I_O\) in the moment equation about the pin.
2. Forgetting the end particle's contribution \(m_pL^2\).
3. Treating the pin reaction as equal to total weight.
4. Assuming angular acceleration is constant throughout the fall. It is not; the gravitational moment changes with angle.
5. At the bottom, forgetting the centripetal acceleration \(\omega^2r_G\).
6. Using the rod's centre of mass location for the entire rod-particle system.

## 10. Challenge practice

### Problem A

For the same rod and end particle, calculate the initial angular acceleration if the rod is released from an angle of \(30^\circ\) below the horizontal.

**Answer check:** The gravitational moment is multiplied by \(\cos30^\circ\), so \(\alpha=5.099\text{ rad/s}^2\) clockwise.

### Problem B

If the end particle's mass is doubled to 8 kg, what happens to the total moment of inertia about O?

**Answer:** \(I_O=(1/3)(8)(2^2)+8(2^2)=42.667\text{ kg m}^2\).

### Problem C

Why is the angular acceleration zero at the vertically downward position even though the rod is still moving?

**Answer:** The gravitational resultant passes through the pin, so its moment about O is zero at that instant. Angular velocity can be nonzero while angular acceleration is zero.

## 11. Final method

**Find \(I_O\) → take moments about the pin → locate the system centre of mass → use \(\sum F=Ma_G\) for reactions → use energy for angular speed → include centripetal acceleration at the bottom.**
