# Lesson 86 — Rolling Spool: String Pull, Friction Direction and Acceleration

## 1. Why this problem is subtle

A spool pulled by a string wound around its inner hub can accelerate in a direction that is not obvious from the applied force alone. The friction force may act opposite to the direction many students first assume.

The safe method is to assume a friction direction, write translation and rotation equations, impose rolling without slipping, and inspect the sign of the answer.

## 2. Worked problem

A spool has:

- mass \(m=20\) kg;
- outer rolling radius \(R=0.30\) m;
- inner hub radius \(r=0.10\) m;
- radius of gyration about its centre \(k_G=0.20\) m.

A horizontal string is tangent to the **top of the inner hub** and is pulled horizontally to the right with force \(P=50\) N. The spool rolls on a rough horizontal floor without slipping.

Find the acceleration of its centre and the friction force. Also find the minimum coefficient of static friction required.

Take rightward translation as positive and anticlockwise angular quantities as positive.

## 3. Step 1 — moment of inertia

The mass moment of inertia about the centre is

\[
I_G=mk_G^2=20(0.20)^2.
\]

\[
\boxed{I_G=0.80\text{ kg m}^2}
\]

## 4. Step 2 — assume friction acts to the right

Let \(f\) be positive to the right. The applied pull is also rightward.

Translation:

\[
P+f=ma.
\tag{1}
\]

The pull acts at the top of the inner hub. It produces a clockwise moment, which is negative under our anticlockwise-positive convention. Rightward friction at the floor contact produces an anticlockwise moment:

\[
fR-Pr=I_G\alpha.
\tag{2}
\]

For rolling without slipping, the centre accelerates right while the spool's angular acceleration is clockwise:

\[
a=-\alpha R
\quad\Rightarrow\quad
\alpha=-\frac{a}{R}.
\tag{3}
\]

Substitute (3) into (2):

\[
fR-Pr=-\frac{I_Ga}{R}.
\]

## 5. Step 3 — solve the equations

From equation (1),

\[
a=\frac{P+f}{m}.
\]

Substitute the data into the moment equation:

\[
0.30f-50(0.10)
=-\frac{0.80}{0.30}\left(\frac{50+f}{20}\right).
\]

Solving,

\[
\boxed{f=-3.846\text{ N}}.
\]

The negative sign means the actual friction acts **to the left**, not to the right.

Now,

\[
a=\frac{50-3.846}{20}.
\]

\[
\boxed{a=2.308\text{ m/s}^2\text{ to the right}}
\]

Angular acceleration:

\[
\alpha=-\frac{a}{R}
=-\frac{2.308}{0.30}.
\]

\[
\boxed{\alpha=-7.692\text{ rad/s}^2}
\]

The negative sign indicates clockwise angular acceleration.

## 6. Step 4 — check whether static friction is sufficient

The normal reaction is

\[
N=mg=20(9.81)=196.2\text{ N}.
\]

At the limiting condition, \(f_{\max}=\mu_sN\). Thus the minimum coefficient that can provide the required friction is

\[
\mu_{s,\min}=\frac{|f|}{N}
=\frac{3.846}{196.2}.
\]

\[
\boxed{\mu_{s,\min}\approx0.0196}
\]

If the actual coefficient is at least this value, the assumed rolling-without-slipping motion is feasible.

## 7. Physical interpretation

The pull acts above the centre and creates a clockwise torque. The spool therefore needs a clockwise angular acceleration to roll right. In this geometry, the required friction acts left.

Do not decide friction direction by memorising “friction opposes motion”. Friction opposes the **relative slipping tendency at the contact**, not necessarily the centre's translation.

## 8. Common exam traps

1. Using \(I_G=mk_G\) instead of \(I_G=mk_G^2\).
2. Giving the pull moment the wrong sign.
3. Writing \(a=\alpha R\) without checking the chosen positive directions.
4. Forcing friction to point right because the string is pulled right.
5. Forgetting to verify the static-friction limit after solving the rolling equations.

## 9. Challenge practice

A spool has \(m=12\) kg, \(R=0.25\) m, \(r=0.08\) m and \(k_G=0.15\) m. A 30 N horizontal pull acts to the right at the top of the inner hub. Assume rolling without slipping.

**Answer check:**

\[
I_G=12(0.15)^2=0.27\text{ kg m}^2.
\]

The equations give approximately

\[
a=1.67\text{ m/s}^2\text{ right},\qquad
f\approx-9.96\text{ N}.
\]

The friction acts left. The minimum coefficient is approximately \(0.00749\).

## 10. Exam workflow

**Find \(I_G\) → draw the FBD → write translation → write moment about the centre → apply \(a=-\alpha R\) → solve with signed friction → interpret its sign → check \(|f|\leq\mu_sN\).**
