# Lesson 61 — Two-Block Friction and Impending Slip Challenge

> In a system with more than one body, do not assume that all bodies move together. First test whether static friction can enforce the common-motion constraint.

## Problem — A block placed on another block

A 10 kg block A rests on a 20 kg block B. Block B rests on a smooth horizontal floor. A horizontal force of 90 N pulls B to the right. Between A and B, the coefficient of static friction is 0.30 and the coefficient of kinetic friction is 0.25.

Determine:
1. Whether the blocks move together without slipping.
2. Their accelerations if slipping occurs.
3. The friction force on each block.

Use $g=9.81$ m/s².

## Step 1: Test the no-slip assumption

If the blocks move together, their common acceleration would be:

$$a=\frac{P}{m_A+m_B}=\frac{90}{10+20}=3\text{ m/s}^2$$

The only horizontal force accelerating the upper block is friction. The friction required would therefore be:

$$f_{required}=m_Aa=10(3)=30\text{ N}$$

The normal reaction between the blocks is:

$$N=m_Ag=10(9.81)=98.1\text{ N}$$

Maximum available static friction:

$$f_{s,max}=\mu_sN=0.30(98.1)=29.43\text{ N}$$

Since:

$$30>29.43$$

the no-slip assumption is impossible. The upper block slips relative to the lower block.

## Step 2: Calculate kinetic friction

$$f_k=\mu_kN=0.25(98.1)$$

$$\boxed{f_k=24.525\text{ N}}$$

The lower block moves right faster than the upper block, so friction on A acts right and friction on B acts left.

## Step 3: Acceleration of the upper block

$$\sum F_x=m_Aa_A$$

$$24.525=10a_A$$

$$\boxed{a_A=2.4525\text{ m/s}^2\text{ right}}$$

## Step 4: Acceleration of the lower block

$$P-f_k=m_Ba_B$$

$$90-24.525=20a_B$$

$$\boxed{a_B=3.27375\text{ m/s}^2\text{ right}}$$

The lower block accelerates faster, consistent with the assumed relative slipping.

## Step 5: Action-reaction check

The friction force on A is 24.525 N right. The friction force on B is 24.525 N left. These are equal and opposite because they form an action-reaction pair at the same interface.

They do not produce equal accelerations because the masses and other applied forces differ.

## General no-slip test

If the only horizontal external force P acts on the lower block and the floor is smooth, the common acceleration assumption requires:

$$f_{required}=m_A\frac{P}{m_A+m_B}$$

No slip is possible only if:

$$m_A\frac{P}{m_A+m_B}\leq\mu_s m_Ag$$

For positive $m_A$:

$$\boxed{P\leq\mu_s(m_A+m_B)g}$$

This is a condition for this particular arrangement, not a universal formula for every two-block system.

## Practice

1. Repeat the no-slip test if the applied force is 80 N.
2. If the applied force is 120 N and the kinetic coefficient remains 0.25, calculate both accelerations.
3. Explain why the friction forces on the two blocks are equal in magnitude but their accelerations are not.

**Answers:** 1. Common acceleration would be $80/30=2.667$ m/s²; required friction is 26.67 N, less than 29.43 N, so no slip. 2. $f_k=24.525$ N; $a_A=2.4525$ m/s² and $a_B=(120-24.525)/20=4.77375$ m/s². 3. Newton's third law gives equal and opposite interface forces; acceleration also depends on mass and all other forces.

---
**Key lesson:** Always test static friction before switching to kinetic friction. Never assume the blocks move together merely because they are in contact.