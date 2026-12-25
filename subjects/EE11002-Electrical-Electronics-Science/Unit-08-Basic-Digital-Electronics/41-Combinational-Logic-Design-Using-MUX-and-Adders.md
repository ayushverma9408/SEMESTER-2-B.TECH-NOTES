# Lesson 41 — Combinational Logic Design Using MUX and Adders

## 1. Design workflow

A combinational circuit's outputs depend only on its present inputs. A dependable design sequence is:

1. Understand the statement and identify input/output variables.
2. Construct the truth table.
3. Write the Boolean expression from the rows where output is 1.
4. Simplify using Boolean algebra or a K-map.
5. Implement with gates, a MUX, or an adder block.
6. Verify every truth-table row.

## 2. Function implementation with a 2-to-1 MUX

Consider \(F(A,B)=\bar A B + A\bar B\), which is XOR.

Choose \(A\) as the select line. Evaluate the function for each value of \(A\):

- If \(A=0\), \(F=B\).
- If \(A=1\), \(F=\bar B\).

Therefore connect \(I_0=B\), \(I_1=\bar B\), and \(S=A\). The MUX output is the required XOR function.

## 3. Adder selection

Use a half adder when only two bits are added and no incoming carry exists. Use a full adder when an incoming carry must also be added.

For multi-bit addition, connect the carry output of one stage to the carry input of the next stage. This arrangement is called a ripple-carry adder. Its simplicity comes with a delay: carry must propagate through successive stages.

## 4. Worked example: two-bit addition

Add binary 10 and 01.

- Least significant bit: \(0+1=1\), so sum bit is 1 and carry is 0.
- Next bit: \(1+0+0=1\), so sum bit is 1 and carry is 0.

Result:

\[
\boxed{10_2+01_2=11_2}
\]

## 5. MUX and DEMUX design checks

- MUX: count the possible data sources and choose enough select lines.
- DEMUX: count the destinations and choose enough select lines.
- Adder: identify whether a carry input is required.
- K-map: minimize before implementing when a simpler expression is expected.

## 6. Common mistakes

- Confusing a combinational circuit with a sequential circuit (which has memory).
- Forgetting carry propagation in multi-bit addition.
- Assigning MUX inputs without evaluating the function for each select combination.
- Writing output equations without checking the truth table.

## 7. Practice

1. Which circuit adds two bits without carry input? **Answer:** Half adder.
2. Which circuit routes one input to one of many outputs? **Answer:** DEMUX.
3. How many select lines are needed for a 16-to-1 MUX? **Answer:** 4.
4. What is \(11_2+01_2\)? **Answer:** \(100_2\).
5. What is the first step in combinational design? **Answer:** Identify inputs/outputs and translate the requirement into a truth table.

## 8. Viva questions

- Why is a MUX called a data selector?
- Why does a full adder need a carry input?
- What causes ripple-carry delay?
- Can a MUX implement a Boolean function? Explain the select/data-input method.
- Why must a designed circuit be checked against its truth table?