# Lesson 04 — Rules of Inference

> **Unit:** I — Logic  
> **Course:** CS11004 — Discrete Structure  
> **Level:** Beginner-friendly foundations → exam-ready reasoning

## 1. Why do we need rules of inference?

In logic, we often receive a set of statements called **premises** and must decide what conclusion follows from them.

Example:

1. If it rains, the road becomes wet.
2. It is raining.
3. Therefore, the road becomes wet.

This is a valid argument. We did not guess the conclusion; we used a logical rule.

A **rule of inference** is a valid pattern that allows us to derive a conclusion from one or more premises.

- **Premises:** Statements assumed to be true for the argument.
- **Conclusion:** The statement derived from those premises.
- **Argument:** A collection of premises together with a conclusion.

An argument is **valid** if there is no situation in which all its premises are true and its conclusion is false.

Validity is about the logical structure, not whether the premises happen to be true in real life.

## 2. A quick reminder: implication

Many inference rules use implication.

\[
p\rightarrow q
\]

Read this as “if \(p\), then \(q\).”

Its only false case is when \(p\) is true and \(q\) is false.

| \(p\) | \(q\) | \(p\rightarrow q\) |
|---|---|---|
| T | T | T |
| T | F | F |
| F | T | T |
| F | F | T |

The fact that an implication is true when its antecedent is false is important when understanding inference rules.

## 3. Modus Ponens (law of detachment)

**Form:**

\[
p\rightarrow q
\]
\[
p
\]
\[
\therefore q
\]

Meaning: If \(p\) implies \(q\), and \(p\) is true, then \(q\) must be true.

**Example:**

- If a number is divisible by 4, it is even.
- The number 12 is divisible by 4.
- Therefore, 12 is even.

**Memory cue:** Confirm the condition, then conclude the result.

## 4. Modus Tollens

**Form:**

\[
p\rightarrow q
\]
\[
\neg q
\]
\[
\therefore\neg p
\]

Meaning: If \(p\) would guarantee \(q\), but \(q\) is false, then \(p\) must also be false.

**Example:**

- If a whole number is divisible by 4, it is even.
- The number 15 is not even.
- Therefore, 15 is not divisible by 4.

**Memory cue:** Deny the result, then deny the condition.

## 5. Hypothetical Syllogism

**Form:**

\[
p\rightarrow q
\]
\[
q\rightarrow r
\]
\[
\therefore p\rightarrow r
\]

Meaning: If \(p\) leads to \(q\), and \(q\) leads to \(r\), then \(p\) leads to \(r\).

**Example:**

- If I complete the prerequisite, I can register for the course.
- If I can register for the course, I can attend its classes.
- Therefore, if I complete the prerequisite, I can attend its classes.

This rule is also called a **chain rule** for implications.

## 6. Disjunctive Syllogism

**Form (first alternative is false):**

\[
p\lor q
\]
\[
\neg p
\]
\[
\therefore q
\]

The other version is:

\[
p\lor q
\]
\[
\neg q
\]
\[
\therefore p
\]

Meaning: At least one alternative is true. If one is false, the other must be true.

**Example:**

- The given integer is even or odd.
- It is not even.
- Therefore, it is odd.

Here the domain and the premise that every integer is either even or odd make the reasoning appropriate.

## 7. Addition

**Form:**

\[
p
\]
\[
\therefore p\lor q
\]

If \(p\) is true, then “\(p\) or \(q\)” is true regardless of the truth value of \(q\).

**Example:**

- 8 is even.
- Therefore, 8 is even or 8 is negative.

The second alternative need not be true.

## 8. Simplification

**Form:**

\[
p\land q
\]
\[
\therefore p
\]

We may also conclude \(q\).

If a conjunction is true, both parts must be true.

**Example:**

- 10 is even and 10 is positive.
- Therefore, 10 is even.

## 9. Conjunction

**Form:**

\[
p
\]
\[
q
\]
\[
\therefore p\land q
\]

If both statements have been established, we may combine them with AND.

**Example:**

- 9 is odd.
- 9 is positive.
- Therefore, 9 is odd and positive.

## 10. Resolution

**Form:**

\[
p\lor q
\]
\[
\neg p\lor r
\]
\[
\therefore q\lor r
\]

The complementary pair \(p\) and \(\neg p\) is eliminated, leaving the other alternatives.

**Example:**

- The system uses Linux or Windows.
- The system does not use Linux or it runs the required application.
- Therefore, it uses Windows or runs the required application.

Resolution is especially important in automated reasoning and propositional logic.

## 11. Summary of propositional inference rules

| Rule | Premises | Conclusion |
|---|---|---|
| Modus Ponens | \(p\rightarrow q,\;p\) | \(q\) |
| Modus Tollens | \(p\rightarrow q,\;\neg q\) | \(\neg p\) |
| Hypothetical Syllogism | \(p\rightarrow q,\;q\rightarrow r\) | \(p\rightarrow r\) |
| Disjunctive Syllogism | \(p\lor q,\;\neg p\) | \(q\) |
| Addition | \(p\) | \(p\lor q\) |
| Simplification | \(p\land q\) | \(p\) |
| Conjunction | \(p,\;q\) | \(p\land q\) |
| Resolution | \(p\lor q,\;\neg p\lor r\) | \(q\lor r\) |

## 12. Rules involving biconditional

A biconditional means both implications hold:

\[
p\leftrightarrow q
\equiv
(p\rightarrow q)\land(q\rightarrow p)
\]

Therefore, from \(p\leftrightarrow q\) and \(p\), we may conclude \(q\). Similarly, from \(p\leftrightarrow q\) and \(q\), we may conclude \(p\).

The two directions must not be confused with a one-way implication.

## 13. Rules of inference for quantified statements

Predicate logic has additional rules that let us reason about quantified statements.

### 13.1 Universal Instantiation (UI)

**Form:**

\[
\forall x\,P(x)
\]
\[
\therefore P(c)
\]

If a property holds for every object in the domain, it holds for any particular object \(c\) in that domain.

**Example:**

- Every integer is equal to itself.
- 12 is an integer.
- Therefore, \(12=12\).

The chosen object must belong to the stated domain.

### 13.2 Universal Generalization (UG)

**Idea:** If we prove \(P(c)\) for an arbitrary object \(c\), without using any special property of that object, we may conclude that \(P(x)\) holds for every object in the domain.

\[
P(c)\text{ for an arbitrary }c
\]
\[
\therefore\forall x\,P(x)
\]

**Important condition:** The object must genuinely be arbitrary. We cannot prove a statement for one specially selected number and then claim it holds for all numbers.

For example, checking \(2^2\geq 0\) does not prove \(x^2\geq 0\) for every real \(x\). A general proof is required.

### 13.3 Existential Instantiation (EI)

**Idea:** If at least one object satisfies a predicate, we may introduce a new symbol \(c\) to stand for one such object.

\[
\exists x\,P(x)
\]
\[
\therefore P(c)
\]

Here \(c\) is a **new name** for a witness whose existence is guaranteed. It must not be treated as an arbitrary object or reused as though it were a known, previously specified value.

**Example:**

- There exists an integer divisible by 5.
- Let \(c\) denote one such integer.
- Then \(c\) is divisible by 5.

We do not know which integer \(c\) is unless further information is given.

### 13.4 Existential Generalization (EG)

**Form:**

\[
P(c)
\]
\[
\therefore\exists x\,P(x)
\]

If a particular object satisfies a property, then at least one object satisfies it.

**Example:**

- \(6\) is an integer and \(6>0\).
- Therefore, there exists a positive integer.

### 13.5 Quantifier rule summary

| Rule | Starting point | What it allows |
|---|---|---|
| UI | \(\forall x\,P(x)\) | Substitute a particular domain object |
| UG | Proof for arbitrary \(c\) | Conclude \(\forall x\,P(x)\) |
| EI | \(\exists x\,P(x)\) | Introduce a fresh witness name |
| EG | \(P(c)\) for a particular object | Conclude \(\exists x\,P(x)\) |

## 14. Building a proof using inference rules

A proof can be written as a sequence of lines. Each new line must be a premise or follow from earlier lines by a valid rule.

### Worked example 1

**Premises:**

1. \(p\rightarrow q\)
2. \(q\rightarrow r\)
3. \(p\)

**Prove:** \(r\)

| Step | Statement | Reason |
|---|---|---|
| 1 | \(p\rightarrow q\) | Premise |
| 2 | \(q\rightarrow r\) | Premise |
| 3 | \(p\) | Premise |
| 4 | \(q\) | 1, 3 — Modus Ponens |
| 5 | \(r\) | 2, 4 — Modus Ponens |

The conclusion follows in two valid steps.

### Worked example 2

**Premises:**

1. \(p\lor q\)
2. \(p\rightarrow r\)
3. \(\neg r\)

**Prove:** \(q\)

| Step | Statement | Reason |
|---|---|---|
| 1 | \(p\lor q\) | Premise |
| 2 | \(p\rightarrow r\) | Premise |
| 3 | \(\neg r\) | Premise |
| 4 | \(\neg p\) | 2, 3 — Modus Tollens |
| 5 | \(q\) | 1, 4 — Disjunctive Syllogism |

### Worked example 3 — Quantifier reasoning

**Premises:**

1. Every student who submits the assignment gets feedback.
2. Riya is a student.
3. Riya submits the assignment.

Let:

- \(S(x)\): \(x\) is a student.
- \(A(x)\): \(x\) submits the assignment.
- \(F(x)\): \(x\) gets feedback.

Premises:

\[
\forall x\,((S(x)\land A(x))\rightarrow F(x))
\]

\[
S(Riya),\quad A(Riya)
\]

From universal instantiation:

\[
(S(Riya)\land A(Riya))\rightarrow F(Riya)
\]

From conjunction:

\[
S(Riya)\land A(Riya)
\]

By modus ponens:

\[
F(Riya)
\]

Therefore, Riya gets feedback.

## 15. Invalid reasoning patterns

A convincing-looking argument can still be invalid. Learn to identify these two common errors.

### 15.1 Affirming the consequent

Incorrect form:

\[
p\rightarrow q
\]
\[
q
\]
\[
\therefore p
\]

This is invalid. \(q\) may be true for a reason other than \(p\).

Example:

- If a number is divisible by 4, it is even.
- 10 is even.
- Therefore, 10 is divisible by 4.

The conclusion is false, so the argument is invalid.

### 15.2 Denying the antecedent

Incorrect form:

\[
p\rightarrow q
\]
\[
\neg p
\]
\[
\therefore\neg q
\]

This is invalid. Even if \(p\) is false, \(q\) may still be true.

Example:

- If a number is divisible by 4, it is even.
- 6 is not divisible by 4.
- Therefore, 6 is not even.

The conclusion is false: 6 is even.

### Quick comparison

| Valid rule | Invalid look-alike |
|---|---|
| Modus Ponens: \(p\rightarrow q,\;p\therefore q\) | Affirming consequent: \(p\rightarrow q,\;q\therefore p\) |
| Modus Tollens: \(p\rightarrow q,\;\neg q\therefore\neg p\) | Denying antecedent: \(p\rightarrow q,\;\neg p\therefore\neg q\) |

## 16. How to solve inference questions in exams

1. **List the premises.** Number them so that each can be referenced.
2. **Identify the target.** Write the exact conclusion to be proved.
3. **Look for direct patterns.** Search for \(p\rightarrow q\) with \(p\), or \(p\lor q\) with \(\neg p\).
4. **Work backward if stuck.** Ask what would be sufficient to establish the target.
5. **Write one justified step per line.** Mention the rule and the premise line numbers.
6. **Check validity.** Never use an invalid pattern just because the conclusion seems plausible.

For predicate-logic questions, state the domain and use universal instantiation or existential instantiation carefully.

## 17. Practice set

Try the questions before opening the answer check.

### A. Name the rule

1. \(p\rightarrow q,\;p\therefore q\)
2. \(p\rightarrow q,\;\neg q\therefore\neg p\)
3. \(p\lor q,\;\neg p\therefore q\)
4. \(p\land q\therefore q\)
5. \(p,\;q\therefore p\land q\)
6. \(p\rightarrow q,\;q\rightarrow r\therefore p\rightarrow r\)

### B. Valid or invalid?

7. \(p\rightarrow q,\;q\therefore p\)
8. \(p\rightarrow q,\;\neg p\therefore\neg q\)
9. \(p\lor q,\;\neg q\therefore p\)
10. \(p\rightarrow q,\;\neg q\therefore\neg p\)

### C. Derive the conclusion

11. Premises: \(p\rightarrow q,\;q\rightarrow r,\;p\). Prove \(r\).
12. Premises: \(p\lor q,\;p\rightarrow r,\;\neg r\). Prove \(q\).
13. Premises: \(p\land q,\;q\rightarrow r\). Prove \(r\).
14. Premises: \(p\rightarrow q,\;r\rightarrow s,\;p\lor r\). Prove \(q\lor s\).

### D. Quantifier inference

15. From \(\forall x\,P(x)\), what can be concluded about a particular domain object \(a\)?
16. From \(P(5)\), what existential statement can be concluded if 5 belongs to the domain?
17. What is the key restriction on universal generalization?
18. Why must existential instantiation use a fresh witness name?

## 18. Answer check

<details>
<summary>Click to reveal answers</summary>

**A. Name the rule**

1. Modus Ponens.
2. Modus Tollens.
3. Disjunctive Syllogism.
4. Simplification.
5. Conjunction.
6. Hypothetical Syllogism.

**B. Valid or invalid?**

7. Invalid — affirming the consequent.
8. Invalid — denying the antecedent.
9. Valid — Disjunctive Syllogism.
10. Valid — Modus Tollens.

**C. Derivations**

11. From \(p\rightarrow q\) and \(p\), infer \(q\) by Modus Ponens. From \(q\rightarrow r\) and \(q\), infer \(r\) by Modus Ponens.

12. From \(p\rightarrow r\) and \(\neg r\), infer \(\neg p\) by Modus Tollens. From \(p\lor q\) and \(\neg p\), infer \(q\) by Disjunctive Syllogism.

13. From \(p\land q\), infer \(q\) by Simplification. From \(q\rightarrow r\) and \(q\), infer \(r\) by Modus Ponens.

14. From \(p\rightarrow q\) and \(r\rightarrow s\), with \(p\lor r\), use cases:
- If \(p\) holds, \(q\) follows.
- If \(r\) holds, \(s\) follows.
Thus \(q\lor s\). This can also be derived using resolution after converting the implications to disjunctions.

**D. Quantifier inference**

15. \(P(a)\), by Universal Instantiation.
16. \(\exists x\,P(x)\), by Existential Generalization.
17. The object used must be arbitrary; the proof cannot rely on a special property of the chosen object.
18. The witness is only known to exist, not known to be a previously specified object. A fresh name prevents accidentally assuming extra information about it.

</details>

## 19. Quick revision sheet

- **Modus Ponens:** If \(p\rightarrow q\) and \(p\), conclude \(q\).
- **Modus Tollens:** If \(p\rightarrow q\) and \(\neg q\), conclude \(\neg p\).
- **Hypothetical Syllogism:** Chain implications.
- **Disjunctive Syllogism:** Eliminate a false alternative.
- **Addition:** From \(p\), conclude \(p\lor q\).
- **Simplification:** From \(p\land q\), conclude either part.
- **Conjunction:** Combine two established statements.
- **Resolution:** Eliminate a complementary pair across two disjunctions.
- **UI:** Apply a universal statement to a particular domain object.
- **UG:** Generalize only after proving the claim for an arbitrary object.
- **EI:** Introduce a fresh name for an existential witness.
- **EG:** Generalize from a particular verified example to existence.

**Most important warning:** Never confuse Modus Ponens with affirming the consequent, or Modus Tollens with denying the antecedent.

## 20. What comes next?

**Lesson 05 — Introduction to Proofs and Proof Methods**

We will learn direct proofs, proof by contrapositive, proof by contradiction, proof by cases, counterexamples, and how to structure a mathematical proof.

---

*Learning checkpoint: You should now be able to identify an inference rule, construct a line-by-line derivation, and explain why common invalid arguments fail.*
