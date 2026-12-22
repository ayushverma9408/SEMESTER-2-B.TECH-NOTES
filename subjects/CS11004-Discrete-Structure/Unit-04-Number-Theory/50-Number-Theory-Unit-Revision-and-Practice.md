# Lesson 50 — Number Theory: Unit Revision and Practice

This final lesson is a **revision and self-assessment sheet** for Unit IV. It is a study aid, not a new syllabus topic.

## 1. Unit map

| Topic | Main idea / formula |
|---|---|
| Divisibility | $a\\mid b$ means $b=ak$ for some integer $k$ |
| Division algorithm | $a=bq+r$, with $0\\le r<|b|$ for $b\\ne0$ |
| Modular arithmetic | $a\\equiv b\\pmod n$ iff $n\\mid(a-b)$ |
| Prime factorisation | Every integer greater than 1 has a unique prime factorisation, apart from order |
| GCD | Greatest positive common divisor |
| Euclid | $\\gcd(a,b)=\\gcd(b,a\\bmod b)$ for positive inputs |
| Bézout | $ax+by=\\gcd(a,b)$ for some integers $x,y$ |
| Modular inverse | Exists iff $\\gcd(a,n)=1$ |
| Fermat | If $p$ is prime and $p\\nmid a$, then $a^{p-1}\\equiv1\\pmod p$ |
| CRT | Pairwise coprime moduli give a unique solution modulo their product |

## 2. Formula and condition checklist

Do not memorise a formula without its conditions.

- **Euclidean algorithm:** repeatedly replace $(a,b)$ by $(b,r)$, where $a=bq+r$.
- **Linear congruence:** $ax\\equiv b\\pmod n$ is solvable iff $\\gcd(a,n)\\mid b$.
- **Modular inverse:** $a^{-1}\\pmod n$ exists iff $\\gcd(a,n)=1$.
- **Fermat:** modulus must be prime; the form $a^{p-1}\\equiv1$ also needs $p\\nmid a$.
- **CRT:** the standard product-modulus statement requires pairwise coprime moduli.

## 3. Short-answer revision

1. What is a prime number?
2. What does it mean for two integers to be coprime?
3. State the division algorithm.
4. Define congruence modulo $n$.
5. What is a modular inverse?
6. State Bézout's identity.
7. State Fermat's Little Theorem.
8. State the Chinese Remainder Theorem.

## 4. Problem-solving practice

**Q1.** Find the prime factorisation of 360.

**Q2.** Find $\\gcd(867,255)$ using Euclid's algorithm.

**Q3.** Express $\\gcd(84,30)$ as a linear combination.

**Q4.** Find the inverse of 9 modulo 26.

**Q5.** Solve $6x\\equiv8\\pmod{14}$.

**Q6.** Find $5^{100}\\bmod11$.

**Q7.** Solve $x\\equiv1\\pmod4$ and $x\\equiv2\\pmod5$.

**Q8.** Does $x\\equiv0\\pmod6$, $x\\equiv1\\pmod9$ have a solution? Explain.

## 5. Answer key with brief reasoning

**A1.** $360=2^3\\cdot3^2\\cdot5$.

**A2.** $867=255(3)+102$, $255=102(2)+51$, $102=51(2)$. GCD = 51.

**A3.** $84=30(2)+24$, $30=24+6$, so $6=30-(84-2(30))=-84+3(30)$.

**A4.** 3, because $9\\cdot3=27\\equiv1\\pmod{26}$.

**A5.** GCD is 2, which divides 8. Divide by 2: $3x\\equiv4\\pmod7$. Inverse of 3 is 5, so $x\\equiv20\\equiv6\\pmod7$. Solutions modulo 14: $x\\equiv6,13$.

**A6.** Since $5^{10}\\equiv1\\pmod{11}$, $5^{100}\\equiv1\\pmod{11}$.

**A7.** 17 satisfies both, so $x\\equiv17\\pmod{20}$.

**A8.** No. The GCD of 6 and 9 is 3, but 3 does not divide the difference $1-0$.

## 6. Common exam errors to avoid

- Confusing a prime with a coprime pair.
- Forgetting the remainder restriction in the division algorithm.
- Using Fermat's theorem with a composite modulus.
- Cancelling a factor in a congruence without checking the GCD.
- Giving only one solution when several incongruent solutions exist.
- Applying the pairwise-coprime CRT formula to incompatible non-coprime moduli.
- Omitting verification after solving a congruence system.

## 7. Suggested 60-minute self-test

| Time | Task |
|---:|---|
| 10 min | Definitions and theorem statements |
| 15 min | GCD and extended Euclid |
| 15 min | Linear congruences and inverses |
| 10 min | Fermat power reduction |
| 10 min | CRT system and verification |

Try the questions without looking at the answer key first. After checking, redo every question where the condition or method was incorrect.

## 8. Final checklist

- [ ] I can perform prime factorisation.
- [ ] I can use the Euclidean algorithm.
- [ ] I can find Bézout coefficients.
- [ ] I know when a modular inverse exists.
- [ ] I can solve a linear congruence and list all solutions.
- [ ] I can apply Fermat's Little Theorem with the correct conditions.
- [ ] I can solve a compatible CRT system.
- [ ] I can verify answers in the original equations.

**Unit IV complete:** The official topic sequence is covered in Lessons 39–48. Lessons 49–50 are additional revision support.
