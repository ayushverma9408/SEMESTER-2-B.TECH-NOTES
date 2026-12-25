# Lesson 42 — Unit VIII Revision and Solved Practice

## 1. One-page concept map

- **Logic gates:** AND, OR, NOT, NAND, NOR, XOR and XNOR.
- **Boolean algebra:** identities, complement, distributive laws and De Morgan's theorems.
- **K-map:** simplify SOP by grouping 1s; simplify POS by grouping 0s.
- **Adder:** half adder has no carry input; full adder includes \(C_{in}\).
- **MUX:** many inputs to one output.
- **DEMUX:** one input to many outputs.

## 2. Essential equations

\[
\text{Half adder: }S=A\oplus B,\quad C=AB
\]

\[
\text{Full adder: }S=A\oplus B\oplus C_{in}
\]

\[
C_{out}=AB+AC_{in}+BC_{in}
\]

\[
\text{2:1 MUX: }Y=\bar S I_0+SI_1
\]

\[
\text{1:2 DEMUX: }Y_0=D\bar S,\quad Y_1=DS
\]

De Morgan:

\[
\overline{A+B}=\bar A\bar B,\qquad
\overline{AB}=\bar A+\bar B
\]

## 3. Solved questions

**Q1.** Simplify \(A+AB\).

Using absorption law:

\[
A+AB=A(1+B)=A
\]

**Q2.** Find the full-adder output for \(A=1,B=0,C_{in}=1\).

\[
S=1\oplus0\oplus1=0
\]

\[
C_{out}=AB+AC_{in}+BC_{in}=0+1+0=1
\]

**Q3.** A 16-to-1 MUX needs how many select lines?

\[
2^n=16\Rightarrow n=4
\]

**Q4.** A 1-to-8 DEMUX has how many outputs and select lines?

It has 8 outputs and \(n=3\) select lines because \(2^3=8\).

**Q5.** State the correct K-map group sizes.

Groups must contain 1, 2, 4, 8 or 16 cells, subject to map size and adjacency.

## 4. Commonly confused facts

| Question | Correct statement |
|---|---|
| NAND output | Complement of AND |
| NOR output | Complement of OR |
| XOR output | 1 when inputs differ |
| XNOR output | 1 when inputs are equal |
| SOP K-map | Group 1s |
| POS K-map | Group 0s |
| MUX | Many-to-one |
| DEMUX | One-to-many |

## 5. Practice set

1. Simplify \(\bar A+A B\). **Answer:** \(\bar A+B\).
2. Find \(1\oplus1\). **Answer:** 0.
3. Find \(1\odot1\) (XNOR). **Answer:** 1.
4. How many cells are in a 4-variable K-map? **Answer:** 16.
5. Can K-map groups wrap around edges? **Answer:** Yes.
6. What is the carry output of a half adder for inputs 1 and 1? **Answer:** 1.
7. How many select lines are needed for an 8-to-1 MUX? **Answer:** 3.
8. Which circuit distributes one data input to a selected output? **Answer:** DEMUX.

## 6. Exam answer structure

For a Boolean simplification: state the law or show the K-map grouping. For a circuit: draw/describe the block, label every input and output, give the truth table, then derive equations. For a numerical: show binary place values and carry at each stage.

## 7. Final self-check

- [ ] I can write truth tables for all basic gates.
- [ ] I can apply De Morgan's theorems.
- [ ] I can simplify 2-, 3- and 4-variable K-maps.
- [ ] I can use don't-care conditions correctly.
- [ ] I can derive half- and full-adder equations.
- [ ] I can identify MUX/DEMUX select lines and outputs.
- [ ] I can implement a small Boolean function using a MUX.

This lesson closes the syllabus-listed concepts of Unit VIII. Use it with Lessons 33–41 for revision.