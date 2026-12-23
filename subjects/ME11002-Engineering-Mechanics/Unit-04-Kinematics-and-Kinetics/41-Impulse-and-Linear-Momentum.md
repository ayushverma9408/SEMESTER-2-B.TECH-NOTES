# Lesson 41 — Impulse and Linear Momentum

> **Goal:** Use impulse and momentum to analyse forces acting over short time intervals, including impact-like events.

## 1. Linear momentum

The linear momentum of a particle is the product of its mass and velocity:

$$\mathbf p=m\mathbf v$$

Momentum is a vector. Its SI unit is kg·m/s. The direction is the same as velocity.

## 2. Impulse of a force

Impulse measures the accumulated effect of force over a time interval:

$$\boxed{\mathbf J=\int_{t_1}^{t_2}\mathbf F\,dt}$$

For a constant force:

$$\mathbf J=\mathbf F\Delta t$$

Its unit is N·s, which is equivalent to kg·m/s.

If force varies with time, impulse is the signed area under the force-time graph. Do not simply multiply the peak force by the full time interval.

## 3. Impulse-momentum principle

Newton's second law gives:

$$\mathbf F=\frac{d\mathbf p}{dt}$$

Integrating over time:

$$\boxed{\mathbf p_1+\sum\mathbf J_{1\to2}=\mathbf p_2}$$

or:

$$\boxed{\sum\mathbf J=m\mathbf v_2-m\mathbf v_1}$$

This is a vector equation and can be resolved into x- and y-components.

## 4. Worked example — constant force over a short time

A 4 kg particle initially moves right at 3 m/s. A constant 20 N force acts right for 0.5 s. Find its final velocity.

Impulse:

$$J=F\Delta t=20(0.5)=10\text{ N·s}$$

Initial momentum:

$$p_1=mv_1=4(3)=12\text{ kg·m/s}$$

Final momentum:

$$p_2=p_1+J=12+10=22\text{ kg·m/s}$$

Therefore:

$$v_2=\frac{22}{4}=\boxed{5.5\text{ m/s to the right}}$$

## 5. Worked example — triangular force-time pulse

A 2 kg particle initially at rest experiences a force that rises linearly from 0 to 30 N over 0.2 s and then falls linearly to zero over the next 0.2 s. Find its final speed, assuming the force acts in one direction.

The force-time graph is a triangle with base 0.4 s and height 30 N:

$$J=\frac12(0.4)(30)=6\text{ N·s}$$

Since initial momentum is zero:

$$mv_2=6$$

$$\boxed{v_2=3\text{ m/s}}$$

## 6. Impulsive and non-impulsive forces

During a very short impact interval:
- Contact forces may be very large and produce significant impulse.
- Weight may be small enough that its impulse is negligible compared with the contact impulse.
- Whether an external impulse can be neglected must be justified by comparing its magnitude, not assumed automatically.

For a system, internal impulses between interacting bodies cancel in the total momentum balance when considered as equal and opposite action-reaction pairs over the same interval.

## 7. When to use impulse-momentum

It is especially useful when:
- The force acts for a short time.
- Force varies with time.
- Initial and final velocities are known or required.
- Acceleration as a function of time is difficult to obtain.
- Two or more bodies interact during a collision.

## 8. Common exam mistakes

1. Treating momentum as a scalar in a two-dimensional problem.
2. Forgetting that impulse is signed and directional.
3. Using peak force times duration for a variable force.
4. Mixing N·s and N without accounting for time.
5. Neglecting external impulse without checking its size.

## 9. Practice problems

**A.** A 3 kg body changes velocity from 2 m/s right to 4 m/s right. Find its impulse.

$$J=m(v_2-v_1)=3(4-2)=6\text{ N·s right}$$

**B.** A 5 kg particle moving at 6 m/s right is brought to rest in 0.2 s by a constant force. Find the average force.

$$F_{avg}=\frac{m(0-6)}{0.2}=-150\text{ N}$$

The force is 150 N to the left.

**C.** A 10 N force acts for 3 s, then a 4 N force acts in the opposite direction for 2 s. Find net impulse.

$$J_{net}=10(3)-4(2)=22\text{ N·s}$$

Net impulse is in the direction of the 10 N force.

---
**Next:** Lesson 42 applies momentum conservation to systems of particles and explains when external impulse matters.