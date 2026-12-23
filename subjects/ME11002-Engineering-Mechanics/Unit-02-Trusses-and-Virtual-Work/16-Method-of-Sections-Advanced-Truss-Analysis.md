# Lesson 16 — Method of Sections: Advanced Truss Analysis

> **Core idea:** If the question asks for only a few member forces in a large truss, cut through the truss and analyse one side. A well-chosen moment centre can eliminate two unknown cut-member forces at once.

## 1. Why use the method of sections?

The method of joints is systematic, but it may require solving many joints before reaching a member far from the supports.

The **method of sections** is more direct when:
- Only selected member forces are required.
- The required members can be crossed by one imaginary cut.
- One side of the cut has manageable external forces.

For a planar section, apply:

$$\sum F_x=0,\qquad \sum F_y=0,\qquad \sum M_O=0$$

A section should normally cut no more than three unknown member forces in a plane truss.

## 2. How to choose a useful section

1. Mark the member or members whose forces are requested.
2. Draw an imaginary cut crossing those members.
3. Ensure the cut separates the truss into two parts.
4. Choose the simpler side of the cut.
5. Draw the FBD of that side.
6. Assume cut-member forces are tensile, pointing away from the cut section.
7. Use moments about the intersection of two cut-member lines to eliminate those two unknowns.
8. Use force equilibrium for the remaining unknowns.

If two cut-member lines are parallel, they do not intersect at a finite point. Choose another moment centre or use force equations.

## 3. Worked problem — section through three members

Consider a pin-jointed truss with joints:

- A = $(0,0)$ m.
- B = $(4,0)$ m.
- C = $(8,0)$ m.
- D = $(2,3)$ m.
- E = $(6,3)$ m.

Its members are AB, BC, AD, DB, DE, BE and EC. A is a pin support and C is a roller support. A 10 kN downward load acts at D.

Find the forces in members AB, DB and DE using a section through those three members.

<AsyncImage query="plane truss five joints A B C bottom D E top pin support left roller right members AB BC AD DB DE BE EC engineering statics diagram" aspectRatio="16:9" fit="contain"/>

### Step 1: Whole-truss support reactions

There is no horizontal external load:

$$A_x=0$$

Take moments about A:

$$8C_y-10(2)=0$$

$$C_y=2.5\text{ kN}$$

Vertical equilibrium:

$$A_y+C_y-10=0$$

$$A_y=7.5\text{ kN}$$

### Step 2: Cut through AB, DB and DE

Choose the left-hand part containing A and D.

Assume the three cut-member forces are tensile:
- $F_{AB}$ acts horizontally to the right on the left section at B.
- $F_{DB}$ acts from D toward B.
- $F_{DE}$ acts horizontally to the right at D.

For member DB, the geometry from D to B is 2 m right and 3 m down:

$$L_{DB}=\sqrt{2^2+3^2}=\sqrt{13}$$

Its direction components are:

$$\left(\frac{2}{\sqrt{13}},-\frac{3}{\sqrt{13}}\right)$$

### Step 3: Take moments about B

The forces in AB and DB pass through B, so their moments about B are zero.

The reaction at A is 4 m horizontally left of B. The 10 kN load at D is 2 m left and 3 m above B. The force in DE is horizontal at a height of 3 m.

Taking counterclockwise moments as positive:

$$-7.5(4)+10(2)-3F_{DE}=0$$

$$-30+20-3F_{DE}=0$$

$$F_{DE}=-\frac{10}{3}=-3.33\text{ kN}$$

The negative sign means **compression**.

### Step 4: Vertical equilibrium of the left section

$$\sum F_y=0$$

$$7.5-10-\frac{3}{\sqrt{13}}F_{DB}=0$$

$$F_{DB}=-\frac{2.5\sqrt{13}}{3}$$

$$F_{DB}\approx-3.00\text{ kN}$$

So DB is in **compression**.

### Step 5: Horizontal equilibrium

$$\sum F_x=0$$

$$F_{AB}+\frac{2}{\sqrt{13}}F_{DB}+F_{DE}=0$$

Substitute the signed values:

$$F_{AB}-1.67-3.33=0$$

$$F_{AB}=5.00\text{ kN}$$

AB is in **tension**.

### Final answers

| Member | Force | Nature |
|---|---:|---|
| AB | 5.00 kN | Tension |
| DB | 3.00 kN | Compression |
| DE | 3.33 kN | Compression |

## 4. Why the moment-centre trick works

Suppose three unknown cut forces are present. If two of their lines of action intersect at point O, both have zero moment about O.

The moment equation then contains only the third unknown cut force and known external forces:

$$\sum M_O=0$$

This is the main advantage of the method of sections. It is not a new law of mechanics; it is ordinary rigid-body equilibrium used on a carefully selected part of the truss.

## 5. Method of joints versus method of sections

| Method of joints | Method of sections |
|---|---|
| Isolate one pin joint | Isolate one side of an imaginary cut |
| Usually solves two unknowns at a time | Can solve selected members directly |
| Best for many or all member forces | Best for a few chosen member forces |
| Uses $\sum F_x=0$ and $\sum F_y=0$ at each joint | Uses force and moment equilibrium of a section |

Both methods use the same ideal truss assumptions and should give the same member forces.

## 6. Common exam traps

- Cutting through more than three unknown members and expecting only three equilibrium equations to solve them.
- Choosing the side with more loads and reactions when the other side is simpler.
- Taking moments about a point that does not eliminate the intended unknowns.
- Using incorrect perpendicular distances in the moment equation.
- Forgetting the direction components of an inclined cut member.
- Reporting a negative assumed-tension force as negative tension instead of compression.
- Drawing the cut-member forces in inconsistent directions.

## 7. Challenging practice

### Problem A — selecting the cut

A section crosses three unknown members. Two of their lines of action intersect at point O. Which equilibrium equation should you use first to find the third member force?

**Answer:** Take moments about O. The two intersecting unknown forces produce zero moment about O.

### Problem B — sign interpretation

A member is assumed to be in tension during section analysis and the answer is $-18$ kN. State the actual nature and magnitude.

**Answer:** 18 kN compression.

### Problem C — choosing a method

A truss has 20 members, but the question asks only for the force in one diagonal near the centre. Which method is likely more efficient?

**Answer:** Method of sections, provided a cut can isolate that diagonal with no more than two other unknown member forces.

## 8. Unit II progress checklist

- [ ] Identify ideal truss assumptions and two-force members.
- [ ] Determine support reactions from whole-truss equilibrium.
- [ ] Check determinacy and geometric stability.
- [ ] Identify zero-force members.
- [ ] Solve member forces by method of joints.
- [ ] Select efficient cuts by method of sections.
- [ ] Interpret negative assumed-tension results as compression.
- [ ] Verify force and moment equilibrium.

---
**Next:** Continue with advanced truss configurations and the principle of virtual work.
