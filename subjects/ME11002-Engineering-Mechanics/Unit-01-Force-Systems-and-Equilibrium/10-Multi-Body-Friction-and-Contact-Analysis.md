# Lesson 10 — Multi-Body Friction and Contact Analysis

> **Challenge level:** In a system with several touching bodies, friction at one interface is not automatically equal to friction at another. Isolate bodies one at a time and apply Newton's third law to each contact pair.

## 1. Why separate-body analysis matters

Consider two blocks, A and B, in contact. The contact force exerted by A on B is equal and opposite to the force exerted by B on A.

However:
- The normal forces at different interfaces may have different magnitudes.
- Each interface has its own coefficient of friction.
- One interface may be sticking while another is at impending slip.
- A body may be in equilibrium even when the complete system is about to move.

For every contact, identify its normal force and tangential friction force separately.

## 2. Block resting on another block

Suppose block B rests on block A, and A rests on a horizontal floor.

If no vertical external force acts other than weights and contact reactions:

For B:

$$N_{AB}=W_B$$

For A, if the floor is horizontal:

$$N_{\text{floor}}=W_A+W_B$$

These normal reactions are not equal. The floor supports both blocks, while the A-B interface supports only B.

## 3. Worked problem — horizontal force applied to the upper block

Block B, weighing 100 N, rests on block A, weighing 200 N. The coefficient of static friction between A and B is 0.40. The floor under A is smooth. A horizontal force $P$ is applied to B. Find the largest $P$ for which the two blocks can remain in equilibrium.

### Step 1: Isolate B

The vertical normal reaction between the blocks is:

$$N_{AB}=100\text{ N}$$

The maximum friction at this interface is:

$$F_{AB,\max}=0.40(100)=40\text{ N}$$

For B to remain in horizontal equilibrium, friction must balance P:

$$P=F_{AB}$$

Thus the maximum possible P is 40 N.

### Step 2: Isolate A

The friction exerted by B on A is equal and opposite to the friction on B. It is balanced by the floor reaction only if the floor can provide horizontal friction. But the floor is smooth, so it cannot.

Therefore, for the complete two-block system to remain at rest, a nonzero P cannot be balanced by an external horizontal force.

**Conclusion:** The system as a whole cannot remain in equilibrium for any nonzero P because the floor is smooth. The 40 N value is only the upper-block interface limit, not a valid system equilibrium load.

**Lesson:** Always check the FBD of every body and the system as a whole. A calculation for one interface does not prove global equilibrium.

## 4. Corrected configuration — rough floor

Now suppose the floor under A has coefficient of static friction $\mu_f=0.25$, while the A-B coefficient remains 0.40. Find the maximum P for which the two blocks remain at rest.

For B:

$$N_{AB}=100\text{ N}$$

$$F_{AB,\max}=0.40(100)=40\text{ N}$$

For A, the floor normal is:

$$N_f=200+100=300\text{ N}$$

Maximum floor friction:

$$F_{f,\max}=0.25(300)=75\text{ N}$$

The applied force on the combined two-block system must be balanced by floor friction. Its limit is 75 N. The A-B interface can transmit at most 40 N, but the force transmitted from B to A is P in equilibrium. Hence:

$$P_{\max}=\min(40,75)=40\text{ N}$$

The upper interface is the limiting contact.

## 5. General contact-capacity principle

For a simple chain of bodies in static equilibrium, a contact may need to transmit a particular tangential force. Compare the required force with that interface's capacity:

$$|F_i|\leq\mu_iN_i$$

If the required friction exceeds the maximum at any one interface, the assumed static state is impossible.

For multiple bodies, do not simply add all friction capacities. The forces must satisfy each body's equilibrium and each interface's own friction limit.

## 6. Worked problem — two blocks on a rough floor, force applied to lower block

A 100 N block B rests on a 200 N block A. A is on a rough horizontal floor. The coefficient of friction between A and B is 0.30, and between A and the floor is 0.20. A horizontal force P is applied to A. Find the largest P for which the system can remain at rest, assuming B has no other horizontal force.

### Step 1: Upper block B

There is no applied horizontal force on B. For B to remain at rest, the friction at A-B must be zero:

$$F_{AB}=0$$

### Step 2: Floor contact

The floor supports both weights:

$$N_f=100+200=300\text{ N}$$

Maximum floor friction:

$$F_{f,\max}=0.20(300)=60\text{ N}$$

Therefore:

$$P_{\max}=60\text{ N}$$

The A-B friction coefficient is irrelevant in this particular idealized arrangement because no horizontal force needs to be transmitted across that interface.

## 7. How to solve any multi-body friction problem

1. Draw the full system and mark every contact.
2. List the possible relative motion at each interface.
3. Draw a separate FBD for every body.
4. For each contact, use a distinct normal and friction symbol.
5. Apply equal-and-opposite contact forces to the two bodies.
6. Write equilibrium for each body.
7. Apply $|F_i|\leq\mu_iN_i$ at each static contact.
8. Identify which contact reaches its limit first.
9. Recheck the assumed motion pattern.

## 8. Challenging practice

### Problem A

A 50 N block rests on a 150 N block. The coefficient of friction between them is 0.25. Find the maximum horizontal force that can be applied to the upper block if the lower block is held fixed and cannot move.

**Solution**

$$N=50\text{ N}$$

$$P_{\max}=\mu N=0.25(50)=12.5\text{ N}$$

### Problem B

A 70 N block rests on a 130 N block. The floor is rough with $\mu_f=0.30$. The interface between the blocks has $\mu_{AB}=0.20$. A horizontal force is applied to the upper block. Determine the largest force for complete static equilibrium.

**Solution**

Upper interface capacity:

$$F_{AB,\max}=0.20(70)=14\text{ N}$$

Floor capacity:

$$F_{f,\max}=0.30(200)=60\text{ N}$$

The upper interface is the limiting one, so:

$$P_{\max}=14\text{ N}$$

### Problem C — Conceptual

Can the friction forces at two different interfaces be assumed equal?

**Answer:** No. They depend on the equilibrium of the bodies between the interfaces. Equality may occur in a particular arrangement, but it must be derived.

## 9. Exam traps

- Drawing the same friction arrow on both bodies at one contact.
- Using the total weight for every normal reaction.
- Combining bodies too early and losing internal contact forces that are needed.
- Adding friction capacities without checking equilibrium.
- Forgetting to check whether the floor itself can balance the applied horizontal load.

---
**Next:** Unit I advanced solved problems — choose the model, draw the FBD and solve completely.
