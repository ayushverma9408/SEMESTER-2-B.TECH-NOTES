# Lesson 55 — Counting: Pigeonhole and Inclusion–Exclusion Masterclass

## 1. Addition and multiplication principles
Use addition for mutually exclusive alternatives; use multiplication for successive independent choices.

## 2. Inclusion–exclusion
For finite sets A and B:
\[
|A\cup B|=|A|+|B|-|A\cap B|.
\]
For three sets, add individual sizes, subtract pairwise intersections, then add the triple intersection.

## 3. Worked example
Among 60 students, 35 study Python, 28 study C++, and 12 study both. The number studying at least one is 35+28−12=51. Therefore 9 study neither.

## 4. Pigeonhole principle
If N objects are placed in k boxes, some box contains at least \(\lceil N/k\rceil\) objects.
Among 13 people, at least two share a birth month because there are only 12 months.

## 5. Combinations with repetition
The number of multisets of size r selected from n types is
\[
\binom{n+r-1}{r}.
\]
This is the stars-and-bars result for nonnegative solutions of \(x_1+\cdots+x_n=r\).

## 6. Practice
1. In a group of 40, 22 know Java, 18 know Python, 7 know both. How many know neither?
2. Minimum people needed to guarantee 5 share a birth month?
3. Number of nonnegative integer solutions of x+y+z=8?

**Answers:** 1) Union=33, neither=7. 2) 12(4)+1=49. 3) \(\binom{10}{2}=45\).

## Error check
Do not subtract an intersection twice in the two-set formula. In pigeonhole questions, identify both the objects and the boxes before calculating.