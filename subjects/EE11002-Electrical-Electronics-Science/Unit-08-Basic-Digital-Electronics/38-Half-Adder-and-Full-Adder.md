# Lesson 38 — Half Adders and Full Adders

## 1. What is an adder?

An adder is a combinational circuit that performs binary addition. It produces a **sum** bit and a **carry** bit.

## 2. Half adder

A half adder adds two input bits \(A\) and \(B\). It has no carry input.

| A | B | Sum \(S\) | Carry \(C\) |
|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

The Boolean equations are

\[
\boxed{S=A\oplus B},\qquad \boxed{C=AB}.
\]

It can be built using one XOR gate and one AND gate.

## 3. Full adder

A full adder adds \(A\), \(B\), and an incoming carry \(C_{in}\).

| A | B | \(C_{in}\) | S | \(C_{out}\) |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

\[
S=A\oplus B\oplus C_{in}
\]

\[
C_{out}=AB+AC_{in}+BC_{in}
\]

The carry is 1 whenever at least two of the three inputs are 1.

## 4. Full adder using two half adders

First half adder:

\[
S_1=A\oplus B,\quad C_1=AB
\]

Second half adder:

\[
S=S_1\oplus C_{in},\quad C_2=S_1C_{in}
\]

Combine carries:

\[
\boxed{C_{out}=C_1+C_2}
\]

Thus two half adders and one OR gate can implement a full adder.

## 5. Worked binary addition

Add \(1+1+1\). The decimal total is 3, which is binary 11. Therefore, \(S=1\) and \(C_{out}=1\). This is the full-adder row \(A=B=C_{in}=1\).

## 6. Half adder versus full adder

| Feature | Half adder | Full adder |
|---|---|---|
| Inputs | 2 | 3 |
| Carry input | No | Yes |
| Outputs | Sum, carry | Sum, carry |
| Typical role | Initial bit stage | Multi-bit addition |

## 7. Practice

1. Write half-adder sum equation. **Answer:** \(A\oplus B\).
2. Write half-adder carry equation. **Answer:** \(AB\).
3. When is full-adder carry 1? **Answer:** When at least two inputs are 1.
4. Can a half adder alone add a carry from a previous stage? **Answer:** No.
5. How can a full adder be built from half adders? **Answer:** Two half adders and an OR gate.

## 8. Exam approach

Draw the truth table first, derive the sum from odd parity, derive carry from the rows where the binary total is at least 2, and label \(C_{in}\) and \(C_{out}\) clearly.