# Lesson 32 — Pigeonhole and Inclusion–Exclusion Principles

> **Unit III: Elementary Combinatorics**  
> **Goal:** Prove that repetition must occur and count unions of overlapping sets correctly.

## 1. Pigeonhole principle

If more than $n$ objects are placed into $n$ boxes, at least one box contains at least two objects.

In symbols, placing $n+1$ objects into $n$ boxes guarantees a box with at least 2 objects.

**Example:** Among 13 people, at least two were born in the same month, because there are only 12 months.

The objects are the people; the boxes are the months.

## 2. Generalized pigeonhole principle

If $N$ objects are placed into $k$ boxes, at least one box contains at least:

$$\left\lceil\frac Nk\right\rceil$$

objects.

Here $\lceil x\rceil$ means round $x$ up to the next integer (or keep it if already an integer).

**Example:** Put 25 students into 6 groups. At least one group has:

$$\left\lceil\frac{25}{6}\right\rceil=5$$

students.

Why? If every group had at most 4, there would be at most $6\times4=24$ students, but there are 25.

## 3. How to identify pigeonhole questions

Look for:
- More objects than categories.
- A guarantee that some two objects share a property.
- A minimum number that must occur in one category.

Clearly identify the **objects** and the **boxes/categories** before applying the principle.

## 4. Inclusion–exclusion for two sets

For finite sets $A$ and $B$:

$$|A\cup B|=|A|+|B|-|A\cap B|$$

We subtract the intersection because it was counted twice.

Example: 30 students study C, 22 study Python, and 10 study both. At least one:

$$30+22-10=42$$

## 5. Inclusion–exclusion for three sets

$$
\begin{aligned}
|A\cup B\cup C|={}&|A|+|B|+|C|\\
&-|A\cap B|-|A\cap C|-|B\cap C|\\
&+|A\cap B\cap C|
\end{aligned}
$$

Remember the pattern: add singles, subtract pairwise intersections, add the triple intersection.

Example: Suppose the three individual counts are 20, 18 and 15; pairwise intersections are 5, 4 and 3; the triple intersection is 2.

$$20+18+15-5-4-3+2=43$$

## 6. Complement form

Sometimes it is easier to count who is in none of the sets:

$$|A\cup B|=|U|-|A^c\cap B^c|$$

Here $U$ is the universal set and $A^c$ means elements not in $A$.

For three sets, “none” means outside all three.

## 7. Worked examples

**Example 1:** Show that among 367 people, at least two share a birthday (ignoring leap-day complications). There are at most 366 possible calendar birthdays and 367 people. By the pigeonhole principle, two share one.

**Example 2:** 50 integers are selected from $\{1,2,\ldots,99\}$. Explain why two selected integers must be consecutive? Pair the numbers as $(1,2),(3,4),\ldots,(97,98)$ plus the singleton 99. This argument does **not** guarantee a consecutive pair for 50 picks: selecting all odd numbers gives 50 picks without a consecutive pair. This is a useful warning to check the box construction carefully.

## 8. Common mistakes

- Naming boxes but not explaining what the objects are.
- Using $N/k$ without rounding up.
- Adding overlapping set sizes without subtracting intersections.
- Forgetting to add the triple intersection back in the three-set formula.
- Applying a guarantee without proving that the chosen categories cover all objects.

## 9. Practice

1. State the pigeonhole principle.
2. Put 41 objects into 8 boxes. What minimum occupancy is guaranteed in some box?
3. Among 25 people, prove at least 3 share a birth month.
4. If $|A|=24$, $|B|=19$, and $|A\cap B|=7$, find $|A\cup B|$.
5. State the three-set inclusion–exclusion formula.
6. In a class of 60, 35 study mathematics, 30 study computing and 15 study both. How many study at least one?
7. Explain why the ceiling function appears in the generalized principle.

<details>
<summary><strong>Answer check</strong></summary>

1. More objects than boxes forces at least one box to contain at least two objects. 2. $\lceil41/8\rceil=6$. 3. $\lceil25/12\rceil=3$. 4. $24+19-7=36$. 5. Add singles, subtract pairwise intersections, add triple intersection. 6. $35+30-15=50$. 7. Occupancy is an integer, so the guaranteed average must be rounded upward.

</details>

## 10. Exam practice

**2 marks:** State the ordinary and generalized pigeonhole principles.  
**3–4 marks:** Solve a guarantee problem by identifying objects and categories.  
**5 marks:** Apply inclusion–exclusion to three sets and show each addition/subtraction step.

**Next:** Recurrence Relations.