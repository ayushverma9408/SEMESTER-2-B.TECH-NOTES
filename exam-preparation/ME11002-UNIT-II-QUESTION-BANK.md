# ME11002 — Unit II Question Bank
## Trusses and Virtual Work

**Scope:** Simple plane trusses; support reactions; zero-force members; method of joints; method of sections; principle of virtual work; connected-body and pulley constraints; static-equilibrium applications.

**Question provenance:** All questions in this bank are original practice questions. They are not claimed to be textbook exercise reproductions or verified PYQs. The topic sequence follows the Unit II subject lessons (Lessons 13–20).

---

## 1. Syllabus and lesson checklist

- [ ] Ideal plane-truss assumptions and two-force members.
- [ ] Pin and roller reactions; whole-truss equilibrium.
- [ ] Determinacy count and geometric stability distinction.
- [ ] Zero-force-member rules and their conditions.
- [ ] Method of joints with tension-first sign convention.
- [ ] Direction ratios and inclined-member components.
- [ ] Method of sections and efficient moment centres.
- [ ] Virtual displacement, virtual work and equilibrium.
- [ ] Connected-body displacement constraints.
- [ ] Fixed and movable pulley applications.

## 2. Core theory and formula sheet

### 2.1 Ideal plane truss

A plane truss is an assembly of straight members connected at ideal pin joints, with the structure and loading in one plane. Under the elementary idealisation, loads and reactions act at joints, member self-weight is neglected or converted to joint loads, and each member carries axial tension or compression only.

- **Tension:** the member pulls away from the joint.
- **Compression:** the member pushes towards the joint.
- A member loaded only at its two ends is a two-force member; its end forces are equal, opposite and collinear.

### 2.2 Whole-truss equilibrium

For a plane truss treated as one rigid body:

$$\sum F_x=0,\qquad \sum F_y=0,\qquad \sum M_O=0.$$

A pin support normally supplies two reaction components; a roller supplies one reaction normal to its supporting surface.

For a common stable plane truss, the count

$$m+r=2j$$

is a useful determinacy check, where $m$ is the number of members, $r$ the number of external reaction components and $j$ the number of joints. **It is not a proof of geometric stability.** Inspect the actual geometry and support arrangement.

### 2.3 Zero-force members

1. At an unloaded joint with exactly two non-collinear members, both are zero-force members.
2. At an unloaded joint with three members, two collinear, the third non-collinear member is zero-force.

The joint must have no external load or support reaction for these simple rules. A zero-force member for one load case may still be essential for stability or another load case.

### 2.4 Method of joints

At each isolated joint:

$$\sum F_x=0,\qquad \sum F_y=0.$$

Assume unknown member forces are in tension (arrows away from the joint). A positive result confirms tension; a negative result means compression.

For a member with horizontal projection $a$, vertical projection $b$ and length $L$:

$$L=\sqrt{a^2+b^2},\qquad \cos\theta=\frac{a}{L},\qquad \sin\theta=\frac{b}{L}.$$

Thus the components have magnitudes $F(a/L)$ and $F(b/L)$, with signs set by the member direction.

Start at a joint with no more than two unknown member forces.

### 2.5 Method of sections

Cut through the required members and isolate the simpler side. For a plane section, use:

$$\sum F_x=0,\qquad \sum F_y=0,\qquad \sum M_O=0.$$

A useful cut normally crosses no more than three unknown member forces. Taking moments about the intersection of two cut-member lines can eliminate those two unknowns, provided the third has a nonzero moment arm.

### 2.6 Principle of virtual work

For equilibrium under every admissible infinitesimal virtual displacement:

$$\delta W=0.$$

For forces and couples:

$$\sum_i \vec F_i\cdot\delta\vec r_i+\sum_j M_j\delta\theta_j=0.$$

A force contributes $F\,\delta s\cos\phi$, where $\phi$ is the angle between the force and the virtual displacement. An ideal reaction does zero virtual work only when its point has no permitted displacement along the reaction direction. Do not discard reactions automatically.

For a small rotation about a fixed pivot, a point at perpendicular distance $r$ has displacement magnitude $r\,\delta\theta$.

For a light inextensible string over an ideal fixed pulley, the two end displacements have equal magnitudes and opposite directions along the string path. For a single ideal movable pulley supported by two string segments, the free end moves twice as far as the load.

---

## 3. Worked examples

### Example 1 — Support reactions

A simply supported truss has a 9 m span. Downward loads of 6 kN and 15 kN act 2 m and 6 m from the left support A. Find the vertical reactions.

Taking moments about A:

$$9B_y-6(2)-15(6)=0$$
$$9B_y=102\Rightarrow B_y=11.333\text{ kN}.$$

Vertical equilibrium gives:

$$A_y=21-11.333=9.667\text{ kN}.$$

**Answer:** $A_y=9.667$ kN upward; $B_y=11.333$ kN upward.

### Example 2 — Direction ratios and a joint

A member has horizontal and vertical projections 8 m and 6 m. Its length is 10 m, so its direction ratios are $0.8$ and $0.6$. If a tensile member force is 5 kN, its component magnitudes are 4 kN horizontal and 3 kN vertical. Assign component signs from the actual joint diagram, not from the magnitudes alone.

### Example 3 — Symmetric triangular truss

A triangular truss has a 6 m base and 4 m height, with a 12 kN downward load at the apex. The base supports are a pin and a roller. By symmetry, each vertical reaction is 6 kN. Each inclined member has length 5 m and vertical direction ratio $4/5$.

At the apex, taking tension as positive:

$$2F\left(\frac45\right)+12=0
\Rightarrow F=-7.5\text{ kN}.$$

Both inclined members are therefore 7.5 kN in compression. Horizontal equilibrium at a base joint gives the bottom chord force:

$$F_{AB}=7.5\left(\frac35\right)=4.5\text{ kN (tension)}.$$

### Example 4 — Section moment

A section cuts three members. The lines of action of two unknown cut forces intersect at O. The known external forces produce a net counterclockwise moment of 24 kN m about O. The third cut force has a perpendicular distance of 3 m and its assumed positive direction produces a clockwise moment.

$$24-3F=0\Rightarrow F=8\text{ kN}.$$

The assumed direction is confirmed. If its cut arrow was drawn away from the isolated section, the member is in tension.

### Example 5 — Virtual work on a lever

A 360 N downward load acts 0.25 m from a pivot. An upward effort $P$ acts 0.75 m from the same pivot. For a small rotation, the vertical displacement magnitudes are $0.25\delta\theta$ and $0.75\delta\theta$.

$$360(0.25\delta\theta)-P(0.75\delta\theta)=0$$
$$P=120\text{ N}.$$

### Example 6 — Movable pulley

An ideal movable pulley supports a 840 N load with two supporting string segments. If the load rises by $\delta y$, the free end moves by $2\delta y$.

$$P(2\delta y)-840(\delta y)=0
\Rightarrow P=420\text{ N}.$$

The free-end displacement is twice the load displacement.

---

## 4. Practice questions

### A. Concepts and short answers

**Q1 (2 marks).** State four assumptions of the ideal plane-truss model.

**Q2 (2 marks).** Distinguish tension and compression using the force direction at a joint.

**Q3 (2 marks).** A plane truss has 10 joints, 17 members and 3 reaction components. Evaluate $m+r-2j$. What can and cannot be concluded?

**Q4 (2 marks).** Why does the determinacy count not prove geometric stability?

**Q5 (2 marks).** State the two standard zero-force-member rules and their conditions.

**Q6 (2 marks).** Why should support reactions normally be found before the method of joints?

**Q7 (2 marks).** Explain the tension-first convention and the meaning of a negative answer.

**Q8 (2 marks).** When is the method of sections more efficient than the method of joints?

**Q9 (2 marks).** State the principle of virtual work for equilibrium.

**Q10 (2 marks).** Give one condition under which an ideal support reaction does zero virtual work.

### B. Truss calculations

**Q11 (4 marks).** A simply supported truss has a 12 m span. Downward loads of 10 kN and 14 kN act 3 m and 9 m from A. Find the vertical support reactions.

**Q12 (3 marks).** A member has projections 9 m horizontally and 12 m vertically. Find its length and direction ratios.

**Q13 (3 marks).** At an unloaded joint, only two non-collinear members meet. Determine their forces and justify your answer.

**Q14 (3 marks).** At an unloaded joint, three members meet; two are collinear. Identify the zero-force member and state the necessary condition.

**Q15 (4 marks).** A symmetric triangular truss has a 10 m base and 12 m height. A 26 kN downward load acts at its apex. Find the force in each inclined member and state its nature. The base supports are a pin and a roller.

**Q16 (4 marks).** A symmetric triangular truss has a 6 m base and 4 m height and carries a 20 kN downward apex load. Find the bottom chord force and its nature.

**Q17 (4 marks).** A joint is connected to a horizontal member and a vertical member. A 7 kN external force acts vertically upward. If the horizontal member has no other horizontal force at the joint, what does horizontal equilibrium require of it?

**Q18 (4 marks).** A truss has 8 joints, 13 members and 3 reaction components. Calculate the determinacy count and explain the limitation of the result.

**Q19 (5 marks).** At a joint, two members have direction vectors from the joint proportional to $(3,4)$ and $(-1,0)$. A 12 kN downward load acts at the joint. Assuming tension in both members, set up the two equilibrium equations. (You are not required to solve if you do not have enough independent information.)

**Q20 (5 marks).** A simply supported truss has span 8 m. Loads of 5 kN and 11 kN act downward at 2 m and 6 m from A. Find the reactions and verify both force and moment equilibrium.

### C. Method of sections and integrated reasoning

**Q21 (4 marks).** A section cuts three unknown members. Two cut-member lines intersect at O. Explain how to choose the first equilibrium equation to isolate the third member.

**Q22 (4 marks).** A cut member has an assumed tensile force of $-16$ kN. State the physical force and explain the sign.

**Q23 (5 marks).** The known forces on one side of a truss cut produce a net counterclockwise moment of 30 kN m about O. A remaining unknown cut force has a 2.5 m perpendicular moment arm and its assumed direction produces a clockwise moment. Find the force.

**Q24 (5 marks).** A truss member requested in a question can be found either by joints or sections. Give two reasons why a section may be the better choice and two checks to validate the result.

**Q25 (5 marks).** Explain why a section should normally cross no more than three unknown member forces in a plane truss.

### D. Virtual work and constraints

**Q26 (3 marks).** A 180 N load acts 0.2 m from a pivot. An upward force acts 0.6 m from the pivot. Find the force using virtual work.

**Q27 (3 marks).** A 500 N block rests on a smooth plane inclined at $30^\circ$. Find the force parallel to and up the plane needed for equilibrium, using virtual work.

**Q28 (3 marks).** Two weights are connected by a light inextensible string over an ideal fixed pulley. If one end moves down by $\delta s$, state the displacement of the other end and write the virtual-work equation.

**Q29 (4 marks).** An ideal movable pulley supports a 900 N load. Find the effort and state the free-end-to-load displacement ratio.

**Q30 (4 marks).** A lever has a 240 N downward load 0.15 m from its pivot and an upward effort 0.6 m from the pivot. Find the effort and show the virtual-work equation.

**Q31 (4 marks).** A couple of 18 N m acts in the same sense as a virtual angular displacement $\delta\theta$. Write its virtual-work contribution. What is the sign if it acts opposite to the displacement?

**Q32 (4 marks).** A student omits every support reaction from a virtual-work equation. Explain why this is not automatically valid.

**Q33 (5 marks).** An ideal movable pulley raises a 1.2 kN load. The free end moves 0.8 m. Find the load displacement and ideal effort by virtual work.

**Q34 (5 marks).** A load of 300 N acts downward at a point 0.4 m from a pivot. An upward force acts at 1.2 m. Derive the equilibrium force using a small virtual rotation, including signs.

**Q35 (5 marks).** A connected system has two external forces $F_1$ and $F_2$ acting along their respective permitted virtual displacements. The constraint gives $\delta s_2=3\delta s_1$ in the positive directions. Write the virtual-work equation for equilibrium and solve for $F_2$ in terms of $F_1$ if their work contributions have opposite signs.

---

## 5. Answer key and checks

| Question | Answer / essential check |
|---|---|
| 1 | Straight members, ideal pin joints, joint-applied loads/reactions, negligible or joint-equivalent self-weight, planar geometry, axial member forces. Any four. |
| 2 | Tension pulls away from a joint; compression pushes towards it. |
| 3 | $17+3-20=0$. Count is consistent with determinacy, but geometry/stability still need inspection. |
| 4 | The count contains no information about whether the member arrangement can deform as a mechanism. |
| 5 | Two non-collinear members at an unloaded joint: both zero. Three members with two collinear at an unloaded joint: the third is zero. |
| 6 | Joint equations include support reactions; whole-truss equilibrium determines them first. |
| 7 | Assume unknowns pull away from the joint. Positive means tension; negative means compression. |
| 8 | When only a few selected member forces are required and a useful cut crosses them. |
| 9 | Total virtual work of external forces and couples is zero for every admissible virtual displacement. |
| 10 | The reaction is perpendicular to the permitted displacement, or its point of application is fixed. |
| 11 | $B_y=[10(3)+14(9)]/12=13$ kN; $A_y=24-13=11$ kN. |
| 12 | $L=15$ m; horizontal ratio $9/15=3/5$, vertical ratio $12/15=4/5$. |
| 13 | Both member forces are zero by joint equilibrium. |
| 14 | The third non-collinear member is zero, provided the joint has no external load or reaction. |
| 15 | Half-base $=5$ m; height $=12$ m; member length $=13$ m. At apex $2F(12/13)=26$, so $F=169/12=14.083$ kN compression. |
| 16 | Inclined member force $=20/[2(4/5)]=12.5$ kN compression. Bottom chord $=12.5(3/5)=7.5$ kN tension. |
| 17 | Horizontal equilibrium requires zero horizontal member force if no other horizontal force acts; the vertical member balances the vertical load if the system is otherwise in equilibrium. |
| 18 | $13+3-16=0$; count is consistent but stability is not established. |
| 19 | With member 1 direction $(3/5,4/5)$ and member 2 direction $(-1,0)$: $(3/5)F_1-F_2=0$; $(4/5)F_1-12=0$ if upward components are positive. |
| 20 | $B_y=[5(2)+11(6)]/8=9.5$ kN; $A_y=16-9.5=6.5$ kN. Check $6.5+9.5=16$ and $8(9.5)=5(2)+11(6)=76$ kN m. |
| 21 | Take moments about O; the two forces whose lines pass through O have zero moment. |
| 22 | 16 kN compression; the negative sign reverses the assumed tensile direction. |
| 23 | $30-2.5F=0$, so $F=12$ kN in the assumed direction. |
| 24 | It can reach a distant member without solving every joint; it can isolate a chosen subset. Validate by force/moment equilibrium and/or an independent joint calculation. |
| 25 | A planar free body provides three independent equilibrium equations; more than three independent unknown cut forces generally cannot be determined from that section alone. |
| 26 | $180(0.2)-P(0.6)=0$, so $P=60$ N. |
| 27 | $P=W\sin30^\circ=250$ N up the plane. |
| 28 | Equal magnitude, opposite direction; e.g. $W_1\delta s-W_2\delta s=0$. |
| 29 | $P=900/2=450$ N; free end moves twice the load. |
| 30 | $240(0.15\delta\theta)-P(0.6\delta\theta)=0$, so $P=60$ N. |
| 31 | $+18\delta\theta$; opposite sense gives $-18\delta\theta$. |
| 32 | A reaction can be omitted only after showing it does zero virtual work for the selected admissible displacement. |
| 33 | $\delta y=0.8/2=0.4$ m; $P(0.8)-1200(0.4)=0$, so $P=600$ N. |
| 34 | $300(0.4\delta\theta)-P(1.2\delta\theta)=0$, so $P=100$ N. |
| 35 | $F_1\delta s_1-F_2(3\delta s_1)=0$, hence $F_2=F_1/3$. |

---

## 6. 50-mark mock examination

**Suggested time:** 90 minutes. **Total:** 50 marks. Attempt without notes before checking the answer key.

### Section A — Short answers (10 marks)

1. State two assumptions of an ideal plane truss. (2)
2. State one zero-force-member rule and its condition. (2)
3. Explain the meaning of a negative member force under the tension-first convention. (2)
4. State the principle of virtual work. (2)
5. When is the method of sections especially useful? (2)

### Section B — Truss analysis (25 marks)

**6. Support reactions (5 marks).** A simply supported truss has a 10 m span. Downward loads of 8 kN and 16 kN act 2 m and 7 m from A. Find both vertical reactions.

**7. Method of joints (8 marks).** A symmetric triangular truss has a 8 m base and 3 m height. A 10 kN downward load acts at the apex. The base joints are supported by a pin and a roller. Find both inclined member forces and the bottom chord force, identifying tension or compression.

**8. Method of sections (6 marks).** A section cuts three members. Two unknown cut-member lines intersect at O. The known forces on the isolated side create a counterclockwise moment of 42 kN m about O. The third member has a perpendicular distance of 3 m and its assumed force direction creates a clockwise moment. Find its force and interpret the sign.

**9. Truss inspection (6 marks).** A plane truss has 12 joints, 21 members and 3 reaction components. Evaluate the determinacy count and state why geometry must still be checked. Also state the zero-force-member rule for an unloaded joint with three members, two collinear.

### Section C — Virtual work (15 marks)

**10. Lever (5 marks).** A 420 N downward load acts 0.3 m from a pivot. An upward effort acts 0.9 m from the pivot. Find the effort using virtual work.

**11. Movable pulley (5 marks).** An ideal movable pulley supports a 1.0 kN load. Find the effort and the free-end displacement when the load rises by 0.25 m.

**12. Connected displacement (5 marks).** Two forces act along their permitted virtual displacements. Their displacement magnitudes satisfy $\delta s_2=2\delta s_1$ and their work contributions are opposite. If $F_1=150$ N, find $F_2$ for equilibrium.

### Mock answer outline

- **Q6:** $10B_y=8(2)+16(7)=128$, so $B_y=12.8$ kN and $A_y=11.2$ kN.
- **Q7:** Half-base 4 m, height 3 m, inclined length 5 m. At apex, $2F(3/5)=10$, giving 8.333 kN compression in each inclined member. Bottom chord $=8.333(4/5)=6.667$ kN tension.
- **Q8:** $42-3F=0$, hence $F=14$ kN in the assumed direction.
- **Q9:** $21+3-24=0$; the count is consistent but not a stability proof. The third non-collinear member is zero at an unloaded joint with two collinear members.
- **Q10:** $420(0.3)-P(0.9)=0$, so $P=140$ N.
- **Q11:** $P=1000/2=500$ N; free end moves $2(0.25)=0.50$ m.
- **Q12:** $150\delta s_1-F_2(2\delta s_1)=0$, so $F_2=75$ N.

---

## 7. Common examination mistakes

1. Starting member analysis before calculating support reactions.
2. Applying zero-force rules at a loaded or supported joint.
3. Treating $m+r=2j$ as conclusive proof of stability.
4. Using incorrect sine/cosine direction ratios.
5. Reporting a negative member force as a negative physical magnitude instead of compression.
6. Choosing a section that crosses too many unknown members.
7. Taking moments with the wrong perpendicular distance or sign.
8. Choosing a virtual displacement that violates a string or link constraint.
9. Giving connected bodies independent displacement magnitudes.
10. Assuming every support reaction does zero virtual work.
11. Forgetting the factor of two for a single ideal movable pulley.
12. Rounding intermediate values too early.

## 8. Final self-assessment tracker

- [ ] I can draw the whole-truss FBD and find support reactions.
- [ ] I can inspect a truss for zero-force members.
- [ ] I can solve a joint using direction ratios.
- [ ] I can distinguish tension from compression consistently.
- [ ] I can choose an efficient section and moment centre.
- [ ] I can state the assumptions and limits of the determinacy count.
- [ ] I can select an admissible virtual displacement.
- [ ] I can derive string/pulley displacement constraints.
- [ ] I can write signed virtual-work equations for forces and couples.
- [ ] I can complete the mock in the suggested time and review every error.

**Readiness standard:** Solve one complete truss by joints, one selected-member problem by sections, and one connected-system virtual-work problem independently, with diagrams, signs, units and checks.
