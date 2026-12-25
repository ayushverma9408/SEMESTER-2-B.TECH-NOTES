# Lesson 50 — Digital Electronics: Solved Practice

## 1. Boolean simplification

**Example 1:** Simplify \(F=A+AB\).

\[
F=A(1+B)=A
\]

This is the absorption law.

**Example 2:** Apply De Morgan:

\[
\overline{A(B+C)}=\bar A+\overline{(B+C)}
=\bar A+\bar B\bar C
\]

## 2. K-map strategy

For SOP, group 1s; for POS, group 0s. Use Gray-code ordering and groups sized as powers of two. A variable that changes within a group disappears.

**Example 3:**

\[
F(A,B,C)=\Sigma m(1,3,5,7)
\]

Each minterm has \(C=1\), so the four-cell group gives

\[
\boxed{F=C}
\]

## 3. Adders

**Example 4:** A full adder has \(A=1,B=1,C_{in}=0\).

\[
S=1\oplus1\oplus0=0
\]

\[
C_{out}=AB+AC_{in}+BC_{in}=1
\]

The binary sum is 10.

## 4. MUX and DEMUX

A 4-to-1 MUX with select \(S_1S_0=01\) selects \(I_1\). A 1-to-4 DEMUX with the same select sends its input to \(Y_1\), with other outputs inactive in the active-high convention.

## 5. Practice set

1. Simplify \(A+0\). **Answer:** \(A\).
2. Simplify \(A\cdot1\). **Answer:** \(A\).
3. Find \(\overline{A+B}\). **Answer:** \(\bar A\bar B\).
4. XOR output when inputs differ? **Answer:** 1.
5. How many select lines for 8-to-1 MUX? **Answer:** 3.
6. How many outputs for 1-to-8 DEMUX? **Answer:** 8.
7. What is the sum output for full-adder inputs 1, 1, 1? **Answer:** 1.
8. What is the carry output for full-adder inputs 1, 1, 1? **Answer:** 1.

## 6. Short exam questions

- Distinguish combinational and sequential circuits.
- State De Morgan's theorems.
- Explain K-map wrap-around adjacency.
- Draw half-adder and full-adder block diagrams.
- Compare MUX and DEMUX.
- Explain how a MUX can implement a Boolean function.

## 7. Final method

For logic design questions, write the truth table before simplifying. For K-maps, label Gray-code axes explicitly. For adders, show carry propagation. For MUX/DEMUX questions, identify select-line count and selected channel before writing the output.