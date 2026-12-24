# Lesson 33 — Logic Gates and Truth Tables

## 1. Digital logic basics

Digital circuits represent information using two logic levels:
- Logic 0: LOW.
- Logic 1: HIGH.

A logic gate performs a Boolean operation on one or more binary inputs and produces a binary output.

## 2. NOT gate

The NOT gate inverts its input:

$$Y=\overline A$$

| A | Y |
|---:|---:|
| 0 | 1 |
| 1 | 0 |

## 3. Two-input basic gates

### AND gate

Output is 1 only when both inputs are 1.

$$Y=A\cdot B$$

### OR gate

Output is 1 when at least one input is 1.

$$Y=A+B$$

### NAND gate

NAND is the complement of AND:

$$Y=\overline{AB}$$

### NOR gate

NOR is the complement of OR:

$$Y=\overline{A+B}$$

### XOR gate

XOR is 1 when the inputs are different:

$$Y=A\oplus B=\overline A B+A\overline B$$

### XNOR gate

XNOR is 1 when the inputs are equal:

$$Y=\overline{A\oplus B}=AB+\overline A\overline B$$

## 4. Combined truth table

| A | B | AND | OR | NAND | NOR | XOR | XNOR |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

## 5. Universal gates

NAND and NOR are called universal gates because any Boolean function can be implemented using only NAND gates or only NOR gates.

For example, NOT using NAND:

$$\overline A=A\ \text{NAND}\ A$$

AND using NAND:

$$AB=\overline{\overline{AB}}$$

OR using NAND (De Morgan's theorem):

$$A+B=\overline{\overline A\cdot\overline B}$$

## 6. How to construct a truth table

For $n$ binary inputs, there are:

$$2^n$$

possible input combinations.

For two inputs, list 00, 01, 10 and 11. Evaluate the Boolean expression row by row.

## 7. Practice questions

1. How many rows are in a truth table with 3 inputs? **Answer:** $2^3=8$.
2. Which gate outputs 1 only when both inputs are 1? **Answer:** AND.
3. Which gate outputs 1 for unequal inputs? **Answer:** XOR.
4. Which gates are universal? **Answer:** NAND and NOR.
5. Write NOT using NAND. **Answer:** $\overline A=A\text{ NAND }A$.
6. What is XNOR's output when $A=B$? **Answer:** 1.

**Quick revision:** AND = both; OR = at least one; XOR = different; XNOR = equal; NAND/NOR = complemented AND/OR.