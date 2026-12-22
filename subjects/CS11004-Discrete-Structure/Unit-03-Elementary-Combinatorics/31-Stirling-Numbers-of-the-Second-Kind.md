# Lesson 31 — Stirling Numbers of the Second Kind

> **Unit III: Elementary Combinatorics**  
> **Goal:** Count ways to divide distinct objects into non-empty, indistinguishable groups.

## 1. The counting problem

Suppose 4 distinct students must be divided into exactly 2 non-empty teams. The teams have no names: Team A and Team B are not labelled. We want to count the different partitions.

The **Stirling number of the second kind**, written $S(n,k)$ or $\left\{\begin{matrix}n\\k\end{matrix}\right\}$, counts the number of ways to partition a set of $n$ distinct elements into exactly $k$ non-empty, unlabelled subsets.

Example: For $\{1,2,3\}$ divided into 2 non-empty groups, the partitions are:

- $\{1\}\mid\{2,3\}$
- $\{2\}\mid\{1,3\}$
- $\{3\}\mid\{1,2\}$

Therefore, $S(3,2)=3$.

## 2. Boundary values

$$S(n,1)=1\quad(n\geq1)$$

All elements must form one group.

$$S(n,n)=1$$

Every element must form its own group.

$$S(n,0)=0\quad(n>0),\qquad S(0,0)=1$$

There is exactly one way to partition the empty set into zero groups.

## 3. Recurrence relation

The key recurrence is:

$$S(n,k)=kS(n-1,k)+S(n-1,k-1)$$

**Why does it work?** Consider the last element, say $n$.

- It joins one of the existing $k$ groups. First partition the other $n-1$ elements into $k$ groups, then choose one of those $k$ groups: $kS(n-1,k)$.
- It forms a new group by itself. Partition the other $n-1$ elements into $k-1$ groups: $S(n-1,k-1)$.

These cases do not overlap, so add them.

## 4. Build a small table

Start with $S(0,0)=1$ and use the recurrence.

| $n\backslash k$ | 0 | 1 | 2 | 3 | 4 |
|---|---:|---:|---:|---:|---:|
| 0 | 1 |  |  |  |  |
| 1 | 0 | 1 |  |  |  |
| 2 | 0 | 1 | 1 |  |  |
| 3 | 0 | 1 | 3 | 1 |  |
| 4 | 0 | 1 | 7 | 6 | 1 |

For example:

$$S(4,2)=2S(3,2)+S(3,1)=2(3)+1=7$$

## 5. Connection with labelled boxes

The number of ways to distribute $n$ distinct objects into $k$ labelled boxes with no box empty is:

$$k!S(n,k)$$

First partition the objects into $k$ unlabelled non-empty groups, then assign the $k$ different box labels to those groups in $k!$ ways.

For 4 distinct objects and 2 labelled non-empty boxes:

$$2!S(4,2)=2(7)=14$$

## 6. Worked examples

**Example 1: Find $S(4,2)$.**

Use the recurrence:

$$S(4,2)=2S(3,2)+S(3,1)=6+1=7$$

**Example 2: Partition 4 people into 3 non-empty unlabelled groups.**

$$S(4,3)=3S(3,3)+S(3,2)=3(1)+3=6$$

**Example 3: Put 4 distinct books into 3 labelled shelves, with none empty.**

$$3!S(4,3)=6\times6=36$$

## 7. Common mistakes

- Confusing Stirling numbers with combinations: the groups themselves form a partition.
- Treating unlabelled groups as labelled boxes.
- Allowing an empty group when the definition requires non-empty subsets.
- Forgetting the factor $k!$ when converting to labelled boxes.

## 8. Practice

1. State what $S(n,k)$ counts.
2. Find $S(3,2)$.
3. Find $S(4,2)$ using the recurrence.
4. Find $S(4,3)$.
5. State $S(n,n)$ for positive $n$.
6. How many ways to distribute 4 distinct objects into 2 labelled, non-empty boxes?
7. Explain the two cases in the recurrence.

<details>
<summary><strong>Answer check</strong></summary>

1. Partitions of $n$ distinct elements into $k$ non-empty unlabelled subsets. 2. 3. 3. 7. 4. 6. 5. 1. 6. $2!S(4,2)=14$. 7. The last element joins an existing group, or forms a singleton group.

</details>

## 9. Exam practice

**2 marks:** Define Stirling numbers of the second kind.  
**3–4 marks:** Use the recurrence to calculate a value.  
**5 marks:** Derive the recurrence by considering the group containing the last element, or solve a distribution problem involving labelled boxes.

**Next:** Pigeonhole and Inclusion–Exclusion Principles.