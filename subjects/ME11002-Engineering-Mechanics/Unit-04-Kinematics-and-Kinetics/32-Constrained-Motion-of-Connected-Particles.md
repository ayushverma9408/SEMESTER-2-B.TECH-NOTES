# Lesson 32 — Constrained Motion of Connected Particles

> **Goal:** Relate the motions of connected particles using constant rope length and geometric constraints.

## 1. What is constrained motion?

When particles are connected by an inextensible rope, their motions cannot be chosen independently. If one part of the rope lengthens, another part must shorten by the same total amount, subject to the pulley geometry.

The key idea is:

$$\boxed{\text{Write the total rope length before differentiating.}}$$

This is safer than trying to memorise signs for every pulley arrangement.

Assume ideal pulleys and a light, inextensible rope unless the question states otherwise.

## 2. One fixed pulley

A single rope passes over a fixed pulley and connects particles A and B.

Choose downward coordinates $y_A$ and $y_B$ as positive. The constant rope length gives:

$$y_A+y_B=C$$

Differentiate:

$$v_A+v_B=0$$

Differentiate again:

$$a_A+a_B=0$$

Therefore, with these common coordinate directions, the particles have equal speed magnitudes and opposite signed velocities and accelerations.

## 3. One movable pulley

A movable pulley is supported by two rope segments. If the free end is pulled by distance $x$, the movable pulley moves by half that distance in the opposite rope-length sense.

For a common arrangement with one movable pulley attached to block A and a free end carrying block B, choose downward coordinates for both blocks. The rope-length equation can be written:

$$2y_A+y_B=C$$

Differentiating:

$$2v_A+v_B=0$$

$$2a_A+a_B=0$$

Thus:

$$|v_B|=2|v_A|,\qquad |a_B|=2|a_A|$$

**Important:** This equation applies to the described one-movable-pulley arrangement. For another arrangement, draw the rope and count the variable supporting segments; do not assume the same coefficient.

## 4. Worked example — fixed pulley

Two blocks are connected by a single rope over a fixed pulley. Block A moves downward at 3 m/s². Find the acceleration of B using downward-positive coordinates for both blocks.

Rope constraint:

$$y_A+y_B=C$$

$$a_A+a_B=0$$

Given $a_A=+3$ m/s²:

$$3+a_B=0$$

$$\boxed{a_B=-3\text{ m/s}^2}$$

The negative sign means B accelerates upward.

## 5. Worked example — movable pulley

A block A is attached to a movable pulley supported by two segments of one rope. The free end is connected to block B. Take downward as positive for both blocks. If A accelerates downward at 1.2 m/s², find B's acceleration.

Constraint:

$$2y_A+y_B=C$$

Differentiate twice:

$$2a_A+a_B=0$$

$$2(1.2)+a_B=0$$

$$\boxed{a_B=-2.4\text{ m/s}^2}$$

Block B accelerates upward at 2.4 m/s².

## 6. General procedure for complicated pulley systems

1. Draw the complete rope path.
2. Identify which rope segments change length when each block moves.
3. Define coordinates and positive directions.
4. Write total rope length as a constant.
5. Differentiate once for velocity relations.
6. Differentiate again for acceleration relations.
7. Substitute known values with signs.
8. Check the physical direction.

For a rope segment whose length changes by $y$, its contribution appears once. If two supporting segments both change with the movable pulley position, that coordinate appears twice.

## 7. Worked example — position constraint with a changing segment count

A movable pulley is supported by three variable rope segments, all changing by the same displacement $y_A$. The free end has coordinate $y_B$. The rope-length relation is:

$$3y_A+y_B=C$$

If $v_A=0.4$ m/s downward, find $v_B$ using downward-positive coordinates.

Differentiate:

$$3v_A+v_B=0$$

$$v_B=-3(0.4)=\boxed{-1.2\text{ m/s}}$$

This illustrates the coefficient-counting method; the actual coefficient must come from the geometry of the rope path shown in a problem.

## 8. Relative motion and constraints are related but not identical

Relative motion compares two independently described motions:

$$\mathbf v_{B/A}=\mathbf v_B-\mathbf v_A$$

A rope constraint imposes an equation linking their coordinates. It is a physical restriction, not merely a definition of relative velocity.

## 9. Practice problems

### Problem A

Two blocks are connected over a fixed pulley. A moves upward at 2 m/s. Find B's velocity direction and speed.

**Answer:** B moves downward at 2 m/s.

### Problem B

For a one-movable-pulley arrangement, $2y_A+y_B=C$. If A moves upward at 0.5 m/s, find B's velocity.

With downward-positive coordinates, $v_A=-0.5$ m/s:

$$2(-0.5)+v_B=0$$

$$\boxed{v_B=1.0\text{ m/s downward}}$$

### Problem C

Why must the rope-length equation be differentiated rather than simply equating all block speeds?

**Answer:** Different arrangements have different numbers of variable rope segments, which produce different displacement, velocity and acceleration ratios.

## 10. Common mistakes

- Forgetting that the rope length is constant.
- Counting only one segment when two or more segments change.
- Mixing coordinate directions halfway through a calculation.
- Assuming every pulley arrangement gives a 2:1 ratio.
- Confusing speed ratios with signed velocity relations.

---
**Unit IV progress:** Lessons 29–32 introduce rectilinear motion, Cartesian curvilinear motion, tangential-normal acceleration and constrained motion.
