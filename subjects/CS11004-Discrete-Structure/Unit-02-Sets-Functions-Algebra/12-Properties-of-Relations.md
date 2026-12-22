# Lesson 12 — Properties of Relations

> **Unit II: Set Theory, Functions and Algebraic Structures**  
> **Prerequisite:** Lesson 11 — Relations: Fundamentals and Representations  
> **Learning goal:** Test whether a relation is reflexive, irreflexive, symmetric, antisymmetric or transitive.

---

## 1. Why classify relations?

A relation is simply a collection of ordered pairs. But some relations have useful patterns.

For example:
- Equality is reflexive, symmetric and transitive.
- “Less than” is irreflexive and transitive.
- “Less than or equal to” is reflexive, antisymmetric and transitive.

These properties help us identify equivalence relations and partial orders in the following lessons.

Let $R$ be a relation on a set $A$.

## 2. Reflexive relation

A relation $R$ on $A$ is **reflexive** if every element is related to itself.

$$
\boxed{\forall a\in A,\ (a,a)\in R}
$$

### Example

Let $A=\{1,2,3\}$ and:

$$
R=\{(1,1),(2,2),(3,3),(1,2)\}
$$

Every diagonal pair is present, so $R$ is reflexive.

**Matrix test:** Every diagonal entry must be 1.

**Digraph test:** Every vertex must have a loop.

## 3. Irreflexive relation

A relation is **irreflexive** if no element is related to itself.

$$
\boxed{\forall a\in A,\ (a,a)\notin R}
$$

Example: The relation $<$ on integers is irreflexive because no integer is less than itself.

**Matrix test:** Every diagonal entry is 0.

**Digraph test:** No vertex has a loop.

A relation can be neither reflexive nor irreflexive. For example, on $A=\{1,2\}$, the relation $\{(1,1)\}$ is neither: one self-pair is present and one is missing.

## 4. Symmetric relation

A relation is **symmetric** if whenever $a$ is related to $b$, then $b$ is related to $a$.

$$
\boxed{(a,b)\in R\implies(b,a)\in R}
$$

Example:

$$
R=\{(1,1),(2,2),(1,2),(2,1)\}
$$

The pair $(1,2)$ is accompanied by $(2,1)$, so the relation is symmetric.

**Matrix test:** The matrix is equal to its transpose:

$$
M_R=M_R^T
$$

**Digraph test:** Every arrow between two distinct vertices has a reverse arrow.

## 5. Antisymmetric relation

A relation is **antisymmetric** if two distinct elements cannot be related in both directions.

$$
\boxed{(a,b)\in R\text{ and }(b,a)\in R\implies a=b}
$$

In simpler words: if $a\ne b$, then both opposite pairs cannot occur together.

Example: The relation $\leq$ on integers is antisymmetric. If $a\leq b$ and $b\leq a$, then $a=b$.

**Important:** Antisymmetric does not mean “not symmetric.” A relation can be both symmetric and antisymmetric. For example, the identity relation $\{(a,a):a\in A\}$ has both properties.

**Digraph test:** There must not be arrows in both directions between two distinct vertices.

## 6. Transitive relation

A relation is **transitive** if whenever $a$ is related to $b$ and $b$ is related to $c$, then $a$ is related to $c$.

$$
\boxed{(a,b)\in R\text{ and }(b,c)\in R\implies(a,c)\in R}
$$

Example: If $R$ represents $\leq$, then:

$$
a\leq b\text{ and }b\leq c\implies a\leq c
$$

**Digraph test:** Whenever there is a directed path of length two from $a$ to $c$ through $b$, the direct edge $a\to c$ must also exist.

A missing required pair is enough to prove that a relation is not transitive.

## 7. How to test a relation systematically

Suppose:

$$
A=\{1,2,3\}
$$

$$
R=\{(1,1),(2,2),(3,3),(1,2),(2,1)\}
$$

Check each property separately.

1. **Reflexive:** $(1,1),(2,2),(3,3)$ are all present. Yes.
2. **Irreflexive:** Diagonal pairs are present. No.
3. **Symmetric:** $(1,2)$ and $(2,1)$ are both present. All loops reverse to themselves. Yes.
4. **Antisymmetric:** Distinct elements 1 and 2 are related in both directions. No.
5. **Transitive:** The only non-loop connections are between 1 and 2, and both directions are present; required compositions produce pairs already in $R$. Yes.

Therefore, this relation is reflexive, symmetric and transitive, but not irreflexive or antisymmetric.

## 8. A counterexample is enough

To prove that a relation does **not** have a property, one valid counterexample is sufficient.

### Example: Not symmetric

If $(1,2)\in R$ but $(2,1)\notin R$, then $R$ is not symmetric.

### Example: Not transitive

Suppose:

$$
R=\{(1,2),(2,3)\}
$$

Since $(1,2)$ and $(2,3)$ belong to $R$, transitivity would require $(1,3)$. It is absent, so $R$ is not transitive.

### Example: Not reflexive

On $A=\{1,2,3\}$, if $(3,3)\notin R$, then $R$ is not reflexive.

## 9. Matrix viewpoint

For a relation on a finite set, the matrix can help check properties.

| Property | Matrix condition |
|---|---|
| Reflexive | All diagonal entries are 1 |
| Irreflexive | All diagonal entries are 0 |
| Symmetric | $M=M^T$ |
| Antisymmetric | For $i\ne j$, $m_{ij}$ and $m_{ji}$ cannot both be 1 |
| Transitive | If $m_{ij}=1$ and $m_{jk}=1$, then $m_{ik}=1$ |

For transitivity, check every possible intermediate vertex $j$.

## 10. Important examples to remember

| Relation | Reflexive | Symmetric | Antisymmetric | Transitive |
|---|---|---|---|---|
| Equality $=$ | Yes | Yes | Yes | Yes |
| Less than $<$ | No | No | Yes | Yes |
| Less than or equal to $\leq$ | Yes | No | Yes | Yes |
| Divisibility on positive integers | Yes | No | Yes | Yes |
| “Is a sibling of” (idealized) | Usually no | Yes | No | Not generally |

The last row depends on how the relation is defined; use mathematical definitions rather than relying only on everyday wording.

## 11. Common mistakes

1. **Symmetric vs antisymmetric:** Symmetric requires reverse pairs; antisymmetric forbids reverse pairs between distinct elements.
2. **Antisymmetric does not mean asymmetric:** These are different properties.
3. **Reflexive vs irreflexive:** A relation on a nonempty set cannot be both.
4. **Checking only one transitive chain:** Every possible two-step chain must satisfy the rule.
5. **Assuming missing reverse pair breaks transitivity:** It may affect symmetry, not necessarily transitivity.
6. **Forgetting the underlying set:** Reflexivity depends on every element of the specified set, even if it does not appear in any pair.

## 12. Quick revision sheet

| Property | Definition |
|---|---|
| Reflexive | $(a,a)\in R$ for every $a$ |
| Irreflexive | $(a,a)\notin R$ for every $a$ |
| Symmetric | $aRb\Rightarrow bRa$ |
| Antisymmetric | $aRb$ and $bRa\Rightarrow a=b$ |
| Transitive | $aRb$ and $bRc\Rightarrow aRc$ |

## 13. Practice questions

For each relation, identify the properties it satisfies.

1. On $A=\{1,2\}$, $R=\{(1,1),(2,2)\}$.
2. On $A=\{1,2\}$, $R=\{(1,2),(2,1)\}$.
3. On $A=\{1,2,3\}$, $R=\{(1,2),(2,3),(1,3)\}$.
4. On $A=\{1,2,3\}$, $R=\{(1,2),(2,3)\}$.
5. Is equality on any set symmetric and antisymmetric?
6. Is $\leq$ on integers transitive?
7. Give a relation that is symmetric but not reflexive.
8. Give a relation that is reflexive but not symmetric.

<details>
<summary><strong>Answer check</strong></summary>

1. Reflexive, symmetric, antisymmetric and transitive.
2. Irreflexive and symmetric; not antisymmetric or transitive. (It is not reflexive.)
3. Irreflexive, antisymmetric and transitive; not symmetric or reflexive.
4. Irreflexive and antisymmetric; not symmetric or transitive.
5. Yes. Equality has both properties.
6. Yes.
7. On $\{1,2\}$, $\{(1,2),(2,1)\}$.
8. On $\{1,2\}$, $\{(1,1),(2,2),(1,2)\}$.

</details>

## 14. Exam-style questions

**2 marks**
- Define reflexive, symmetric and transitive relations.
- Distinguish symmetric and antisymmetric relations.
- Give an example of an irreflexive relation.

**3–4 marks**
- Test a given finite relation for all five standard properties.
- Use a relation matrix to check reflexivity and symmetry.
- Give counterexamples to show that a relation is not transitive.

**5 marks**
- Explain the properties of relations with examples and matrix/digraph tests.
- For a given relation, prove or disprove reflexivity, symmetry, antisymmetry and transitivity.

---

## Before moving on

You should now be able to:
- test all five standard relation properties;
- use matrices and digraphs as checking tools;
- distinguish symmetry from antisymmetry;
- disprove a property using a counterexample.

**Next lesson:** Equivalence Relations and Partitions — equivalence classes and how they divide a set into non-overlapping groups.