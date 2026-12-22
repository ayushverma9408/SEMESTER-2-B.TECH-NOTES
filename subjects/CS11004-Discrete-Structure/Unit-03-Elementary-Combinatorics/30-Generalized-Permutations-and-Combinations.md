# Lesson 30 — Generalized Permutations and Combinations

> **Unit III: Elementary Combinatorics**  
> **Goal:** Count repeated selections, distributions and restricted arrangements.

## 1. Combinations with repetition

Choose $r$ objects from $n$ types, allowing repeated types and ignoring order:

$$C(n+r-1,r)=C(n+r-1,n-1)$$

Example: Choose 3 scoops from 4 flavours, with repeated flavours allowed:

$$C(6,3)=20$$

## 2. Stars and bars

The number of non-negative integer solutions of:

$$x_1+x_2+\cdots+x_n=r$$

is:

$$C(n+r-1,n-1)$$

Imagine $r$ stars (objects) separated into $n$ groups by $n-1$ bars. For example:

$$**|*|**$$

represents 2 objects in group 1, 1 in group 2 and 2 in group 3. Choose the positions of the stars among $r+n-1$ positions.

## 3. Positive integer solutions

If each variable must be at least 1, give one object to each variable first. For $r\geq n$:

$$x_1+x_2+\cdots+x_n=r,\qquad x_i\geq1$$

has:

$$C(r-1,n-1)$$

solutions.

Example: Positive solutions of $x+y+z=7$:

$$C(6,2)=15$$

If $r<n$, there are no positive solutions.

## 4. Distributing distinct objects

Distribute $n$ distinct objects among $k$ labelled boxes, with empty boxes allowed:

$$k^n$$

Each object independently chooses one of the $k$ boxes.

Example: 4 different books into 3 labelled shelves: $3^4=81$ assignments.

If every box must be non-empty, use inclusion–exclusion; $k^n$ includes assignments with empty boxes.

## 5. Restricted arrangements: block method

If two specified people must sit together, treat them as one block. For 6 people, the block plus the other 4 people gives 5 units:

$$5!\times2!=240$$

The factor $2!$ accounts for the two internal orders of the pair.

If the two people must not sit together:

$$6!-5!\times2!=720-240=480$$

This is complementary counting.

## 6. Inclusion–exclusion for three sets

$$
\begin{aligned}
|A\cup B\cup C|={}&|A|+|B|+|C|\\
&-|A\cap B|-|A\cap C|-|B\cap C|\\
&+|A\cap B\cap C|
\end{aligned}
$$

Add individual sizes, subtract pairwise overlaps, then add the triple overlap once.

## 7. Worked examples

**8 identical balls in 3 labelled boxes, empty boxes allowed:**

$$C(10,2)=45$$

**8 identical balls in 3 labelled boxes, each non-empty:**

$$C(7,2)=21$$

**5 distinct objects into 4 labelled boxes, empty boxes allowed:**

$$4^5=1024$$

## 8. Method selection

| Situation | Method |
|---|---|
| Repeated types, order irrelevant | Combinations with repetition |
| Identical objects into labelled boxes | Stars and bars |
| Every box gets at least one identical object | Positive solutions |
| Distinct objects independently assigned | $k^n$ |
| Two people must sit together | Block method |
| Must not sit together | Complement |
| Three overlapping groups | Inclusion–exclusion |

## 9. Common mistakes

- Using ordinary combinations when repetition is allowed.
- Confusing identical objects with distinct objects.
- Forgetting whether boxes are labelled.
- Applying the non-negative formula when every variable must be positive.
- Forgetting internal orders in a block.
- Omitting the triple intersection in three-set inclusion–exclusion.

## 10. Practice

1. Choose 4 items from 3 types with repetition.
2. Count non-negative solutions of $x+y+z=6$.
3. Count positive solutions of $x+y+z=6$.
4. Distribute 5 distinct objects among 4 labelled boxes, empty allowed.
5. Distribute 7 identical balls among 2 labelled boxes, empty allowed.
6. Count arrangements of 6 people with two specified people together.
7. Count arrangements of 6 people with those two not together.
8. State the three-set inclusion–exclusion formula.
9. Explain stars and bars.
10. What changes if every box must be non-empty?

<details>
<summary><strong>Answer check</strong></summary>

1. $C(6,2)=15$. 2. $C(8,2)=28$. 3. $C(5,2)=10$. 4. $4^5=1024$. 5. $C(8,1)=8$. 6. $5!2!=240$. 7. $6!-240=480$. 8. Add singles, subtract pairwise intersections, add triple intersection. 9. Stars represent objects and bars separate categories. 10. Give one to each box first, then distribute the remainder.

</details>

## 11. Exam practice

**2 marks:** State combinations-with-repetition and stars-and-bars formulas.  
**3–4 marks:** Count positive and non-negative integer solutions.  
**5 marks:** Solve a distribution or restricted-arrangement problem, clearly stating whether objects are identical, boxes labelled and empty boxes allowed.

**Unit III opening sequence complete.**