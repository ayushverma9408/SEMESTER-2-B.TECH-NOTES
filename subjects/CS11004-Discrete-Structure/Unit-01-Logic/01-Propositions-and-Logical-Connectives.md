# 01 — Propositions and Logical Connectives

**Course:** CS11004 — Discrete Structure  
**Unit:** I — Logic  
**Level:** Beginner foundation

## Learning goals

By the end of this lesson, you should be able to:
- identify propositions and distinguish them from questions, commands and open sentences;
- represent statements using logical symbols;
- evaluate compound propositions using truth tables;
- distinguish tautologies, contradictions and contingencies.

## 1. Why logic?

Discrete mathematics studies objects and statements that can be handled in a precise, step-by-step way. Logic is used in program conditions, digital circuits, database queries, algorithm correctness and mathematical proofs.

For example, a program may allow an action only when two conditions are satisfied. The logical AND connective captures that requirement.

## 2. What is a proposition?

A **proposition** is a declarative statement that has exactly one truth value: True (T) or False (F).

| Statement | Proposition? | Reason |
|---|---|---|
| 2 + 3 = 5 | Yes | It is true. |
| 7 is an even number. | Yes | It is false, but has a definite truth value. |
| Guwahati is in Assam. | Yes | It has a definite truth value. |
| Close the door. | No | It is a command. |
| What is your name? | No | It is a question. |
| x + 2 = 7 | Not by itself | Its truth depends on x. |

**Remember:** A proposition need not be true. It only needs a definite truth value.

An expression such as x + 2 = 7 is an **open sentence**. It becomes true or false after assigning a value to x. For example, it is true for x = 5 and false for x = 3.

## 3. Simple and compound propositions

A **simple (atomic) proposition** expresses one basic claim.

Let:
- p: "The server is running."
- q: "The network is connected."

A **compound proposition** is formed by combining propositions using logical connectives. For example, "The server is running and the network is connected" is p ∧ q.

## 4. Five important logical connectives

### 4.1 Negation — NOT

The negation of p is written ¬p and read "not p". It reverses the truth value.

| p | ¬p |
|---|---|
| T | F |
| F | T |

### 4.2 Conjunction — AND

The conjunction p ∧ q is true only when **both** p and q are true.

| p | q | p ∧ q |
|---|---|---|
| T | T | T |
| T | F | F |
| F | T | F |
| F | F | F |

### 4.3 Disjunction — OR

The disjunction p ∨ q is true when **at least one** of p and q is true. In mathematics, OR normally means inclusive OR, so it is also true when both are true.

| p | q | p ∨ q |
|---|---|---|
| T | T | T |
| T | F | T |
| F | T | T |
| F | F | F |

Do not confuse inclusive OR with exclusive OR. Exclusive OR is true only when exactly one input is true.

### 4.4 Implication — IF...THEN

The implication p → q is read "if p, then q".
- p is the **antecedent** (condition).
- q is the **consequent** (conclusion).

| p | q | p → q |
|---|---|---|
| T | T | T |
| T | F | F |
| F | T | T |
| F | F | T |

The only false case is **T → F**.

Think of an implication as a promise: whenever p happens, q must follow. The promise is broken only when p is true but q is false.

Example:
- p: "An integer is divisible by 4."
- q: "The integer is even."

The implication p → q is true.

**Common confusion:** In classical logic, if p is false, p → q is true regardless of q. This is called *vacuous truth*.

### 4.5 Biconditional — IF AND ONLY IF

The biconditional p ↔ q is read "p if and only if q". It is true when p and q have the same truth value.

| p | q | p ↔ q |
|---|---|---|
| T | T | T |
| T | F | F |
| F | T | F |
| F | F | T |

It is equivalent to both implications holding:

$$p \leftrightarrow q \equiv (p \to q) \land (q \to p)$$

## 5. Complete comparison table

| p | q | ¬p | p ∧ q | p ∨ q | p → q | p ↔ q |
|---|---|---|---|---|---|---|
| T | T | F | T | T | T | T |
| T | F | F | F | T | F | F |
| F | T | T | F | T | T | F |
| F | F | T | F | F | T | T |

Learn this table carefully. It is the foundation for evaluating longer logical expressions.

## 6. Translating English statements into symbols

Let p = "I study" and q = "I pass the examination".

| English statement | Symbol |
|---|---|
| I study and I pass. | p ∧ q |
| I study or I pass. | p ∨ q |
| I do not study. | ¬p |
| If I study, then I pass. | p → q |
| I pass only if I study. | q → p |
| I study if and only if I pass. | p ↔ q |

### "If" versus "only if"

- "p **if** q" means q → p.
- "p **only if** q" means p → q.
- "p if and only if q" means p ↔ q.

Example: "You can enter only if you have a pass."

Let E = "You can enter" and P = "You have a pass".

The correct translation is E → P. Having a pass is necessary according to the sentence, but the sentence does not promise that every pass-holder can enter.

## 7. Order of operations

Unless brackets specify otherwise, use this conventional precedence:

1. Negation (¬)
2. Conjunction (∧)
3. Disjunction (∨)
4. Implication (→)
5. Biconditional (↔)

For example:

$$\neg p \lor q \land r$$

means:

$$\neg p \lor (q \land r)$$

Use brackets whenever an expression may be ambiguous.

## 8. Tautology, contradiction and contingency

A compound proposition is one of the following:

- **Tautology:** always true for every assignment of truth values.
- **Contradiction:** always false for every assignment.
- **Contingency:** true for some assignments and false for others.

### Tautology

$$p \lor \neg p$$

| p | ¬p | p ∨ ¬p |
|---|---|---|
| T | F | T |
| F | T | T |

The final column contains only T, so this is a tautology.

### Contradiction

$$p \land \neg p$$

| p | ¬p | p ∧ ¬p |
|---|---|---|
| T | F | F |
| F | T | F |

The final column contains only F, so this is a contradiction.

### Contingency

p ∧ q is true when both p and q are true, and false otherwise. Its final column contains both T and F, so it is a contingency.

## 9. Worked examples

### Example 1 — Evaluate an expression

Given p = T and q = F, evaluate:

$$\neg p \lor q$$

Step 1: Since p = T, ¬p = F.  
Step 2: Substitute q = F.

$$F \lor F = F$$

**Answer: False.**

### Example 2 — Evaluate an implication

Given p = F and q = T, evaluate p → q.

From the implication table, F → T is T.

**Answer: True.** An implication is false only when its antecedent is true and its consequent is false.

### Example 3 — Construct a truth table

Construct the truth table for:

$$(p \lor q) \land \neg p$$

Calculate p ∨ q first, then ¬p, and finally their conjunction.

| p | q | p ∨ q | ¬p | (p ∨ q) ∧ ¬p |
|---|---|---|---|---|
| T | T | T | F | F |
| T | F | T | F | F |
| F | T | T | T | T |
| F | F | F | T | F |

The expression is true only when p is false and q is true.

## 10. Common mistakes

1. Calling a false statement a non-proposition. False statements can be propositions.
2. Treating inclusive OR as "exactly one". Both inputs may be true.
3. Reversing an implication while translating "only if".
4. Assuming p → q is false whenever p is false.
5. Skipping intermediate columns in a truth table.
6. Ignoring brackets and operator precedence.

## 11. Practice questions

Try these before checking the answer key.

### A. Concept checks

1. Is "11 is a prime number" a proposition? State its truth value.
2. Is "Please submit the assignment" a proposition? Why?
3. What is the difference between inclusive OR and exclusive OR?
4. When is p → q false?
5. What is a tautology?

### B. Symbolisation

Let p = "The student attends class" and q = "The student completes the assignment".

1. The student attends class and completes the assignment.
2. The student does not attend class.
3. If the student attends class, the student completes the assignment.
4. The student completes the assignment only if the student attends class.
5. The student attends class if and only if the student completes the assignment.

### C. Truth-table practice

Construct truth tables for:

1. ¬p ∧ q
2. p → ¬q
3. (p ∧ q) → p
4. (p ∨ q) ∧ ¬q

Classify each expression as a tautology, contradiction or contingency.

### Answer check

**A**
1. Yes; true.
2. No; it is a command/request.
3. Inclusive OR permits both inputs to be true; exclusive OR requires exactly one true.
4. Only when p = T and q = F.
5. A compound proposition that is true for every truth-value assignment.

**B**
1. p ∧ q
2. ¬p
3. p → q
4. q → p
5. p ↔ q

**C — classification**
1. Contingency
2. Contingency
3. Tautology
4. Contingency

A tautology has only T in its final column; a contradiction has only F; a contingency has both.

## 12. Quick revision sheet

| Connective | Symbol | When is it true? |
|---|---|---|
| NOT | ¬p | When p is false |
| AND | p ∧ q | Both are true |
| OR | p ∨ q | At least one is true |
| Implication | p → q | False only for T → F |
| Biconditional | p ↔ q | Both have the same truth value |

**Must remember**
- A proposition is a declarative statement with a definite truth value.
- A compound proposition is built using logical connectives.
- "p only if q" translates to p → q.
- "p if q" translates to q → p.
- A truth table evaluates an expression for every possible truth-value assignment.

## 13. Next topic

**Topic 02 — Logical Equivalences and Laws of Logic:** simplify expressions, prove equivalence, and use laws such as De Morgan's laws.
