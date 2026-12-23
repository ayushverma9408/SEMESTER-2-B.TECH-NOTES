# Lesson 68 — Rolling Disk with an Applied Force and Couple

## 1. Why this is a multi-equation problem

A rolling body has both translation of its centre and rotation about its centre. For rolling without slipping,

$$
a_G=R\alpha,
$$

where \(a_G\) is the centre's acceleration along the plane, \(R\) is the radius, and \(\alpha\) is the angular acceleration magnitude.

The friction force is not automatically equal to \(\mu N\). Static friction takes whatever value is required to enforce no slip, provided

$$
|f_s|\leq \mu_sN.
$$

The correct sequence is:

1. Assume rolling without slipping.
2. Write translation and rotation equations.
3. Use the rolling constraint.
4. Solve for the required static friction.
5. Check whether the required friction is within its limiting value.

## 2. Worked problem

A uniform solid disk of mass 10 kg and radius 0.25 m rolls down a 30° incline. A 20 N force acts parallel to the incline downwards through its centre. In addition, an 8 N m couple acts clockwise in the direction that tends to rotate the disk down the incline.

The disk starts from rest. Determine:

- its acceleration down the incline;
- the friction force and its direction;
- the minimum coefficient of static friction required;
- its speed after moving 4 m from rest.

Take \(g=9.81\text{ m/s}^2\).

## 3. Step 1 — moment of inertia

For a uniform solid disk about its centre:

$$
I_G=\frac12mR^2.
$$

$$
I_G=\frac12(10)(0.25)^2
=\boxed{0.3125\text{ kg m}^2}.
$$

Take the positive translation direction down the plane. Take the positive rotation direction as the rolling rotation associated with motion down the plane.

## 4. Step 2 — translation equation

Let \(f\) be positive down the incline. The weight component and applied force act down the plane. The normal reaction is perpendicular to the plane.

$$
mg\sin30^\circ+20+f=ma.
$$

Since \(mg\sin30^\circ=49.05\) N,

$$
69.05+f=10a. \tag{1}
$$

## 5. Step 3 — rotation equation

The applied couple acts in the positive rolling direction. A positive friction force down the plane creates a torque opposite to that rotation. Therefore,

$$
8-fR=I_G\alpha.
$$

For rolling without slipping, \(\alpha=a/R\):

$$
8-0.25f=0.3125\frac{a}{0.25}.
$$

So

$$
8-0.25f=1.25a. \tag{2}
$$

## 6. Step 4 — solve simultaneously

From equation (1),

$$
f=10a-69.05.
$$

Substitute into equation (2):

$$
8-0.25(10a-69.05)=1.25a.
$$

$$
25.2625=3.75a.
$$

Therefore,

$$
\boxed{a=6.7367\text{ m/s}^2\text{ down the incline}}.
$$

Then

$$
f=10(6.7367)-69.05,
$$

$$
\boxed{f=-1.683\text{ N}}.
$$

The negative sign means the actual static friction acts **up the incline**, opposite to the initial assumed positive direction.

## 7. Step 5 — verify no slipping

The normal reaction is

$$
N=mg\cos30^\circ
=10(9.81)\cos30^\circ
=84.96\text{ N}.
$$

At impending slip, \(|f_s|=\mu_sN\). Therefore the minimum coefficient required is

$$
\mu_{s,\min}=\frac{|f|}{N}
=\frac{1.683}{84.96}.
$$

$$
\boxed{\mu_{s,\min}\approx0.0198}.
$$

If the actual coefficient of static friction is at least this value, the assumed rolling condition is possible. If it is smaller, the disk slips and the equations must be reformulated using kinetic friction.

## 8. Step 6 — speed after 4 m

The acceleration is constant, so

$$
v^2=u^2+2as.
$$

Starting from rest, \(u=0\), and \(s=4\) m:

$$
v=\sqrt{2(6.7367)(4)}.
$$

$$
\boxed{v\approx7.341\text{ m/s}}.
$$

The angular speed is

$$
\omega=\frac{v}{R}
=\frac{7.341}{0.25}
\approx29.36\text{ rad/s}.
$$

## 9. Energy cross-check

The disk moves 4 m down the plane, so the work contributions are:

- gravity: \(mg\sin30^\circ(4)=196.2\) J;
- applied force: \(20(4)=80\) J;
- applied couple: \(8\theta\), where \(\theta=s/R=16\) rad, giving 128 J.

Static friction does zero total work at the instantaneous contact point for ideal rolling.

Total work:

$$
W=196.2+80+128=404.2\text{ J}.
$$

Final kinetic energy:

$$
T=\frac12mv^2+\frac12I_G\omega^2.
$$

Using \(I_G=\frac12mR^2\) and \(\omega=v/R\):

$$
T=\frac12mv^2+\frac14mv^2
=\frac34mv^2.
$$

With \(v^2=2as\),

$$
T=\frac34(10)(2)(6.7367)(4)
\approx404.2\text{ J}.
$$

The work-energy result agrees with the equations-of-motion result.

## 10. Common exam traps

1. **Setting \(f=\mu N\) immediately:** that assumes impending slip, not ordinary rolling.
2. **Forgetting the applied couple:** a pure couple contributes to rotational equilibrium and does work through angular displacement.
3. **Using \(I_G=mR^2\) for a solid disk:** the correct value is \(I_G=\frac12mR^2\).
4. **Using \(a=R\alpha\) with inconsistent signs:** define positive translation and rotation before writing equations.
5. **Assuming friction must act uphill:** its direction depends on the complete force-and-couple system. Solve for its sign.
6. **Counting friction work incorrectly:** in ideal pure rolling on a stationary surface, static friction does no net work at the contact point.

## 11. Challenge practice

### Problem A

A solid disk rolls down a 20° incline under gravity alone. Derive its acceleration and the direction of static friction.

**Answer check:** \(a=(2/3)g\sin20^\circ\approx2.24\text{ m/s}^2\); friction acts up the plane.

### Problem B

A solid disk is pulled up an incline by a force through its centre. Explain why the direction of friction cannot be selected from the direction of translation alone.

**Answer:** Friction must also provide the torque needed for the rolling angular acceleration. Its direction follows from the rotational equation and the no-slip constraint.

### Problem C

For the worked problem, if \(\mu_s=0.01\), can the disk roll without slipping?

**Answer:** No. The required coefficient is approximately 0.0198, greater than 0.01; the assumed pure-rolling solution is not feasible.

## 12. Final strategy

For any rolling-body problem with several applied forces or couples:

**FBD → \(\sum F=ma_G\) → \(\sum M_G=I_G\alpha\) → \(a_G=R\alpha\) → solve friction → verify \(|f_s|\leq\mu_sN\) → energy cross-check.**
