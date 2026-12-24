# Lesson 34 — Boolean Algebra and De Morgan's Theorems

## 1. Boolean algebra

Boolean algebra is the mathematics of digital logic. A variable can take only 0 or 1.

Notation:
- OR: $A+B$.
- AND: $AB$ or $A\cdot B$.
- NOT: $\overline A$.

The plus sign means logical OR, not ordinary arithmetic addition.

## 2. Fundamental identities

| Law | Identity |
|---|---|
| Identity | $A+0=A$; $A\cdot1=A$ |
| Null / domination | $A+1=1$; $A\cdot0=0$ |
| Idempotent | $A+A=A$; $AA=A$ |
| Complement | $A+\overline A=1$; $A\overline A=0$ |
| Involution | $\overline{\overline A}=A$ |
| Commutative | $A+B=B+A$; $AB=BA$ |
| Associative | $(A+B)+C=A+(B+C)$; $(AB)C=A(BC)$ |
| Distributive | $A(B+C)=AB+AC$; $A+BC=(A+B)(A+C)$ |
| Absorption | $A+AB=A$; $A(A+B)=A$ |

## 3. De Morgan's theorems

The first theorem says the complement of an OR is the AND of the complements:

$$\boxed{\overline{A+B}=\overline A\cdot\overline B}$$

The second theorem says the complement of an AND is the OR of the complements:

$$\boxed{\overline{AB}=\overline A+\overline B}$$

For more than two variables, complement every variable and interchange AND and OR.

## 4. Worked simplifications

### Example 1

Simplify:

$$Y=A+AB$$

Take $A$ common:

$$Y=A(1+B)$$

Since $1+B=1$:

$$\boxed{Y=A}$$

### Example 2

Simplify:

$$Y=AB+A\overline B$$

Take $A$ common:

$$Y=A(B+\overline B)$$

Using complement law:

$$Y=A(1)=\boxed A$$

### Example 3 — Apply De Morgan

Express the complement of $A+BC$:

$$\overline{A+BC}=\overline A\cdot\overline{BC}$$

Apply the second theorem to the product:

$$\boxed{\overline{A+BC}=\overline A(\overline B+\overline C)}$$

## 5. Duality principle

The dual of a Boolean identity is obtained by interchanging:
- OR (+) with AND (·).
- 0 with 1.

For example, the dual of $A+0=A$ is $A\cdot1=A$.

## 6. SOP and POS forms

- **Sum of Products (SOP):** OR of product terms, e.g. $AB+\overline AC$.
- **Product of Sums (POS):** AND of sum terms, e.g. $(A+B)(\overline A+C)$.

These forms are useful when implementing Boolean functions with logic gates and when simplifying expressions using K-maps.

## 7. Practice questions

1. Simplify $A+0$. **Answer:** $A$.
2. Simplify $A\cdot1$. **Answer:** $A$.
3. Simplify $A+AB$. **Answer:** $A$.
4. Simplify $A(A+B)$. **Answer:** $A$.
5. State De Morgan's first theorem. **Answer:** $\overline{A+B}=\overline A\overline B$.
6. State De Morgan's second theorem. **Answer:** $\overline{AB}=\overline A+\overline B$.
7. Find the dual of $A+0=A$. **Answer:** $A\cdot1=A$.

**Quick revision:** Learn identity, complement, absorption and distributive laws; De Morgan complements each variable and swaps AND with OR.