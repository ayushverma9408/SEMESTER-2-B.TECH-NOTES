# Lesson 77 — Combinatorics: Advanced Counting and Extremal Arguments

## 1. Choose the counting model first

Before calculating, ask:
1. Does order matter?
2. Is repetition allowed?
3. Are objects distinguishable?
4. Is there a restriction such as “at least one” or “no two adjacent”?

A correct formula applied to the wrong model gives a wrong answer.

## 2. Inclusion–exclusion

For two finite sets:
\[
|A\cup B|=|A|+|B|-|A\cap B|.
\]
For three:
\[
|A\cup B\cup C|=|A|+|B|+|C|-|A\cap B|-|A\cap C|-|B\cap C|+|A\cap B\cap C|.
\]

Example: Among 100 students, 55 study A, 48 study B and 20 study both. At least one:
\[
55+48-20=83.
\]
Neither: \(100-83=17\).

## 3. Pigeonhole principle with a guaranteed minimum

If N objects are placed into k boxes, some box contains at least:
\[
\left\lceil\frac Nk\right\rceil
\]
objects.

Example: Among 25 people, at least \(\lceil25/12\rceil=3\) share a birth month.

Generalised form: if every box had at most r−1 objects, there would be at most \(k(r-1)\) objects. Therefore if \(N>k(r-1)\), one box has at least r.

## 4. Derangements and “none in the correct position”

For n distinct objects, the number of permutations with no fixed position is:
\[
D_n=n!\sum_{j=0}^{n}\frac{(-1)^j}{j!}.
\]
Recurrence:
\[
D_n=(n-1)(D_{n-1}+D_{n-2}),\quad D_0=1,\ D_1=0.
\]
Values: \(D_2=1\), \(D_3=2\), \(D_4=9\).

For four letters, the nine derangements can be checked by the recurrence:
\(D_4=3(D_3+D_2)=3(2+1)=9\).

## 5. Stirling numbers of the second kind

\(S(n,k)\) counts partitions of n distinct objects into k nonempty, unlabeled groups.

Recurrence:
\[
S(n,k)=kS(n-1,k)+S(n-1,k-1).
\]
Reason: the nth object either joins one of k existing groups, or forms a new singleton group.

Example:
\[
S(4,2)=2S(3,2)+S(3,1)=2(3)+1=7.
\]

If the k groups are assigned to k distinct labeled boxes, the count is \(k!S(n,k)\).

## 6. Restricted distributions

Number of nonnegative integer solutions to:
\[
x_1+\cdots+x_k=n
\]
is \(\binom{n+k-1}{k-1}\).

If each variable must be positive, first set \(y_i=x_i-1\), giving:
\[
\binom{n-1}{k-1}
\]
for n at least k.

Example: distribute 10 identical balls among 3 labeled boxes, allowing empty boxes:
\[
\binom{12}{2}=66.
\]

## 7. Worked problems

**A.** How many 5-digit strings over digits 0–9 contain at least one zero?

Total strings: \(10^5\). No-zero strings: \(9^5\). Answer:
\[
10^5-9^5=100000-59049=40951.
\]
A “string” may begin with zero; a five-digit integer may not. Read the wording carefully.

**B.** In a group of 13 people, prove at least two were born in the same month.

There are 12 months and 13 people. By pigeonhole, one month contains at least \(\lceil13/12\rceil=2\) birthdays.

**C.** Number of ways to split 5 distinct students into 2 nonempty unlabeled groups:
\[
S(5,2)=2^{4}-1=15.
\]
The formula follows by choosing a nonempty proper subset and dividing by 2 for swapping group labels.

## 8. Practice

1. In a class of 80, 45 study mathematics, 38 study computing and 20 study both. How many study neither?
2. Minimum number of people needed to guarantee 5 share a birth month?
3. Find \(S(5,3)\).
4. Number of positive integer solutions to \(x_1+x_2+x_3=11\)?
5. How many 4-character strings over 26 letters contain at least one A?

### Answers

1. At least one = \(45+38-20=63\); neither = 17.
2. \(12(5-1)+1=49\).
3. \(S(5,3)=25\), using the recurrence or partition table.
4. \(\binom{10}{2}=45\).
5. \(26^4-25^4=456976-390625=66351\).

## Quick revision

- Inclusion–exclusion corrects overcounting.
- Pigeonhole gives a guaranteed lower bound.
- Stirling \(S(n,k)\): unlabeled nonempty groups.
- Stars and bars: identical objects into labeled boxes.
- For “at least one”, often count the complement.
