# Lesson 70 — Rough Inclined Plane: Horizontal Push and Limiting Equilibrium

## 1. The subtle point

A horizontal force applied to a block on an inclined plane has two components:

- one parallel to the plane;
- one perpendicular to the plane.

The perpendicular component changes the normal reaction. Therefore, the friction force is not simply \(\mu W\cos\theta\).

This is a classic place where a correct free-body diagram matters more than memorising a formula.

## 2. Worked problem

A block weighing 500 N rests on a rough plane inclined at \(20^\circ\) to the horizontal. A horizontal force \(P\) pushes the block towards impending upward motion along the plane.

The coefficient of static friction is 0.25. Determine:

1. the required horizontal force \(P\);
2. the normal reaction;
3. the limiting friction.

## 3. Step 1 — resolve the horizontal force

Take the direction up the plane as positive.

The horizontal push has components:

$$
P_{\parallel}=P\cos20^\circ
$$

up the plane, and

$$
P_{\perp}=P\sin20^\circ
$$

into the plane.

The weight has components:

$$
W_{\parallel}=W\sin20^\circ
$$

down the plane, and

$$
W_{\perp}=W\cos20^\circ
$$

into the plane.

Since the block is about to move upward, friction acts down the plane.

## 4. Step 2 — normal equilibrium

There is no acceleration perpendicular to the plane:

$$
N-W\cos20^\circ-P\sin20^\circ=0.
$$

Thus,

$$
\boxed{N=W\cos20^\circ+P\sin20^\circ}. \tag{1}
$$

Notice that \(N\) depends on the applied force \(P\).

## 5. Step 3 — limiting friction and parallel equilibrium

At impending upward motion,

$$
f_s=\mu_sN.
$$

Along the plane:

$$
P\cos20^\circ-W\sin20^\circ-\mu_sN=0.
$$

Substitute equation (1):

$$
P\cos20^\circ-W\sin20^\circ
-\mu_s(W\cos20^\circ+P\sin20^\circ)=0.
$$

Collect terms containing P:

$$
P(\cos20^\circ-\mu_s\sin20^\circ)
=W(\sin20^\circ+\mu_s\cos20^\circ).
$$

Therefore,

$$
P=
\frac{W(\sin20^\circ+\mu_s\cos20^\circ)}
{\cos20^\circ-\mu_s\sin20^\circ}.
$$

Substitute \(W=500\) N and \(\mu_s=0.25\):

$$
\boxed{P=337.7\text{ N}}.
$$

## 6. Step 4 — calculate normal reaction and friction

From equation (1):

$$
N=500\cos20^\circ+337.7\sin20^\circ.
$$

$$
\boxed{N=585.35\text{ N}}.
$$

Limiting friction is

$$
f_s=\mu_sN=0.25(585.35),
$$

so

$$
\boxed{f_s=146.34\text{ N down the plane}}.
$$

Check parallel equilibrium:

$$
P\cos20^\circ
\approx317.4\text{ N},
$$

while

$$
W\sin20^\circ+f_s
\approx171.0+146.34=317.34\text{ N}.
$$

The small difference is rounding.

## 7. What if the block were about to slide down?

The direction of friction would reverse: it would act up the plane.

The parallel equation would become

$$
P\cos\theta+ \mu_sN-W\sin\theta=0,
$$

with the same normal-reaction relation for a horizontal push into the plane. Do not reuse the upward-impending formula without changing the friction direction.

## 8. Common mistakes

1. Using \(N=W\cos\theta\) and ignoring the horizontal push's normal component.
2. Taking friction up the plane when impending motion is upward.
3. Setting friction equal to \(\mu N\) before confirming limiting equilibrium.
4. Resolving the horizontal force as \(P\sin\theta\) along the plane. The correct parallel component is \(P\cos\theta\).
5. Treating the normal reaction as independent of P.

## 9. Challenge practice

### Problem A

For the same 500 N block and \(20^\circ\) plane, find the horizontal force required for impending downward motion, with \(\mu_s=0.25\).

**Answer check:** \(P\approx52.23\) N. Friction acts up the plane.

### Problem B

Explain why increasing a horizontal push can increase the maximum available friction even though the block's weight has not changed.

**Answer:** The push has a component into the plane, increasing N; since \(f_{s,\max}=\mu_sN\), the friction limit increases.

### Problem C

If the applied force is parallel to the plane rather than horizontal, which part of the normal-reaction equation changes?

**Answer:** The applied force has no perpendicular component, so \(N=W\cos\theta\).

## 10. Exam checklist

Resolve every force parallel and perpendicular to the contact surface. Find N from the perpendicular equation, then apply the correct limiting-friction direction in the parallel equation.
