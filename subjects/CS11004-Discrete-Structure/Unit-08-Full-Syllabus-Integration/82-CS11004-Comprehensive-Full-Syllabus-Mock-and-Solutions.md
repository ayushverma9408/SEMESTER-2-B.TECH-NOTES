# Lesson 82 — CS11004 Comprehensive Full-Syllabus Mock and Solutions

<small>Supplementary examination simulation · 60 marks · Suggested time: 2 hours</small>

## Instructions

- Attempt the paper before reading the solutions.
- Show reasoning, not only final answers.
- State conditions before applying CRT, modular inverses or divisibility theorems.
- All questions are compulsory in this practice mock.

## Section A — Short answers (10 × 2 = 20 marks)

**Q1.** Write the negation of \(\forall x\in A\,P(x)\).

**Q2.** State the three properties of an equivalence relation.

**Q3.** How many functions are there from a 3-element set to a 4-element set?

**Q4.** State the number of ways to choose 3 objects from 8 when order does not matter.

**Q5.** Find \(S(4,2)\).

**Q6.** Write the characteristic equation of \(a_n=5a_{n-1}-6a_{n-2}\).

**Q7.** Classify \((\mathbb Z,+)\).

**Q8.** State the condition for a nonzero residue a to have an inverse modulo m.

**Q9.** Find \(\gcd(84,30)\).

**Q10.** State the solvability condition for \(ax+by=c\) in integers.

## Section B — Worked problems (5 × 4 = 20 marks)

**Q11.** Prove by induction:
\[
1+2+\cdots+n=\frac{n(n+1)}2.
\]

**Q12.** In a class of 100, 60 study mathematics, 45 study computing and 25 study both. Find the number studying neither.

**Q13.** Determine whether \(f:\mathbb R\to\mathbb R\), \(f(x)=4x+7\), is bijective and find its inverse.

**Q14.** Solve \(12x\equiv18\pmod{30}\).

**Q15.** Solve the recurrence \(a_n=5a_{n-1}-6a_{n-2}\), \(a_0=2,a_1=5\).

## Section C — Long problems (2 × 10 = 20 marks)

**Q16.** Solve the simultaneous congruences:
\[
x\equiv2\pmod3,\quad x\equiv3\pmod5,\quad x\equiv2\pmod7.
\]
Explain why the solution is unique modulo 105.

**Q17.** Let \(S=\{1,2,3,6\}\) and define \(aRb\) iff a divides b.
1. Show R is a partial order.
2. Draw or describe its Hasse diagram.
3. Identify the least and greatest elements.
4. Explain why it is not an equivalence relation.

---

# Complete solutions and marking checkpoints

## Section A

**A1.**
\[
\exists x\in A:\neg P(x).
\]

**A2.** Reflexive, symmetric and transitive.

**A3.** \(4^3=64\).

**A4.**
\[
\binom83=\frac{8!}{3!5!}=56.
\]

**A5.** \(S(4,2)=7\).

**A6.** \(r^2-5r+6=0\).

**A7.** Abelian group; identity 0 and inverse of a is −a.

**A8.** \(\gcd(a,m)=1\).

**A9.** Euclidean algorithm: \(84=2(30)+24\), \(30=1(24)+6\), \(24=4(6)\). GCD = 6.

**A10.** Integer solutions exist iff \(\gcd(a,b)\mid c\).

## Section B

**A11. Induction**

Base n=1:
\[
1=\frac{1(2)}2.
\]
Assume \(1+\cdots+k=k(k+1)/2\). Then:
\[
1+\cdots+k+(k+1)
=\frac{k(k+1)}2+(k+1)
=\frac{(k+1)(k+2)}2.
\]
Thus the statement holds for all positive integers n.

**A12. Inclusion–exclusion**

Number studying at least one:
\[
60+45-25=80.
\]
Neither:
\[
100-80=20.
\]

**A13. Bijection**

Injective: if \(4x_1+7=4x_2+7\), then \(x_1=x_2\).

Surjective: for arbitrary \(y\in\mathbb R\), choose \(x=(y-7)/4\). Then \(f(x)=y\).

Therefore f is bijective and:
\[
f^{-1}(y)=\frac{y-7}{4}.
\]

**A14. Linear congruence**

\(\gcd(12,30)=6\), and 6 divides 18, so solutions exist. Divide by 6:
\[
2x\equiv3\pmod5.
\]
The inverse of 2 modulo 5 is 3:
\[
x\equiv9\equiv4\pmod5.
\]
There are six solutions modulo 30:
\[
x\equiv4,9,14,19,24,29\pmod{30}.
\]

**A15. Recurrence**

Characteristic equation:
\[
r^2-5r+6=0=(r-2)(r-3).
\]
Thus \(a_n=A2^n+B3^n\). Initial conditions:
\[
A+B=2,\quad 2A+3B=5.
\]
Subtract twice the first equation from the second: \(B=1\), so A=1. Therefore:
\[
\boxed{a_n=2^n+3^n}.
\]

## Section C

**A16. Chinese Remainder Theorem**

The moduli 3, 5 and 7 are pairwise coprime, so the CRT guarantees exactly one residue class modulo:
\[
3\cdot5\cdot7=105.
\]
From \(x\equiv2\pmod3\), write \(x=2+3k\). The second congruence gives:
\[
2+3k\equiv3\pmod5
\Rightarrow3k\equiv1\pmod5
\Rightarrow k\equiv2\pmod5.
\]
Write \(k=2+5t\), so \(x=8+15t\). Apply the third congruence:
\[
8+15t\equiv2\pmod7
\Rightarrow1+t\equiv2\pmod7
\Rightarrow t\equiv1\pmod7.
\]
Thus:
\[
\boxed{x\equiv23\pmod{105}}.
\]
Check: 23 leaves remainders 2, 3 and 2 on division by 3, 5 and 7.

**A17. Divisibility poset**

1. Reflexive: every positive integer divides itself. Antisymmetric: if a divides b and b divides a for positive integers, then a=b. Transitive: if a divides b and b divides c, then a divides c. Hence R is a partial order.
2. Hasse diagram cover relations: \(1\prec2\), \(1\prec3\), \(2\prec6\), \(3\prec6\). Place 1 at the bottom, 2 and 3 in the middle, and 6 at the top.
3. Least element = 1, because 1 divides every element. Greatest element = 6, because every listed element divides 6.
4. It is not an equivalence relation because it is not symmetric: 2 divides 6, but 6 does not divide 2.

## Final audit checklist

- Quantifier negation: switch \(\forall\) and \(\exists\), then negate the predicate.
- Induction: write the hypothesis and explicitly derive the next case.
- Inclusion–exclusion: subtract intersections once after adding individual set sizes.
- Bijection: prove injectivity and surjectivity separately.
- Linear congruence: check the GCD condition before reducing.
- CRT: verify pairwise coprimality (or compatibility for non-coprime moduli).
- Recurrence: use the initial values to solve for all constants.
- Poset: distinguish partial order from equivalence relation.

**Mock complete: 60 marks.**