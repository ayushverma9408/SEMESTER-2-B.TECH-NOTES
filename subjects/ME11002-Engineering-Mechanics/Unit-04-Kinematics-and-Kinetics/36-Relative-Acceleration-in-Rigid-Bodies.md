# Lesson 36 — Relative Acceleration in Rigid Bodies

> **Goal:** Relate the accelerations of two points on a rigid body and distinguish tangential from normal relative acceleration.

## 1. Relative acceleration equation

For points A and B fixed in the same rigid body undergoing plane motion:

$$\\boxed{\\mathbf a_B=\\mathbf a_A+\\boldsymbol\\alpha\\times\\mathbf r_{B/A}-\\omega^2\\mathbf r_{B/A}}$$

where:
- $\\mathbf a_A$ and $\\mathbf a_B$ are absolute accelerations.
- $\\boldsymbol\\alpha$ is angular acceleration.
- $\\omega$ is angular speed (its square is non-negative).
- $\\mathbf r_{B/A}$ points from A to B.

The two relative terms are:
- Tangential: $\\boldsymbol\\alpha\\times\\mathbf r_{B/A}$, perpendicular to AB.
- Normal: $-\\omega^2\\mathbf r_{B/A}$, directed from B toward A.

## 2. Component form

Let:

$$\\mathbf r_{B/A}=x\\mathbf i+y\\mathbf j$$

and take counterclockwise positive $\\omega$ and $\\alpha$. Then:

$$\\mathbf a_B=\\mathbf a_A+(-\\alpha y-\\omega^2x)\\mathbf i+(\\alpha x-\\omega^2y)\\mathbf j$$

Use signed components for absolute accelerations. Do not assign directions to unknown terms by intuition alone.

## 3. Worked example — horizontal rotating bar

A 1.5 m horizontal bar AB has angular velocity 4 rad/s counterclockwise and angular acceleration 3 rad/s² counterclockwise. Point A has acceleration $2\\mathbf i$ m/s². Find the acceleration of B.

Position vector:

$$\\mathbf r_{B/A}=1.5\\mathbf i$$

Angular acceleration term:

$$\\boldsymbol\\alpha\\times\\mathbf r_{B/A}
=(3\\mathbf k)\\times(1.5\\mathbf i)=4.5\\mathbf j$$

Normal term:

$$-\\omega^2\\mathbf r_{B/A}=-4^2(1.5\\mathbf i)=-24\\mathbf i$$

Therefore:

$$\\mathbf a_B=2\\mathbf i+4.5\\mathbf j-24\\mathbf i$$

$$\\boxed{\\mathbf a_B=-22\\mathbf i+4.5\\mathbf j\\text{ m/s}^2}$$

B accelerates left and upward.

## 4. Worked example — rotating link with a slider

A 0.4 m link AB connects a horizontal slider A to a pin B. At an instant the link is horizontal. A moves right at 1 m/s and has acceleration 2 m/s² to the right. The link rotates counterclockwise at 3 rad/s. Find the acceleration components of B in terms of angular acceleration $\\alpha$.

Since:

$$\\mathbf r_{B/A}=0.4\\mathbf i$$

the relative acceleration is:

$$\\mathbf a_B=2\\mathbf i+\\alpha\\mathbf k\\times0.4\\mathbf i-3^2(0.4\\mathbf i)$$

$$\\boxed{\\mathbf a_B=(-1.6)\\mathbf i+(0.4\\alpha)\\mathbf j\\text{ m/s}^2}$$

This gives the acceleration components in terms of the unknown angular acceleration. If the problem also specifies B's guide or another constraint, that condition supplies the additional equation needed to solve for $\\alpha$.

## 5. Why the normal term is essential

Even if angular velocity is constant, a point on a rotating body still has centripetal acceleration:

$$a_n=\\omega^2r$$

For example, if $\\alpha=0$, the tangential relative acceleration is zero, but the normal term remains:

$$\\mathbf a_{B/A}=-\\omega^2\\mathbf r_{B/A}$$

A common exam error is to write only $\\alpha r$ and omit $\\omega^2r$.

## 6. Combined velocity and acceleration solution strategy

For a link-and-slider mechanism:

1. Draw the mechanism at the specified instant.
2. Write the position vector between two points.
3. Apply the relative velocity equation.
4. Use the known direction of slider velocity to obtain an equation.
5. Solve angular velocity.
6. Apply the relative acceleration equation.
7. Use the guide direction to eliminate the forbidden acceleration component.
8. Solve angular acceleration and remaining unknowns.
9. Check units: angular acceleration in rad/s²; linear acceleration in m/s².

## 7. Practice problems

**A.** A 2 m bar rotates at 5 rad/s with zero angular acceleration. Find the magnitude of the normal relative acceleration between its ends.

$$a_n=\\omega^2L=25(2)=50\\text{ m/s}^2$$

**B.** A 0.8 m bar has angular acceleration 4 rad/s². Find the magnitude of tangential relative acceleration between its ends.

$$a_t=\\alpha L=4(0.8)=3.2\\text{ m/s}^2$$

**C.** A 1 m horizontal bar has $\\omega=2$ rad/s and $\\alpha=3$ rad/s² counterclockwise. If A is instantaneously fixed, find the acceleration of B.

$$\\mathbf a_B=3\\mathbf k\\times1\\mathbf i-4(1\\mathbf i)$$

$$\\boxed{\\mathbf a_B=-4\\mathbf i+3\\mathbf j\\text{ m/s}^2}$$

## 8. Quick comparison

| Quantity | Relative term | Direction |
|---|---|---|
| Velocity | $\\omega r$ | Perpendicular to link |
| Tangential acceleration | $\\alpha r$ | Perpendicular to link |
| Normal acceleration | $\\omega^2r$ | Along link toward reference point |

## 9. Common mistakes

- Omitting the normal term $-\\omega^2\\mathbf r$.
- Giving the normal term the wrong direction.
- Confusing angular velocity $\\omega$ with angular acceleration $\\alpha$.
- Using $\\omega^2$ with a negative sign; the direction is already represented by $-\\mathbf r$.
- Assuming a slider has acceleration only because its velocity is along a guide; its acceleration direction is also constrained to the guide for a straight guide.

---
**Unit IV progress:** Lessons 29–36 now cover particle kinematics, constrained motion, rigid-body translation and rotation, fixed-axis rotation, relative velocity and relative acceleration.