# Lesson 26 — Boolean Algebra

> **Unit II: Set Theory, Functions and Algebraic Structures**  
> **Prerequisite:** Propositional logic, set operations and lattices  
> **Learning goal:** Understand Boolean algebra, its laws and its connection to logic, sets and digital circuits.

---

## 1. What is Boolean algebra?

Boolean algebra is an algebraic system built around two values:
- 0 (false)
- 1 (true)

It is used in:
- propositional logic;
- set theory;
- digital electronics;
- logic-gate design;
- database conditions and computer programming.

Unlike ordinary arithmetic, Boolean operations follow special rules. For example:

$$
1+1=1
$$

in Boolean algebra, where $+$ represents OR, not ordinary numerical addition.

## 2. Basic Boolean operations

There are three basic operations.

| Operation | Symbol | Meaning |
|---|---|---|
| AND | $A\cdot B$ or $A\wedge B$ | True only if both are true |
| OR | $A+B$ or $A\vee B$ | True if at least one is true |
| NOT | $\overline A$ or $\neg A$ | Reverses the value |

### Truth table

| $A$ | $B$ | $A\cdot B$ | $A+B$ |
|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 |

For NOT:

| $A$ | $\overline A$ |
|---:|---:|
| 0 | 1 |
| 1 | 0 |

## 3. Boolean algebra as an algebraic structure

A Boolean algebra can be described as a bounded distributive complemented lattice.

It has:
- a least element 0;
- a greatest element 1;
- meet (AND);
- join (OR);
- a complement for every element.

For each $A$:

$$
A\cdot\overline A=0
$$

$$
A+\overline A=1
$$

The operations satisfy the lattice laws, including commutativity, associativity, absorption and distributivity.

## 4. Fundamental Boolean laws

### Identity laws

$$
A+0=A
$$

$$
A\cdot1=A
$$

### Domination laws

$$
A+1=1
$$

$$
A\cdot0=0
$$

### Idempotent laws

$$
A+A=A
$$

$$
A\cdot A=A
$$

### Complement laws

$$
A+\overline A=1
$$

$$
A\cdot\overline A=0
$$

### Involution law

$$
\overline{\overline A}=A
$$

### Commutative laws

$$
A+B=B+A
$$

$$
AB=BA
$$

### Associative laws

$$
(A+B)+C=A+(B+C)
$$

$$
(AB)C=A(BC)
$$

### Distributive laws

$$
A(B+C)=AB+AC
$$

$$
A+BC=(A+B)(A+C)
$$

### Absorption laws

$$
A+AB=A
$$

$$
A(A+B)=A
$$

## 5. De Morgan's laws

De Morgan's laws describe how complements interact with AND and OR:

$$
\boxed{\overline{A+B}=\overline A\cdot\overline B}
$$

$$
\boxed{\overline{AB}=\overline A+\overline B}
$$

In words:
- NOT (A OR B) = (NOT A) AND (NOT B).
- NOT (A AND B) = (NOT A) OR (NOT B).

These are essential for simplifying logical expressions and digital circuits.

## 6. Principle of duality

The **principle of duality** says that a valid Boolean identity remains valid when we interchange:
- OR ($+$) and AND ($\cdot$);
- 0 and 1.

For example:

$$
A+0=A
$$

has the dual:

$$
A\cdot1=A
$$

Similarly:

$$
A+1=1
$$

has the dual:

$$
A\cdot0=0
$$

Duality is a useful way to remember and derive identities.

## 7. Boolean algebra and set theory

Let $U$ be a universal set and let $A,B\subseteq U$.

The correspondence is:

| Boolean algebra | Set theory |
|---|---|
| 0 | Empty set $\varnothing$ |
| 1 | Universal set $U$ |
| AND $A\cdot B$ | Intersection $A\cap B$ |
| OR $A+B$ | Union $A\cup B$ |
| NOT $\overline A$ | Complement $U\setminus A$ |

For example, De Morgan's law becomes:

$$
U\setminus(A\cup B)
=(U\setminus A)\cap(U\setminus B)
$$

Thus set identities and Boolean identities have the same algebraic pattern.

## 8. Boolean algebra and propositional logic

The same correspondence applies to logic:

| Boolean algebra | Logic |
|---|---|
| 0 | False |
| 1 | True |
| AND | Conjunction ($\land$) |
| OR | Disjunction ($\lor$) |
| NOT | Negation ($\neg$) |

For example, the absorption identity:

$$
A\lor(A\land B)=A
$$

is valid in propositional logic as well.

## 9. Simplifying Boolean expressions

Use the laws to reduce expressions.

### Example 1

Simplify:

$$
A+AB
$$

Using absorption:

$$
\boxed{A+AB=A}
$$

### Example 2

Simplify:

$$
A(A+B)
$$

Using absorption:

$$
\boxed{A(A+B)=A}
$$

### Example 3

Simplify:

$$
A\overline A+B
$$

Since $A\overline A=0$:

$$
0+B=\boxed{B}
$$

### Example 4

Simplify:

$$
\overline{A+B}
$$

Using De Morgan's law:

$$
\boxed{\overline A\cdot\overline B}
$$

## 10. Boolean functions

A Boolean function takes one or more Boolean inputs and produces a Boolean output.

For example:

$$
f(A,B)=A\cdot B
$$

is the AND function.

For two variables, there are four possible input combinations. A truth table completely specifies the function.

For $n$ Boolean variables, there are $2^n$ possible input combinations and $2^{2^n}$ distinct Boolean functions.

For two variables, this gives:

$$
2^{2^2}=2^4=16
$$

different Boolean functions.

## 11. Connection to digital logic gates

Boolean operations are implemented using logic gates:
- AND gate implements $AB$.
- OR gate implements $A+B$.
- NOT gate implements $\overline A$.

De Morgan's laws are useful when converting between gate forms. NAND and NOR gates are especially important because each is functionally complete: circuits using only NAND gates, or only NOR gates, can implement any Boolean function.

This topic connects discrete mathematics with digital electronics.

## 12. Common mistakes

1. **Treating Boolean addition as ordinary arithmetic:** $1+1=1$ in Boolean algebra.
2. **Confusing symbols:** Boolean $+$ means OR; multiplication means AND.
3. **Forgetting complements:** $A+\overline A=1$ and $A\overline A=0$.
4. **Applying De Morgan incorrectly:** The operation changes and each variable is complemented.
5. **Mixing up duality and complement:** Duality swaps operations and constants; complement changes each element to its complement.
6. **Assuming an expression is simplified because it looks shorter:** Verify each algebraic transformation using a valid law.

## 13. Quick revision sheet

| Law | OR form | AND form |
|---|---|---|
| Identity | $A+0=A$ | $A\cdot1=A$ |
| Domination | $A+1=1$ | $A\cdot0=0$ |
| Idempotent | $A+A=A$ | $A\cdot A=A$ |
| Complement | $A+\overline A=1$ | $A\overline A=0$ |
| Absorption | $A+AB=A$ | $A(A+B)=A$ |

De Morgan:

$$
\overline{A+B}=\overline A\,\overline B
$$

$$
\overline{AB}=\overline A+\overline B
$$

## 14. Practice questions

1. Define Boolean algebra.
2. What are the three basic Boolean operations?
3. Evaluate $1+1$ in Boolean algebra.
4. State both De Morgan's laws.
5. State the principle of duality.
6. Simplify $A+AB$.
7. Simplify $A(A+B)$.
8. Simplify $A\overline A+B$.
9. How does Boolean algebra correspond to set theory?
10. How many Boolean functions of two variables exist?
11. Which logic gate implements $A\cdot B$?
12. Why are NAND and NOR called functionally complete?

<details>
<summary><strong>Answer check</strong></summary>

1. A bounded distributive complemented lattice, equivalently an algebra with Boolean operations satisfying the Boolean laws.
2. AND, OR and NOT.
3. 1.
4. $\overline{A+B}=\overline A\cdot\overline B$ and $\overline{AB}=\overline A+\overline B$.
5. Swap AND with OR and 0 with 1 in a valid identity to obtain its dual.
6. $A$.
7. $A$.
8. $B$.
9. AND corresponds to intersection, OR to union, NOT to complement, 0 to empty set and 1 to universal set.
10. 16.
11. AND gate.
12. Any Boolean function can be implemented using only NAND gates or only NOR gates.

</details>

## 15. Exam-style questions

**2 marks**
- Define Boolean algebra.
- State De Morgan's laws.
- State the principle of duality.

**3–4 marks**
- Simplify Boolean expressions using algebraic laws.
- Construct truth tables for basic Boolean operations.
- Explain the correspondence between Boolean algebra and set theory.

**5 marks**
- State and explain the fundamental Boolean laws with examples.
- Prove De Morgan's laws using truth tables.
- Explain how Boolean algebra is used in digital logic design.

---

## Before moving on

You should now be able to:
- work with AND, OR and NOT;
- state and apply the Boolean laws;
- use De Morgan's laws and duality;
- connect Boolean algebra with sets, logic and digital circuits;
- simplify basic Boolean expressions.

**Unit II algebraic-structures sequence completed. Next: Unit III — Elementary Combinatorics.**