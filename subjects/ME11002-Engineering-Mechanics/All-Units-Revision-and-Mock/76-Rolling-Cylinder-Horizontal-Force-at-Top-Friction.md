# Lesson 76 — Rolling Cylinder Pulled Horizontally at Its Top

## 1. Why friction direction must be derived

A horizontal force applied at the top of a cylinder creates both:

- a translational force to the right;
- a clockwise moment about the centre.

Static friction at the ground contact may act to the right or left depending on the force application and the body's rotational inertia. Do not choose its direction from habit.

We will assume a direction, solve, and then check the sign.

## 2. Worked problem

A uniform solid cylinder has mass 10 kg and radius 0.20 m. A horizontal force of 50 N is applied to the right at the topmost point. The cylinder rolls on a rough horizontal floor without slipping.

Find:

1. the acceleration of its centre;
2. the angular acceleration;
3. the friction force and its direction;
4. the minimum coefficient of static friction required.

Take \(g=9.81\text{ m/s}^2\).

For a solid cylinder,

$$
I_G=\frac12mR^2.
$$

## 3. Step 1 — choose positive directions

Take:

- translation to the right as positive;
- counterclockwise angular quantities as positive.

Let friction \(f\) initially be assumed to act to the right.

For rolling to the right without slipping, the cylinder rotates clockwise, so

$$
\alpha=-\frac{a}{R}.
$$

## 4. Step 2 — translation equation

Horizontal forces are the applied force F and friction f:

$$
F+f=ma. \tag{1}
$$

## 5. Step 3 — moment equation about the centre

The applied force at the top creates a clockwise moment \(-FR\).

A rightward friction force at the bottom creates a counterclockwise moment \(+fR\).

Therefore,

$$
fR-FR=I_G\alpha.
$$

Use \(I_G=\frac12mR^2\) and \(\alpha=-a/R\):

$$
(f-F)R=-\frac12mR^2\frac{a}{R}.
$$

Cancel R:

$$
f-F=-\frac12ma. \tag{2}
$$

## 6. Step 4 — solve simultaneously

From equation (1):

$$
f=ma-F.
$$

Substitute into equation (2):

$$
ma-F-F=-\frac12ma.
$$

Thus,

$$
\frac32ma=2F.
$$

Therefore,

$$
a=\frac{4F}{3m}
=\frac{4(50)}{3(10)}.
$$

Hence,

$$
\boxed{a=6.667\text{ m/s}^2\text{ to the right}}.
$$

Angular acceleration:

$$
\alpha=-\frac{a}{R}
=-\frac{6.667}{0.20}.
$$

$$
\boxed{\alpha=33.33\text{ rad/s}^2\text{ clockwise}}.
$$

From equation (1):

$$
f=ma-F=10(6.667)-50.
$$

Therefore,

$$
\boxed{f=16.67\text{ N to the right}}.
$$

The positive result confirms our assumed friction direction.

## 7. Step 5 — check that rolling without slipping is possible

The normal reaction is

$$
N=mg=10(9.81)=98.1\text{ N}.
$$

The required static-friction coefficient is

$$
\mu_{s,\min}=\frac{|f|}{N}
=\frac{16.67}{98.1}.
$$

Thus,

$$
\boxed{\mu_{s,\min}\approx0.170}.
$$

If the available coefficient is at least this value, the no-slip assumption is feasible. If it is smaller, the cylinder will slip and the rolling constraint cannot be used.

## 8. A useful general result

For a body with radius R and moment of inertia \(I_G\), pulled horizontally at its top by force F, let

$$
I_G=kmR^2.
$$

The same equations give

$$
\boxed{a=\frac{2F}{m(1+k)}}.
$$

For a solid cylinder, \(k=1/2\), so \(a=4F/(3m)\).

For a thin hoop, \(k=1\), so \(a=F/m\).

The friction force is

$$
f=ma-F
=\frac{F(1-k)}{1+k}.
$$

Thus, for a solid cylinder it acts to the right; for a thin hoop it is zero in this idealised case.

## 9. Common exam traps

1. Assuming friction always acts opposite the centre's translation.
2. Giving the top force a counterclockwise moment.
3. Using \(I_G=\frac12mR^2\) for a thin hoop.
4. Applying \(\alpha=a/R\) without stating the sign convention.
5. Forgetting to verify the static-friction requirement after solving.
6. Treating static friction as automatically equal to \(\mu_sN\). It takes the value required by the equations, up to its limiting value.

## 10. Challenge practice

### Problem A

Repeat for a thin hoop of the same mass and radius, with the same 50 N top force.

**Answer check:** \(a=5.00\text{ m/s}^2\), \(\alpha=25.0\text{ rad/s}^2\) clockwise, and friction is zero.

### Problem B

For the solid cylinder, what happens to the acceleration if the applied force is doubled while mass and geometry remain unchanged?

**Answer:** It doubles, provided the required static friction remains available.

### Problem C

If the coefficient of static friction is 0.10, can the cylinder roll without slipping under the 50 N force?

**Answer:** No. The required coefficient is about 0.170, greater than 0.10.

## 11. Exam method

**Draw FBD → write translation equation → take moments about centre → apply rolling constraint with signs → solve → verify friction limit.**
