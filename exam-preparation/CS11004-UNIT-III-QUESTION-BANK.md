# CS11004 — Unit III Question Bank
## Elementary Combinatorics

> **Coverage:** Official CS11004 Unit III syllabus and Lessons 27–38 in the subject repository.  
> **Question provenance:** Questions in this bank are **ORIGINAL-PRACTICE** or **MOCK**. They are not claimed as exact textbook exercises, assignment questions or verified PYQs. Preserve and solve original tutorial/assignment questions separately.

---

## 1. Syllabus checklist

- [ ] Addition and multiplication principles; complementary counting
- [ ] Factorials, permutations and combinations
- [ ] Repeated objects and circular permutations
- [ ] Binomial theorem, coefficients and identities
- [ ] Generalized permutations/combinations; stars and bars
- [ ] Distributions into labelled boxes; restricted arrangements
- [ ] Stirling numbers of the second kind
- [ ] Pigeonhole and generalized pigeonhole principles
- [ ] Inclusion–exclusion for two and three sets
- [ ] Recurrence relations and modelling
- [ ] Linear recurrence relations with constant coefficients
- [ ] Ordinary generating functions and coefficient extraction
- [ ] Applications of generating functions
- [ ] Catalan numbers and applications
- [ ] Fibonacci numbers, identities and generating function

## 2. Formula and theorem sheet

### Counting principles

- Mutually exclusive alternatives: $m+n$.
- Successive independent stages: $n_1n_2\cdots n_k$.
- Complement: wanted = total − unwanted.
- Two-set inclusion–exclusion:
  $$
  |A\cup B|=|A|+|B|-|A\cap B|.
  $$
- Three-set inclusion–exclusion:
  $$
  \begin{aligned}
  |A\cup B\cup C|={}&|A|+|B|+|C|\\
  &-|A\cap B|-|A\cap C|-|B\cap C|\\
  &+|A\cap B\cap C|.
  \end{aligned}
  $$

### Permutations and combinations

$$n!=n(n-1)\cdots1,\qquad 0!=1.$$
$$P(n,r)=\frac{n!}{(n-r)!},\qquad C(n,r)=\frac{n!}{r!(n-r)!}.$$
$$P(n,r)=C(n,r)r!,\qquad C(n,r)=C(n,n-r).$$

- $n$ distinct objects in a row: $n!$.
- $r$ positions, $n$ choices each, repetition allowed: $n^r$.
- Repeated objects with multiplicities $n_1,\ldots,n_k$:
  $$
  \frac{n!}{n_1!\cdots n_k!}.
  $$
- $n$ distinct people around a round table, rotations equivalent: $(n-1)!$.

### Generalized selections and distributions

- Choose $r$ objects from $n$ types with repetition:
  $$
  C(n+r-1,r).
  $$
- Non-negative integer solutions of $x_1+\cdots+x_k=n$:
  $$
  C(n+k-1,k-1).
  $$
- Positive integer solutions (when $n\geq k$):
  $$
  C(n-1,k-1).
  $$
- $n$ distinct objects into $k$ labelled boxes, empty allowed: $k^n$.
- $n$ distinct objects into $k$ labelled non-empty boxes: $k!S(n,k)$.

### Binomial theorem and Stirling numbers

$$
(a+b)^n=\sum_{r=0}^{n}C(n,r)a^{n-r}b^r.
$$
$$C(n,r)=C(n-1,r-1)+C(n-1,r).$$
$$\sum_{r=0}^{n}C(n,r)=2^n,\qquad
\sum_{r=0}^{n}(-1)^rC(n,r)=0\quad(n\geq1).$$
$$\sum_{r=0}^{n}C(n,r)^2=C(2n,n).$$

$S(n,k)$ counts partitions of $n$ distinct elements into $k$ non-empty unlabelled blocks:
$$S(n,k)=kS(n-1,k)+S(n-1,k-1).$$
Boundary values: $S(0,0)=1$, $S(n,0)=0$ for $n>0$, and $S(n,1)=S(n,n)=1$ for $n\geq1$.

### Pigeonhole principle

If $N$ objects are placed in $k$ boxes, some box contains at least
$$\left\lceil\frac Nk\right\rceil$$
objects. The basic principle is the case $N>k$, guaranteeing at least two in one box.

### Recurrences

A recurrence needs initial conditions. For a second-order homogeneous linear recurrence
$$a_n=pa_{n-1}+qa_{n-2},$$
the characteristic equation is
$$r^2-pr-q=0.$$

- Distinct roots $r_1,r_2$: $a_n=Ar_1^n+Br_2^n$.
- Repeated root $r$: $a_n=(A+Bn)r^n$.
- Determine constants from the initial values and verify the result.

### Ordinary generating functions

$$A(x)=\sum_{n=0}^{\infty}a_nx^n.$$
$$\frac1{1-x}=1+x+x^2+\cdots,\qquad
\frac1{(1-x)^2}=1+2x+3x^2+\cdots.$$
$$\frac1{1-rx}=\sum_{n=0}^{\infty}r^nx^n.$$
For products, coefficient extraction uses convolution:
$$[x^n]A(x)B(x)=\sum_{j=0}^{n}a_jb_{n-j}.$$

### Catalan and Fibonacci numbers

$$C_0=1,\qquad C_n=\sum_{i=0}^{n-1}C_iC_{n-1-i}.$$
$$C_n=\frac1{n+1}C(2n,n).$$
First Catalan values: $1,1,2,5,14,42,\ldots$.

$$F_0=0,\quad F_1=1,\quad F_n=F_{n-1}+F_{n-2}.$$
$$F_0+F_1+\cdots+F_n=F_{n+2}-1.$$
$$F_0^2+F_1^2+\cdots+F_n^2=F_nF_{n+1}.$$
$$F(x)=\frac{x}{1-x-x^2}.$$

---

## 3. Worked examples

### Example 1 — Fundamental counting and complement

How many four-digit strings can be made from digits 0–9 if repetition is allowed and the first digit must be nonzero? How many contain at least one zero?

**Solution.** The first position has 9 choices and each remaining position has 10:
$$9\times10^3=9000.$$
Strings with no zero have 9 choices in every position, giving $9^4=6561$. Therefore strings with at least one zero:
$$9000-6561=2439.$$

### Example 2 — Permutation versus combination

From 9 students, choose a 3-person committee, then separately choose a president, secretary and treasurer.

**Solution.** An unranked committee has
$$C(9,3)=84$$
choices. Assigning three distinct roles has
$$P(9,3)=9\times8\times7=504$$
choices. Order/roles matter in the second task, not the first.

### Example 3 — Repeated letters and circular arrangements

Find the number of distinct arrangements of MISSISSIPPI, then the circular arrangements of 6 distinct people.

**Solution.** MISSISSIPPI has 11 letters with I four times, S four times, P twice and M once:
$$\frac{11!}{4!4!2!}=34650.$$
For 6 distinct people around a round table with rotations identified:
$$(6-1)!=120.$$

### Example 4 — Stars and bars

Find the number of non-negative integer solutions of $x+y+z+w=9$, then the number with all variables positive.

**Solution.** Non-negative solutions:
$$C(9+4-1,4-1)=C(12,3)=220.$$
For positive solutions, put one in each variable first. The remaining total is 5:
$$C(9-1,4-1)=C(8,3)=56.$$

### Example 5 — Stirling recurrence

Calculate $S(5,2)$.

**Solution.** Use $S(n,k)=kS(n-1,k)+S(n-1,k-1)$:
$$S(5,2)=2S(4,2)+S(4,1)=2(7)+1=15.$$
This counts partitions of five distinct objects into two non-empty unlabelled groups.

### Example 6 — Pigeonhole and inclusion–exclusion

Among 73 students, prove at least 7 share a birth month. Separately, 40 students study mathematics, 32 study computing and 18 study both. Find how many study at least one.

**Solution.** By generalized pigeonhole:
$$\left\lceil\frac{73}{12}\right\rceil=7.$$
For the two subjects:
$$40+32-18=54.$$

### Example 7 — Solve a linear recurrence

Solve $a_n=5a_{n-1}-6a_{n-2}$, with $a_0=2$ and $a_1=5$.

**Solution.** The characteristic equation is
$$r^2-5r+6=(r-2)(r-3)=0.$$
Thus $a_n=A2^n+B3^n$. Initial values give $A+B=2$ and $2A+3B=5$, so $A=B=1$:
$$\boxed{a_n=2^n+3^n}.$$

### Example 8 — Generating function and Catalan number

Find the OGF of $0,1,1,2,3,\ldots$ and calculate $C_5$.

**Solution.** The Fibonacci OGF is
$$F(x)=\frac{x}{1-x-x^2}.$$
For the fifth Catalan number:
$$C_5=\frac1{6}C(10,5)=\frac{252}{6}=42.$$

---

## 4. Original practice questions

### A. Counting principles, permutations and combinations

1. A student can choose one elective from 6 computing electives or 4 mathematics electives, with no overlap. How many choices?
2. A code has two letters followed by three digits. Repetition is allowed. How many codes?
3. How many 5-digit numbers can be formed using digits 0–9 if repetition is allowed?
4. How many 4-character strings can be formed from 7 symbols without repetition?
5. From 11 students, how many 4-person committees can be selected?
6. From 11 students, how many ways can president, secretary and treasurer be assigned?
7. Find the number of distinct arrangements of the letters in BALLOON.
8. How many circular arrangements are possible for 7 distinct people around a round table?
9. Find the number of 3-element selections from 5 types when repetition is allowed.
10. How many non-negative integer solutions satisfy $x_1+x_2+x_3+x_4=8$?
11. How many positive integer solutions satisfy $x+y+z+w=10$?
12. In how many ways can 5 distinct objects be distributed among 3 labelled boxes if empty boxes are allowed?

### B. Binomial coefficients, Stirling numbers and pigeonhole

13. Expand $(x+2)^4$.
14. Find the coefficient of $x^3$ in $(2x-1)^5$.
15. Find the sixth term of $(a+b)^8$.
16. Evaluate $C(10,4)$ and state the symmetry identity used.
17. Evaluate $\sum_{r=0}^{6}C(6,r)$.
18. Find $S(4,2)$ and $S(5,2)$ using the Stirling recurrence.
19. How many ways can 5 distinct objects be placed into 3 labelled non-empty boxes?
20. Prove that among 31 integers, at least 3 have the same remainder when divided by 10.
21. What minimum number of students guarantees that at least 4 share one of the 7 days of the week as their birth weekday?
22. In a group of 60 people, 35 like tea, 28 like coffee and 12 like both. How many like neither?
23. Of 100 students, 55 take course A, 48 take course B, 40 take course C, 20 take A and B, 18 take A and C, 15 take B and C, and 8 take all three. How many take at least one course?

### C. Recurrences and generating functions

24. Find the first five terms of $a_0=3$, $a_n=2a_{n-1}+1$.
25. State the order and classify $a_n=4a_{n-1}-4a_{n-2}+n$ as homogeneous or non-homogeneous.
26. Solve $a_n=3a_{n-1}-2a_{n-2}$, $a_0=1$, $a_1=2$.
27. Solve $a_n=6a_{n-1}-9a_{n-2}$, $a_0=2$, $a_1=9$.
28. Find the OGF of $2,2,2,2,\ldots$.
29. Find the first four terms of the sequence represented by $1/(1-3x)$.
30. Find $[x^4](1+x+x^2)(1+x^2+x^4+\cdots)$.
31. Use a generating function or stars-and-bars to count non-negative solutions of $a+b+c=5$.
32. How many ways can total 5 be made using any number of indistinguishable objects of value 1 and value 2?

### D. Catalan and Fibonacci numbers

33. Calculate $C_4$ using the closed formula.
34. Use the Catalan recurrence to calculate $C_3$.
35. How many full parenthesisations are possible for 6 ordered factors?
36. Find $F_8$ using the recurrence.
37. Evaluate $F_0+F_1+\cdots+F_6$ using the sum identity.
38. State the OGF of Fibonacci numbers under the convention $F_0=0,F_1=1$.
39. Which Fibonacci indices from 1 through 12 give even terms?
40. Explain why the number of balanced-parentheses strings with $n$ pairs is $C_n$.

---

## 5. Detailed answer key

1. $6+4=10$.
2. $26^2\times10^3=676000$.
3. $9\times10^4=90000$.
4. $P(7,4)=7\times6\times5\times4=840$.
5. $C(11,4)=330$.
6. $P(11,3)=11\times10\times9=990$.
7. BALLOON has 7 letters, L twice and O twice: $7!/(2!2!)=1260$.
8. $(7-1)!=720$.
9. $C(5+3-1,3)=C(7,3)=35$.
10. $C(8+4-1,3)=C(11,3)=165$.
11. $C(10-1,4-1)=C(9,3)=84$.
12. $3^5=243$.
13. $x^4+8x^3+24x^2+32x+16$.
14. General term $C(5,r)(2x)^{5-r}(-1)^r$. For $x^3$, $r=2$: $C(5,2)2^3=80$.
15. Sixth term means $r=5$: $C(8,5)a^3b^5=56a^3b^5$.
16. $C(10,4)=210$; symmetry $C(n,r)=C(n,n-r)$.
17. $2^6=64$.
18. $S(4,2)=2S(3,2)+S(3,1)=7$; $S(5,2)=2(7)+1=15$.
19. $3!S(5,3)$. Since $S(5,3)=25$, the answer is $6\times25=150$.
20. The 10 possible remainders are boxes. $\lceil31/10\rceil=4$, so in fact at least 4 share a remainder; hence at least 3 is guaranteed.
21. Need $7(4-1)+1=22$ students. With 21, four in each weekday could not be guaranteed; 22 forces one weekday to contain at least 4.
22. At least one: $35+28-12=51$. Neither: $60-51=9$.
23. Inclusion–exclusion gives $55+48+40-20-18-15+8=98$.
24. Terms: $a_0=3$, $a_1=7$, $a_2=15$, $a_3=31$, $a_4=63$.
25. Second order; non-homogeneous because of the forcing term $n$.
26. Characteristic equation $r^2-3r+2=0$, roots 1 and 2. $a_n=A+B2^n$. From $A+B=1$, $A+2B=2$, obtain $A=B=1$. Thus $a_n=1+2^n$.
27. Characteristic equation $(r-3)^2=0$. $a_n=(A+Bn)3^n$. $a_0=2$ gives $A=2$; $a_1=9$ gives $(2+B)3=9$, so $B=1$. Thus $a_n=(2+n)3^n$.
28. $2/(1-x)$.
29. $1+3x+9x^2+27x^3+\cdots$, so first four coefficients are $1,3,9,27$.
30. Coefficient contributions: $x^0\cdot x^4$, $x^2\cdot x^2$; total 2.
31. $C(5+3-1,3-1)=C(7,2)=21$.
32. Solve $a+2b=5$ in non-negative integers: $(a,b)=(5,0),(3,1),(1,2)$, so 3 ways.
33. $C_4=\frac15C(8,4)=14$.
34. $C_3=C_0C_2+C_1C_1+C_2C_0=2+1+2=5$.
35. $C_{6-1}=C_5=42$.
36. $F_0$ to $F_8$: $0,1,1,2,3,5,8,13,21$; answer 21.
37. $F_8-1=21-1=20$.
38. $F(x)=x/(1-x-x^2)$.
39. Indices 3, 6, 9 and 12; every third Fibonacci term is even.
40. Balanced strings correspond to valid nested structures: each opening bracket is paired with a later closing bracket, and each valid string splits uniquely into an initial matched pair enclosing one balanced string and a remaining balanced string. This gives the Catalan recurrence.

---

## 6. 50-mark mock examination

**Suggested time:** 90 minutes. **Total:** 50 marks. Questions are original mock questions, not a claimed past paper.

### Section A — Short answer (5 × 2 = 10)

1. State the multiplication principle. (2)
2. Define $P(n,r)$ and $C(n,r)$. (2)
3. State the generalized pigeonhole principle. (2)
4. Define an ordinary generating function. (2)
5. Write the recurrence and initial values for Fibonacci numbers. (2)

### Section B — Medium answer (4 × 5 = 20)

6. From 10 students, count (a) 3-person committees and (b) assignments of president, secretary and treasurer. Explain why the methods differ. (5)
7. Find the coefficient of $x^4$ in $(2x-1)^6$ and state the general-term method. (5)
8. Use the Stirling recurrence to find $S(5,2)$, then find the number of distributions of 5 distinct objects into 2 labelled non-empty boxes. (5)
9. Solve $a_n=4a_{n-1}-3a_{n-2}$, $a_0=2$, $a_1=5$. (5)

### Section C — Long answer (2 × 10 = 20)

10. (a) Find the number of non-negative integer solutions of $x+y+z+w=9$. (3) (b) Find the number of positive solutions. (2) (c) Explain the stars-and-bars reasoning. (2) (d) If 73 objects are placed into 12 boxes, state the guaranteed minimum in one box. (3)
11. (a) Calculate $C_5$ using the closed formula. (3) (b) State the Fibonacci OGF and find $F_7$. (3) (c) Use inclusion–exclusion: 45 students study A, 38 study B and 17 study both. Find how many study at least one. (2) (d) State the two-set inclusion–exclusion identity. (2)

### Mock answer outline

1. For successive stages, multiply the number of choices at each stage.
2. $P(n,r)=n!/(n-r)!$; $C(n,r)=n!/[r!(n-r)!]$.
3. $N$ objects in $k$ boxes force at least $\lceil N/k\rceil$ in one box.
4. $A(x)=\sum_{n\geq0}a_nx^n$.
5. $F_0=0,F_1=1,F_n=F_{n-1}+F_{n-2}$ for $n\geq2$.
6. $C(10,3)=120$; $P(10,3)=720$. Roles distinguish order.
7. General term $C(6,r)(2x)^{6-r}(-1)^r$. For $x^4$, $r=2$: $C(6,2)2^4=240$.
8. $S(5,2)=15$; labelled non-empty boxes: $2!S(5,2)=30$.
9. Characteristic equation $r^2-4r+3=0$, roots 1 and 3. $a_n=A+B3^n$. $A+B=2$, $A+3B=5$, giving $A=1,B=1$. Hence $a_n=1+3^n$.
10. (a) $C(12,3)=220$. (b) $C(8,3)=56$. (c) Represent objects by stars and separators by 3 bars; choose bar positions among 12. For positive solutions allocate one to each variable first. (d) $\lceil73/12\rceil=7$.
11. (a) $C_5=\frac16C(10,5)=42$. (b) $F(x)=x/(1-x-x^2)$; $F_7=13$. (c) $45+38-17=66$. (d) $|A\cup B|=|A|+|B|-|A\cap B|$.

---

## 7. Common mistakes to avoid

1. Using addition for successive stages or multiplication for mutually exclusive alternatives.
2. Forgetting whether repetition is allowed or whether leading zero is permitted.
3. Using permutations when order does not matter, or combinations when roles are distinct.
4. Forgetting repeated-letter factorials or the circular-rotation convention.
5. Using the wrong index for a binomial term: term $r+1$ corresponds to index $r$.
6. Treating Stirling groups as labelled; multiply by $k!$ only when assigning labels to non-empty groups.
7. Applying pigeonhole without clearly identifying objects and boxes.
8. Forgetting the triple intersection in three-set inclusion–exclusion.
9. Giving a recurrence without initial conditions.
10. Using the distinct-root solution form for a repeated characteristic root.
11. Confusing the coefficient of $x^n$ with the $(n+1)$th sequence term.
12. Using $C_n$ instead of $C_{m-1}$ for $m$ ordered factors.
13. Mixing Fibonacci indexing conventions.

## 8. Readiness tracker

- [ ] I can identify addition, multiplication and complementary counting situations.
- [ ] I can distinguish permutations, combinations and repeated selections.
- [ ] I can solve stars-and-bars and distribution problems.
- [ ] I can expand binomials and extract a specified coefficient.
- [ ] I can calculate Stirling numbers using their recurrence.
- [ ] I can apply basic and generalized pigeonhole principles.
- [ ] I can solve two-set and three-set inclusion–exclusion problems.
- [ ] I can form and classify recurrence relations.
- [ ] I can solve second-order recurrences with distinct and repeated roots.
- [ ] I can construct an OGF and extract coefficients.
- [ ] I can model a restricted counting problem with generating functions.
- [ ] I can calculate Catalan and Fibonacci terms and use their identities.

**Completion standard:** Attempt the 40 practice questions without the key, write complete reasoning for counting proofs, and sit the mock under timed conditions. Record every incorrect method choice or indexing error for revision.
