# 02 — Logical Equivalences and Laws of Logic

**Course:** CS11004 — Discrete Structure  
**Unit:** I — Logic  
**Prerequisite:** Lesson 01 — Propositions and Logical Connectives

## Learning goals

After this lesson, you should be able to:
- explain when two propositions are logically equivalent;
- verify equivalence using truth tables;
- use the standard laws of logic to simplify expressions;
- apply De Morgan's laws correctly;
- prove an equivalence through a sequence of valid transformations.

## 1. Why do we need logical equivalence?

Consider these two statements:

- "It is not true that both p and q are true."
- "At least one of p or q is false."

They sound different, but they always have the same truth value. In symbols:

$$\neg(p \land q) \equiv (\neg p \lor \neg q)$$

This is useful in mathematics and computer science because a complicated logical condition can often be rewritten in a simpler, equivalent form.

Applications include:
- simplifying conditions in programs;
- designing and simplifying digital circuits;
- checking whether two specifications mean the same thing;
- transforming statements while proving theorems.

## 2. What does logically equivalent mean?

Two compound propositions P and Q are **logically equivalent** if they have the same truth value for every possible assignment of their variables.

The symbol is:

$$P \equiv Q$$

To establish equivalence, you can:
1. construct truth tables and compare their final columns; or
2. transform one expression into the other using established logical laws.

**Important distinction:**
- $(P \equiv Q)$ says the two expressions are logically equivalent.
- $(P \leftrightarrow Q)$ is a compound proposition (the biconditional) that is true when P and Q have the same truth value.

The biconditional $(P \leftrightarrow Q)$ is a tautology exactly when P and Q are logically equivalent.

## 3. Standard laws of logic

In the tables below, p, q and r represent arbitrary propositions.

### 3.1 Identity laws

$$p \land T \equiv p$$

$$p \lor F \equiv p$$

AND with true and OR with false leave the proposition unchanged.

### 3.2 Domination laws

$$p \lor T \equiv T$$

$$p \land F \equiv F$$

OR with true is always true; AND with false is always false.

### 3.3 Idempotent laws

$$p \lor p \equiv p$$

$$p \land p \equiv p$$

Repeating the same condition does not change its value.

### 3.4 Double-negation law

$$\neg(\neg p) \equiv p$$

Two negations cancel each other.

### 3.5 Complement laws

$$p \lor \neg p \equiv T$$

$$p \land \neg p \equiv F$$

A proposition OR its negation is always true; a proposition AND its negation is always false.

### 3.6 Commutative laws

$$p \lor q \equiv q \lor p$$

$$p \land q \equiv q \land p$$

The order of the operands does not matter for AND and OR.

### 3.7 Associative laws

$$ (p \lor q) \lor r \equiv p \lor (q \lor r) $$

$$ (p \land q) \land r \equiv p \land (q \land r) $$

The grouping does not matter when the same associative connective is used throughout.

### 3.8 Distributive laws

$$p \land (q \lor r) \equiv (p \land q) \lor (p \land r)$$

$$p \lor (q \land r) \equiv (p \lor q) \land (p \lor r)$$

Notice that both AND and OR distribute over the other connective.

### 3.9 De Morgan's laws

These are among the most important laws in this unit:

$$\neg(p \land q) \equiv \neg p \lor \neg q$$

$$\neg(p \lor q) \equiv \neg p \land \neg q$$

In words:
- Negation of AND becomes OR of the negations.
- Negation of OR becomes AND of the negations.

**Memory hint:** When the negation moves inside the brackets, AND and OR switch places, and each proposition is negated.

### 3.10 Absorption laws

$$p \lor (p \land q) \equiv p$$

$$p \land (p \lor q) \equiv p$$

The larger expression is absorbed by p because p already determines the result.

### 3.11 Negation of constants

$$\neg T \equiv F$$

$$\neg F \equiv T$$

## 4. Two particularly useful implication laws

Implications can be rewritten using only NOT, OR and AND.

### 4.1 Implication law

$$p \to q \equiv \neg p \lor q$$

Why? Both expressions are false only when p = T and q = F.

### 4.2 Contrapositive law

$$p \to q \equiv \neg q \to \neg p$$

An implication and its contrapositive are logically equivalent.

Do not confuse the contrapositive with the converse:
- Original: p → q
- Converse: q → p
- Contrapositive: ¬q → ¬p

The converse is **not** generally equivalent to the original implication.

### 4.3 Biconditional law

$$p \leftrightarrow q \equiv (p \to q) \land (q \to p)$$

It can also be written as:

$$p \leftrightarrow q \equiv (p \land q) \lor (\neg p \land \neg q)$$

Both propositions must agree in truth value.

## 5. Verify an equivalence using a truth table

Show that:

$$\neg(p \land q) \equiv \neg p \lor \neg q$$

| p | q | p ∧ q | ¬(p ∧ q) | ¬p | ¬q | ¬p ∨ ¬q |
|---|---|---|---|---|---|---|
| T | T | T | F | F | F | F |
| T | F | F | T | F | T | T |
| F | T | F | T | T | F | T |
| F | F | F | T | T | T | T |

The columns for ¬(p ∧ q) and ¬p ∨ ¬q are identical. Therefore:

$$\neg(p \land q) \equiv \neg p \lor \neg q$$

**Method:** For two variables, there are (2^2 = 4) possible rows. For n variables, there are (2^n) rows.

## 6. Simplifying expressions using laws

When simplifying, write the law used at each step. This makes your solution easy to check and earns method marks in examinations.

### Example 1 — Apply De Morgan's law

Simplify:

$$\neg(p \lor q)$$

Using De Morgan's law:

$$\boxed{\neg p \land \neg q}$$

### Example 2 — Remove implication

Rewrite:

$$p \to (q \land r)$$

Using $a \to b \equiv \neg a \lor b$:

$$\neg p \lor (q \land r)$$

Using distributive law:

$$\boxed{(\neg p \lor q) \land (\neg p \lor r)}$$

### Example 3 — Simplify using absorption

Simplify:

$$p \lor (p \land q)$$

By the absorption law:

$$\boxed{p}$$

### Example 4 — A multi-step simplification

Simplify:

$$\neg(\neg p \land q) \lor q$$

Step 1 — Apply De Morgan's law:

$$\equiv (\neg\neg p \lor \neg q) \lor q$$

Step 2 — Apply double negation:

$$\equiv (p \lor \neg q) \lor q$$

Step 3 — Apply associative and commutative laws:

$$\equiv p \lor (\neg q \lor q)$$

Step 4 — Apply complement law:

$$\equiv p \lor T$$

Step 5 — Apply domination law:

$$\boxed{T}$$

The original expression is a tautology.

## 7. Converse, inverse and contrapositive

For the implication p → q:

| Form | Symbol |
|---|---|
| Original | p → q |
| Converse | q → p |
| Inverse | ¬p → ¬q |
| Contrapositive | ¬q → ¬p |

The key relationships are:

$$p \to q \equiv \neg q \to \neg p$$

$$q \to p \equiv \neg p \to \neg q$$

Thus:
- Original and contrapositive are equivalent.
- Converse and inverse are equivalent.
- Original and converse are not necessarily equivalent.

### Example

Original: "If an integer is divisible by 4, then it is even."

- Converse: If an integer is even, then it is divisible by 4. (False in general; for example, 6.)
- Inverse: If an integer is not divisible by 4, then it is not even. (False in general; for example, 6.)
- Contrapositive: If an integer is not even, then it is not divisible by 4. (True.)

This example shows why the converse must not be assumed automatically.

## 8. Translating negated English statements

De Morgan's laws are especially useful for negating compound sentences.

Let:
- p: "The student has a laptop."
- q: "The student has internet access."

Original: "The student has a laptop and internet access."

$$p \land q$$

Negation:

$$\neg(p \land q) \equiv \neg p \lor \neg q$$

In English: "The student does not have a laptop, or does not have internet access (or both)."

Original: "The student has a laptop or internet access."

$$p \lor q$$

Negation:

$$\neg(p \lor q) \equiv \neg p \land \neg q$$

In English: "The student has neither a laptop nor internet access."

## 9. Common mistakes

1. **Forgetting to negate each term in De Morgan's law.** Both p and q must be negated.
2. **Forgetting to switch AND and OR.** The connective changes when negation moves inside.
3. **Treating converse as contrapositive.** They are different statements.
4. **Using a law without showing the transformation.** State the law beside each step in written solutions.
5. **Claiming equivalence from a few examples.** A truth-table proof must cover every possible assignment.
6. **Confusing equivalence with implication.** P → Q being true for one assignment does not establish P ≡ Q.

## 10. Practice questions

Try these without looking at the answer check.

### A. State the law

1. $(p \land T \equiv p)$
2. $(p \lor \neg p \equiv T)$
3. $(\neg(p \lor q) \equiv \neg p \land \neg q)$
4. $(p \lor (p \land q) \equiv p)$
5. $(p \to q \equiv \neg p \lor q)$

### B. Rewrite using logical laws

1. $(\neg(p \land q))$
2. $(\neg(p \lor q))$
3. $(p \to (q \lor r))$
4. $(\neg(p \to q))$
5. $(p \leftrightarrow q)$

### C. Simplify

1. $(p \land (p \lor q))$
2. $(p \lor (p \land q))$
3. $(\neg(\neg p))$
4. $\neg(p \lor F)$
5. $\neg(p \land F)$

### D. Reasoning

1. Write the converse and contrapositive of: "If a number is divisible by 6, then it is divisible by 3."
2. Are an implication and its contrapositive logically equivalent?
3. Are an implication and its converse logically equivalent in general?
4. Use a truth table to verify $(p \to q \equiv \neg p \lor q)$.

### Answer check

**A**
1. Identity law
2. Complement law
3. De Morgan's law
4. Absorption law
5. Implication law

**B**
1. $(\neg p \lor \neg q)$
2. $(\neg p \land \neg q)$
3. $(\neg p \lor q \lor r)$
4. $(p \land \neg q)$
5. $((p \land q) \lor (\neg p \land \neg q))$

**C**
1. p
2. p
3. p
4. ¬p
5. T

**D**
1. Converse: If a number is divisible by 3, then it is divisible by 6. Contrapositive: If a number is not divisible by 3, then it is not divisible by 6.
2. Yes.
3. No, not in general.
4. Both columns are F only for p = T, q = F, and T for the other three rows.

## 11. Quick revision sheet

| Law | Equivalence |
|---|---|
| Identity | $(p \land T \equiv p; p \lor F \equiv p)$ |
| Domination | $(p \lor T \equiv T; p \land F \equiv F)$ |
| Idempotent | $(p \lor p \equiv p; p \land p \equiv p)$ |
| Double negation | $(\neg\neg p \equiv p)$ |
| Complement | $(p \lor \neg p \equiv T; p \land \neg p \equiv F)$ |
| De Morgan | $(\neg(p \land q) \equiv \neg p \lor \neg q)$ |
| De Morgan | $(\neg(p \lor q) \equiv \neg p \land \neg q)$ |
| Implication | $(p \to q \equiv \neg p \lor q)$ |
| Contrapositive | $(p \to q \equiv \neg q \to \neg p)$ |
| Absorption | $(p \lor (p \land q) \equiv p)$ |

**Exam approach:** If asked to prove two expressions equivalent, either construct a complete truth table or transform one expression step by step, naming the law used.

## 12. Next topic

**Topic 03 — Predicates and Quantifiers:** extend propositional logic to statements involving variables, and learn the universal and existential quantifiers.
