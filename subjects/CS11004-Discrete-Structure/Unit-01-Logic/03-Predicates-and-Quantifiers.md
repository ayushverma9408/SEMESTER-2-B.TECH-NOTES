# Lesson 03 — Predicates and Quantifiers

> **Unit:** I — Logic  
> **Course:** CS11004 — Discrete Structure  
> **Level:** Beginner-friendly foundations → exam-ready understanding

## 1. Why do we need predicates?

A proposition is a sentence that is either true or false. For example:

- “7 is prime.” — true.
- “10 is odd.” — false.

But consider:

- “\(x\) is prime.”
- “\(x > 5\).”
- “\(x\) is a student of NIT Silchar.”

Are these true or false? We cannot decide until we know the value of \(x\). Such expressions are called **predicates**.

Predicates let us describe properties of objects and make statements about all objects or at least one object in a collection.

## 2. Predicate: the basic idea

A **predicate** is an expression containing one or more variables that becomes a proposition when values are assigned to those variables.

We write a predicate as \(P(x)\), \(Q(x,y)\), and so on.

Example:

Let \(P(x)\) be “\(x\) is even.”

- \(P(4)\): “4 is even.” — true.
- \(P(7)\): “7 is even.” — false.

So \(P(x)\) is a predicate, while \(P(4)\) and \(P(7)\) are propositions.

### Predicate vs proposition

| Predicate | Proposition |
|---|---|
| Contains at least one free variable. | Has a definite truth value. |
| Example: \(x+2=5\). | Example: \(3+2=5\). |
| Truth depends on the variable's value. | True or false as written. |

**Remember:** A predicate is not automatically true or false until its free variables are assigned values or quantified.

## 3. Domain of discourse

The **domain of discourse** (or universe of discourse) is the collection of values that a variable is allowed to represent.

For example, consider \(P(x): x^2=4\).

- If the domain is the integers, the solutions are \(x=2\) and \(x=-2\).
- If the domain is the natural numbers, the only solution is \(x=2\).
- If the domain is the real numbers, the solutions are still \(2\) and \(-2\).

The domain matters because it determines which objects we are talking about.

Always identify the domain before interpreting a quantified statement.

## 4. Free and bound variables

A variable is **free** if it is not controlled by a quantifier. A variable is **bound** if it is within the scope of a quantifier that applies to it.

Example:

\[
\forall x\,(x+y=0)
\]

- \(x\) is bound by \(\forall x\).
- \(y\) is free.

The expression still depends on \(y\), so it is not a complete proposition until \(y\) is assigned a value or quantified.

Compare:

\[
\forall x\,\exists y\,(x+y=0)
\]

Both \(x\) and \(y\) are bound. Given a specified domain, this is a proposition.

## 5. Universal quantifier — “for every”

The symbol \(\forall\) means **for all**, **for every**, or **for each**.

\[
\forall x\,P(x)
\]

This says that \(P(x)\) is true for every value of \(x\) in the domain.

Example:

Let the domain be the integers and let \(P(x)\) be \(x+0=x\).

\[
\forall x\in\mathbb Z,\;x+0=x
\]

This statement is true because adding zero leaves every integer unchanged.

Counterexample idea: To show that a universal statement is false, it is enough to find **one** value in the domain for which the predicate is false.

For example:

\[
\forall x\in\mathbb Z,\;x^2>x
\]

This is false. Choose \(x=0\): \(0^2>0\) becomes \(0>0\), which is false.

That single counterexample disproves the universal statement.

## 6. Existential quantifier — “there exists”

The symbol \(\exists\) means **there exists at least one** value in the domain for which the predicate is true.

\[
\exists x\,P(x)
\]

Example:

Let the domain be the integers and \(P(x)\) be \(x^2=9\).

\[
\exists x\in\mathbb Z,\;x^2=9
\]

This is true because \(x=3\) (and also \(x=-3\)) satisfies the condition.

To show an existential statement is true, one valid example is enough. That example is called a **witness**.

To show an existential statement is false, the predicate must fail for every value in the domain.

## 7. Unique existence

The symbol \(\exists!\) means **there exists exactly one** value satisfying the condition.

\[
\exists!x\,P(x)
\]

Example, with the domain of integers:

\[
\exists!x\in\mathbb Z,\;x+4=0
\]

This is true because exactly one integer, \(x=-4\), satisfies the equation.

Compare:

- \(\exists x\,P(x)\): one or more values satisfy \(P\).
- \(\exists!x\,P(x)\): exactly one value satisfies \(P\).

A useful logical expansion is:

\[
\exists!x\,P(x)
\equiv
\exists x\left(P(x)\land
\forall y\,(P(y)\rightarrow y=x)\right)
\]

It says: some \(x\) satisfies the predicate, and every value \(y\) satisfying it must equal that \(x\).

## 8. Translating English into predicate logic

The safest method is:

1. Identify the domain.
2. Define the predicate clearly.
3. Identify whether the sentence means “all” or “at least one”.
4. Place the quantifier before the predicate.
5. Check that the final statement says exactly what the English sentence says.

### Example 1: Every integer is either even or odd

Domain: integers.  
Let \(E(x)\): “\(x\) is even” and \(O(x)\): “\(x\) is odd”.

\[
\forall x\in\mathbb Z,\;(E(x)\lor O(x))
\]

### Example 2: Some integer is negative

Domain: integers.  
Let \(N(x)\): “\(x\) is negative”.

\[
\exists x\in\mathbb Z,\;N(x)
\]

### Example 3: Every student studies at least one subject

Let \(S(x)\): “\(x\) is a student” and \(T(y)\): “\(y\) is a subject”. Let \(Studies(x,y)\) mean “student \(x\) studies subject \(y\)”.

\[
\forall x\left(S(x)\rightarrow
\exists y\,(T(y)\land Studies(x,y))\right)
\]

Notice the implication: we are making a claim about every student, not every possible object in the domain.

### Example 4: There is a student who studies every subject

Using the same predicates:

\[
\exists x\left(S(x)\land
\forall y\,(T(y)\rightarrow Studies(x,y))\right)
\]

This says that at least one student studies all subjects.

## 9. Negating quantified statements

This is one of the most important rules in predicate logic.

### Rule 1: Negation of “for all”

\[
\neg(\forall x\,P(x))
\equiv
\exists x\,\neg P(x)
\]

Meaning:

“Not every object has property \(P\)” means “There is at least one object that does not have property \(P\).”

Example:

Original: Every student passed.

Negation: At least one student did not pass.

It does **not** mean that no student passed.

### Rule 2: Negation of “there exists”

\[
\neg(\exists x\,P(x))
\equiv
\forall x\,\neg P(x)
\]

Meaning:

“There is no object with property \(P\)” means “Every object fails to have property \(P\).”

Example:

Original: Some integer is divisible by 7.

Negation: No integer is divisible by 7.

### Quick conversion table

| Original | Negation |
|---|---|
| \(\forall x\,P(x)\) | \(\exists x\,\neg P(x)\) |
| \(\exists x\,P(x)\) | \(\forall x\,\neg P(x)\) |
| \(\forall x\,(P(x)\rightarrow Q(x))\) | \(\exists x\,(P(x)\land\neg Q(x))\) |
| \(\exists x\,(P(x)\land Q(x))\) | \(\forall x\,(\neg P(x)\lor\neg Q(x))\) |

### Worked example: Negate an implication statement

Original:

\[
\forall x\in\mathbb Z,\;(x>0\rightarrow x^2>0)
\]

Negate the universal quantifier:

\[
\exists x\in\mathbb Z,\;\neg(x>0\rightarrow x^2>0)
\]

Use \(\neg(A\rightarrow B)\equiv A\land\neg B\):

\[
\exists x\in\mathbb Z,\;(x>0\land x^2\leq 0)
\]

The negation says that there is a positive integer whose square is not positive.

### A reliable negation procedure

- Move the negation inward by changing \(\forall\) to \(\exists\), or \(\exists\) to \(\forall\).
- Negate the predicate.
- Apply propositional laws such as De Morgan's laws and \(\neg(A\rightarrow B)\equiv A\land\neg B\).
- Keep the original domain unchanged.

## 10. Multiple quantifiers and their order

When a statement contains more than one quantifier, the order can change its meaning.

Consider two statements over the integers:

### Statement A

\[
\forall x\in\mathbb Z,\;\exists y\in\mathbb Z,\;(y>x)
\]

Meaning: For every integer \(x\), we can find an integer \(y\) greater than it.

This is **true**. For any chosen \(x\), take \(y=x+1\).

### Statement B

\[
\exists y\in\mathbb Z,\;\forall x\in\mathbb Z,\;(y>x)
\]

Meaning: There is one integer \(y\) that is greater than every integer \(x\).

This is **false**. No greatest integer exists.

Therefore:

\[
\forall x\,\exists y\,P(x,y)
\not\equiv
\exists y\,\forall x\,P(x,y)
\]

**Intuition:**

- \(\forall x\exists y\): you may choose a different \(y\) for each \(x\).
- \(\exists y\forall x\): you must choose one fixed \(y\) that works for every \(x\).

### Another example: classmates

Let \(Likes(x,y)\) mean “person \(x\) likes person \(y\)”.

- \(\forall x\exists y\,Likes(x,y)\): Everyone likes at least one person.
- \(\exists y\forall x\,Likes(x,y)\): There is one person whom everyone likes.

These are very different claims.

## 11. Negating statements with multiple quantifiers

Change each quantifier as the negation moves inward, then negate the predicate.

Example:

\[
\neg\left(\forall x\,\exists y\,P(x,y)\right)
\]

First change \(\forall x\) to \(\exists x\), then change \(\exists y\) to \(\forall y\):

\[
\exists x\,\forall y\,\neg P(x,y)
\]

In words: There is at least one \(x\) for which no \(y\) makes \(P(x,y)\) true.

Another example:

\[
\neg\left(\exists x\,\forall y\,P(x,y)\right)
\equiv
\forall x\,\exists y\,\neg P(x,y)
\]

Do not simply put a negation in front of the predicate while leaving the quantifiers unchanged.

## 12. Common mistakes to avoid

1. **Forgetting the domain:** The truth of a quantified statement depends on the allowed values.
2. **Treating a predicate as a proposition:** \(P(x)\) may not have a definite truth value while \(x\) is free.
3. **Confusing \(\forall\) and \(\exists\):** “Every” and “some” are not interchangeable.
4. **Negating without switching the quantifier:** \(\neg\forall\) becomes \(\exists\neg\), not \(\forall\neg\).
5. **Reversing quantifier order:** \(\forall x\exists y\) generally differs from \(\exists y\forall x\).
6. **Confusing at least one with exactly one:** Use \(\exists!\) only when uniqueness is required.
7. **Using implication incorrectly:** “Every student passed” is usually written with \(Student(x)\rightarrow Passed(x)\), not \(Student(x)\land Passed(x)\), when the domain includes more than students.

## 13. Worked exam-style questions

### Question 1 — Identify the predicate and proposition

Let \(P(x): x^2=16\), with domain \(\mathbb Z\).

- \(P(x)\) is a predicate.
- \(P(4)\) is a true proposition.
- \(P(3)\) is a false proposition.
- \(\exists x\in\mathbb Z\,P(x)\) is a true proposition.
- \(\forall x\in\mathbb Z\,P(x)\) is a false proposition.

### Question 2 — Translate into symbols

“Every real number has a square that is non-negative.”

Let the domain be \(\mathbb R\).

\[
\forall x\in\mathbb R,\;(x^2\geq 0)
\]

### Question 3 — Negate the statement

“Every natural number is positive.”

Assume \(\mathbb N=\{1,2,3,\ldots\}\). Let \(P(x)\) mean \(x>0\).

Original:

\[
\forall x\in\mathbb N,\;P(x)
\]

Negation:

\[
\exists x\in\mathbb N,\;\neg P(x)
\]

That is: There exists a natural number that is not positive. Under this convention for natural numbers, the original statement is true and its negation is false.

### Question 4 — Compare quantifier order

Over the integers, determine the truth of:

\[
\forall x\,\exists y\;(x+y=0)
\]

True: for every integer \(x\), choose \(y=-x\).

Now consider:

\[
\exists y\,\forall x\;(x+y=0)
\]

False: one fixed integer \(y\) cannot equal \(-x\) for every integer \(x\).

## 14. Practice set

Try these before checking the answers.

### A. Concept check

1. Is \(x+5=12\) a proposition or a predicate before assigning \(x\)?
2. What does \(\forall x\,P(x)\) mean?
3. What does \(\exists x\,P(x)\) mean?
4. What is a witness for an existential statement?
5. What is the difference between \(\exists x\,P(x)\) and \(\exists!x\,P(x)\)?

### B. Translate into predicate logic

Assume the domain is the integers unless stated otherwise.

6. Every integer is equal to itself.
7. There exists an integer greater than 100.
8. No integer is both even and odd.
9. Every positive integer has a larger integer.
10. There is an integer whose square is 25.

### C. Negate the statements

11. \(\forall x\in\mathbb Z,\;x\geq 0\)
12. \(\exists x\in\mathbb Z,\;x^2=2\)
13. \(\forall x\,(P(x)\rightarrow Q(x))\)
14. \(\exists x\,\forall y\,R(x,y)\)
15. \(\forall x\,\exists y\,S(x,y)\)

### D. Decide true or false

16. \(\forall x\in\mathbb Z,\;\exists y\in\mathbb Z,\;y=x+2\)
17. \(\exists y\in\mathbb Z,\;\forall x\in\mathbb Z,\;y>x\)
18. \(\exists x\in\mathbb Z,\;x^2=0\)
19. \(\forall x\in\mathbb Z,\;x^2\geq 0\)
20. \(\exists!x\in\mathbb Z,\;x+7=0\)

## 15. Answer check

<details>
<summary>Click to reveal answers</summary>

**A. Concept check**

1. Predicate.
2. \(P(x)\) is true for every object in the domain.
3. At least one object in the domain makes \(P(x)\) true.
4. A value that makes the predicate true.
5. Existential means at least one; unique existential means exactly one.

**B. Translation**

6. \(\forall x\in\mathbb Z,\;x=x\)
7. \(\exists x\in\mathbb Z,\;x>100\)
8. \(\forall x\in\mathbb Z,\;\neg(Even(x)\land Odd(x))\)
9. \(\forall x\in\mathbb Z,\;(x>0\rightarrow\exists y\in\mathbb Z,\;y>x)\)
10. \(\exists x\in\mathbb Z,\;x^2=25\)

**C. Negations**

11. \(\exists x\in\mathbb Z,\;x<0\)
12. \(\forall x\in\mathbb Z,\;x^2\neq 2\)
13. \(\exists x\,(P(x)\land\neg Q(x))\)
14. \(\forall x\,\exists y\,\neg R(x,y)\)
15. \(\exists x\,\forall y\,\neg S(x,y)\)

**D. True or false**

16. True — choose \(y=x+2\).
17. False — the integers have no greatest element.
18. True — choose \(x=0\).
19. True — the square of every integer is non-negative.
20. True — the unique solution is \(x=-7\).

</details>

## 16. Quick revision sheet

| Symbol / idea | Meaning |
|---|---|
| \(P(x)\) | Predicate involving variable \(x\) |
| Domain | Allowed values of variables |
| Free variable | Not controlled by a quantifier |
| Bound variable | Controlled by a quantifier |
| \(\forall x\) | For every \(x\) |
| \(\exists x\) | There is at least one \(x\) |
| \(\exists!x\) | There is exactly one \(x\) |
| \(\neg\forall x\,P(x)\) | \(\exists x\,\neg P(x)\) |
| \(\neg\exists x\,P(x)\) | \(\forall x\,\neg P(x)\) |

**Three rules to remember:**

1. One counterexample disproves a universal statement.
2. One witness proves an existential statement.
3. When negating, switch every quantifier and negate the predicate.

## 17. What comes next?

**Lesson 04 — Rules of Inference**

We will learn how to derive valid conclusions from premises using rules such as modus ponens, modus tollens, hypothetical syllogism, disjunctive syllogism, and universal/existential instantiation.

---

*Learning checkpoint: Before moving on, make sure you can translate a sentence into symbols, negate it correctly, and explain why changing quantifier order can change its meaning.*
