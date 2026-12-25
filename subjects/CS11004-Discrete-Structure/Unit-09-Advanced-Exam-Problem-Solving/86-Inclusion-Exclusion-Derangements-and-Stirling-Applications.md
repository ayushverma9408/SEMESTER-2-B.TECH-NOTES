# Lesson 86 — Inclusion–Exclusion, Derangements and Stirling Applications

## 1. Inclusion–exclusion for three properties

If A, B and C are sets of objects satisfying three properties:
\[
|A\cup B\cup C|=|A|+|B|+|C|-|A\cap B|-|A\cap C|-|B\cap C|+|A\cap B\cap C|.
\]
The triple intersection is added back because it was subtracted too many times.

## 2. Derangements

A derangement is a permutation with no element in its original position.

By inclusion–exclusion:
\[
D_n=n!\left(1-\frac1{1!}+\frac1{2!}-\cdots+\frac{(-1)^n}{n!}\right).
\]
Equivalent recurrence:
\[
D_n=(n-1)(D_{n-1}+D_{n-2}),\quad D_0=1,\ D_1=0.
\]
Values: \(D_2=1,D_3=2,D_4=9,D_5=44\).

Example:
\[
D_5=4(D_4+D_3)=4(9+2)=44.
\]

## 3. Stirling numbers and labeled boxes

\(S(n,k)\) counts partitions of n distinct objects into k nonempty unlabeled blocks.

If the k blocks are assigned to k distinct labeled boxes, multiply by k!:
\[
k!S(n,k).
\]
Example: distribute 4 distinct objects into 2 labeled boxes, neither empty:
\[
2!S(4,2)=2(7)=14.
\]

## 4. Bell numbers

The Bell number \(B_n\) counts all partitions of an n-element set:
\[
B_n=\sum_{k=0}^{n}S(n,k).
\]
First values: \(B_0=1,B_1=1,B_2=2,B_3=5,B_4=15\).

For four objects, partitions can have 1, 2, 3 or 4 blocks, giving \(1+7+6+1=15\).

## 5. A useful distinction

- \(S(n,k)\): exactly k nonempty unlabeled groups.
- \(k!S(n,k)\): exactly k nonempty labeled boxes.
- \(k^n\): all assignments to k labeled boxes, empty boxes allowed.
- \(D_n\): permutations with no fixed positions.

## 6. Practice

1. Find \(D_5\).
2. Find the number of ways to put 5 distinct objects into 3 labeled boxes with no box empty.
3. Find \(B_3\).
4. How many functions from a 4-element set to a 3-element set are onto?
5. Explain why \(3!S(4,3)\) counts onto assignments to 3 labeled boxes.

### Answers

1. 44.
2. \(3!S(5,3)=6(25)=150\).
3. 5.
4. \(3^4-3(2^4)+3(1^4)=81-48+3=36\).
5. First partition the objects into three nonempty unlabeled groups, then assign the three groups to the three distinct box labels in 3! ways.

## Exam checklist

Write the objects, properties and labels clearly before selecting a formula. The difference between labeled and unlabeled groups is a frequent source of lost marks.
