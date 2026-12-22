# Lesson 28 — Permutations and Combinations

> **Unit III: Elementary Combinatorics**  
> **Goal:** Decide whether order matters, then count arrangements or selections.

## 1. The key difference

Choose 2 students from A, B and C:
- A team AB is the same as BA: order does not matter.
- President A and secretary B differs from president B and secretary A: order matters.

**Permutation:** arrangement; order matters.  
**Combination:** selection; order does not matter.

## 2. Factorials

For a positive integer $n$:

$$n!=n(n-1)(n-2)\cdots2\cdot1,\qquad 0!=1$$

Example: $4!=24$.

## 3. Permutations

Arranging all $n$ distinct objects: $n!$.

Arranging $r$ objects selected from $n$ distinct objects:

$$P(n,r)=\frac{n!}{(n-r)!}$$

There are $n$ choices for the first position, $n-1$ for the second, continuing for $r$ positions.

Example: Gold, silver and bronze among 8 runners:

$$P(8,3)=8\times7\times6=336$$

If repetition is allowed and each of $r$ positions can contain any of $n$ symbols, the count is $n^r$. A 4-digit PIN with repetition allowed has $10^4=10,000$ possibilities.

## 4. Combinations

Selecting $r$ objects from $n$ distinct objects, with order irrelevant:

$$C(n,r)=\frac{n!}{r!(n-r)!}$$

Example: Choose 3 students from 8:

$$C(8,3)=\frac{8!}{3!5!}=56$$

Why divide by $r!$? Each selected group is counted in all $r!$ possible orders when we first count permutations.

Therefore:

$$P(n,r)=C(n,r)\,r!$$

## 5. Useful identities

Symmetry:

$$C(n,r)=C(n,n-r)$$

Boundary values:

$$C(n,0)=C(n,n)=1$$

Pascal identity:

$$C(n,r)=C(n-1,r-1)+C(n-1,r)$$

## 6. Repeated objects

If $n$ objects contain repetitions in groups of sizes $n_1,n_2,\ldots,n_k$, distinct arrangements are:

$$\frac{n!}{n_1!n_2!\cdots n_k!}$$

Example: LEVEL has 5 letters, with L twice and E twice:

$$\frac{5!}{2!2!}=30$$

## 7. Circular permutations

For $n$ distinct people around a round table, rotations are considered the same:

$$(n-1)!$$

For 5 people: $4!=24$. If seats are individually labelled, use $n!$ instead.

## 8. Worked examples

**Committee:** Choose 4 from 10: $C(10,4)=210$.

**Roles:** Choose captain and vice-captain from 10: $P(10,2)=90$.

**BANANA:** 6 letters, A repeated 3 times, N repeated twice:

$$\frac{6!}{3!2!}=60$$

## 9. Decide the method

| Question wording | Method |
|---|---|
| Rank, order, positions, arrangement | Permutation |
| Team, committee, group, selection | Combination |
| Ordered code with repetition | $n^r$ |
| Circular seating, rotations equivalent | $(n-1)!$ |
| Repeated letters | Divide by repetition factorials |

## 10. Common mistakes

- Using permutations for an unordered committee.
- Using combinations for ranked positions.
- Forgetting $0!=1$.
- Ignoring repeated letters.
- Treating labelled seats as circularly identical.

## 11. Practice

1. Evaluate $5!$.
2. Arrange 6 books in a row.
3. Find $P(7,2)$.
4. Find $C(9,2)$.
5. Select a 3-person team from 7.
6. Assign first, second and third among 7 runners.
7. Count 3-character strings from 4 symbols with repetition.
8. Find distinct arrangements of LEVEL.
9. Count circular arrangements of 6 people.
10. State the relation between permutations and combinations.

<details>
<summary><strong>Answer check</strong></summary>

1. 120. 2. 720. 3. 42. 4. 36. 5. 35. 6. 210. 7. 64. 8. 30. 9. 120. 10. $P(n,r)=C(n,r)r!$.

</details>

## 12. Exam practice

**2 marks:** Define permutation and combination with formulas.  
**3–4 marks:** Solve committee, medal, seating and repeated-letter problems.  
**5 marks:** Derive the combination formula from the permutation formula or solve a mixed selection-and-arrangement problem.

**Next:** Binomial Coefficients and Identities.