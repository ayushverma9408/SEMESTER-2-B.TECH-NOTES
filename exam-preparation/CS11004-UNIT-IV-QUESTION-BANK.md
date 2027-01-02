# CS11004 — Unit IV Question Bank
## Number Theory

> **Coverage:** Official CS11004 Unit IV syllabus and Lessons 39–50 in the subject repository. Lessons 39–48 establish the topic sequence; Lessons 49–50 provide integrated revision.  
> **Question provenance:** The questions below are **ORIGINAL-PRACTICE** or **MOCK**. They are not claimed as exact textbook exercises, assignment questions or verified PYQs. Cryptography is treated as mathematical theory and classroom illustration, not as instructions for building or deploying a security system.

---

## 1. Syllabus checklist

- [ ] Divisibility and integer properties
- [ ] Division algorithm and quotient/remainder representation
- [ ] Modular arithmetic and congruence properties
- [ ] Integer representations in positional bases
- [ ] Prime numbers, factorisation and Fundamental Theorem of Arithmetic
- [ ] Greatest common divisor and Euclidean algorithm
- [ ] Extended Euclidean algorithm and Bézout's identity
- [ ] Modular inverses and linear congruences
- [ ] Fermat's Little Theorem
- [ ] Chinese Remainder Theorem
- [ ] Number-theory concepts in cryptography

## 2. Formula and theorem sheet

### Divisibility and division algorithm

- $a\mid b$ iff $b=ak$ for some $k\in\mathbb Z$ and $a\ne0$.
- If $a\mid b$ and $a\mid c$, then $a\mid (mb+nc)$ for all integers $m,n$.
- For integer $a$ and positive integer $d$, there are unique $q,r$ such that
  $$a=dq+r,\qquad 0\le r<d.$$

### Modular arithmetic

$$a\equiv b\pmod n\iff n\mid(a-b).$$

If $a\equiv b\pmod n$ and $c\equiv d\pmod n$, then:
$$a+c\equiv b+d\pmod n,$$
$$a-c\equiv b-d\pmod n,$$
$$ac\equiv bd\pmod n.$$

Cancellation requires care. If $ac\equiv bc\pmod n$ and $\gcd(c,n)=1$, then $a\equiv b\pmod n$.

### Positional representation

$$(a_ka_{k-1}\ldots a_0)_b=\sum_{i=0}^{k}a_ib^i,$$
where every digit satisfies $0\le a_i<b$.

Decimal-to-base-$b$ conversion: repeatedly divide by $b$ and read remainders from bottom to top. Base-$b$-to-decimal conversion: expand using powers of $b$.

### Primes and factorisation

- A prime is an integer greater than 1 with exactly two positive divisors.
- 1 is neither prime nor composite.
- Every integer greater than 1 has a unique prime factorisation, apart from order.
- To test $n>1$ for primality, it is sufficient to test prime divisors up to $\sqrt n$.

### GCD and Bézout

If $a=bq+r$, then
$$\gcd(a,b)=\gcd(b,r).$$
The last non-zero remainder in the Euclidean algorithm is the GCD.

**Bézout's identity:** for integers $a,b$, not both zero, there exist integers $x,y$ such that
$$ax+by=\gcd(a,b).$$

A modular inverse $a^{-1}\pmod n$ exists iff $\gcd(a,n)=1$.

### Linear congruences

The congruence
$$ax\equiv b\pmod n$$
has a solution iff $d=\gcd(a,n)$ divides $b$.

If solvable, divide by $d$ to obtain one reduced congruence modulo $n/d$. There are exactly $d$ incongruent solutions modulo the original $n$.

### Fermat's Little Theorem

For prime $p$:
$$a^p\equiv a\pmod p\quad\text{for every integer }a.$$
If $p\nmid a$, then
$$a^{p-1}\equiv1\pmod p.$$
For prime $p$ and $p\nmid a$, an inverse is
$$a^{-1}\equiv a^{p-2}\pmod p.$$

### Chinese Remainder Theorem

If $n_1,\ldots,n_k$ are pairwise coprime, the system
$$x\equiv a_i\pmod{n_i}$$
has a solution unique modulo $N=n_1\cdots n_k$.

For two possibly non-coprime moduli, the system
$$x\equiv a\pmod m,\qquad x\equiv b\pmod n$$
is solvable iff $\gcd(m,n)\mid(a-b)$.

### Cryptography concepts

For distinct primes $p,q$, the classroom RSA relationships include
$$n=pq,\qquad \varphi(n)=(p-1)(q-1).$$
An exponent $e$ has an inverse modulo $\varphi(n)$ precisely when
$$\gcd(e,\varphi(n))=1.$$
This is a conceptual mathematical connection only; toy parameters are not secure.

---

## 3. Worked examples

### Example 1 — Division algorithm with a negative integer

Express $-47$ in the form $9q+r$, where $0\le r<9$.

**Solution.** We need a non-negative remainder smaller than 9:
$$-47=9(-6)+7.$$
Thus $q=-6$ and $r=7$. The remainder is not $-2$ because the required remainder range is $0\le r<9$.

### Example 2 — Prime factorisation and GCD

Find the prime factorisations of 360 and 252, then find their GCD.

**Solution.**
$$360=2^3\cdot3^2\cdot5,\qquad252=2^2\cdot3^2\cdot7.$$
Take the smaller exponent of each common prime:
$$\gcd(360,252)=2^2\cdot3^2=36.$$

### Example 3 — Euclidean algorithm and Bézout identity

Find $\gcd(252,105)$ and express it as a linear combination.

**Solution.**
$$252=2(105)+42,$$
$$105=2(42)+21,$$
$$42=2(21)+0.$$
Hence the GCD is 21. Back-substitute:
$$21=105-2(42)=105-2(252-2(105))$$
$$=5(105)-2(252).$$
So $21=-2(252)+5(105)$.

### Example 4 — Modular inverse

Find the inverse of 7 modulo 26.

**Solution.**
$$26=3(7)+5,\quad7=1(5)+2,\quad5=2(2)+1.$$
Back-substitution gives
$$1=3(26)-11(7).$$
Thus $-11$ is an inverse of 7 modulo 26, and
$$7^{-1}\equiv-11\equiv15\pmod{26}.$$
Check: $7(15)=105\equiv1\pmod{26}$.

### Example 5 — Linear congruence with multiple solutions

Solve $8x\equiv12\pmod{20}$.

**Solution.** First, $d=\gcd(8,20)=4$ and $4\mid12$, so solutions exist. Divide by 4:
$$2x\equiv3\pmod5.$$
The inverse of 2 modulo 5 is 3:
$$x\equiv9\equiv4\pmod5.$$
There are 4 solutions modulo 20:
$$\boxed{x\equiv4,9,14,19\pmod{20}}.$$

### Example 6 — Fermat's Little Theorem

Find $3^{100}$ modulo 7.

**Solution.** Since 7 is prime and $7\nmid3$, FLT gives $3^6\equiv1\pmod7$. Since $100=6(16)+4$,
$$3^{100}\equiv3^4=81\equiv4\pmod7.$$

### Example 7 — Chinese Remainder Theorem

Solve
$$x\equiv2\pmod3,\quad x\equiv3\pmod5,\quad x\equiv2\pmod7.$$

**Solution.** The moduli are pairwise coprime and their product is 105. Checking numbers congruent to 2 modulo 3, the value 23 leaves remainder 3 modulo 5 and remainder 2 modulo 7. Therefore
$$\boxed{x\equiv23\pmod{105}}.$$
All solutions are $x=23+105k$, $k\in\mathbb Z$.

### Example 8 — Base conversion and a cryptography concept

Convert $(101101)_2$ to decimal. Then, for distinct primes $p=3,q=7$, calculate the classroom value of $\varphi(pq)$.

**Solution.**
$$ (101101)_2=32+8+4+1=45.$$
Also,
$$\varphi(21)=(3-1)(7-1)=12.$$
The totient calculation illustrates a number-theory ingredient in public-key cryptography; it is not a secure parameter choice.

---

## 4. Original practice questions

### A. Divisibility, modular arithmetic and representations

1. Determine whether $7\mid203$ and justify using the integer-multiple definition.
2. Express $-53$ as $8q+r$, where $0\le r<8$.
3. Prove that if $d\mid a$ and $d\mid b$, then $d\mid(5a-3b)$.
4. Determine whether $145\equiv25\pmod{12}$.
5. Find the remainder when $347+589$ is divided by 11.
6. Find the remainder when $37\times46$ is divided by 9.
7. Explain why cancellation of a factor in a congruence needs a coprimality condition.
8. Convert $(110101)_2$ to decimal.
9. Convert $(45)_{10}$ to binary.
10. Convert $(234)_5$ to decimal.

### B. Primes, GCD and extended Euclid

11. State the Fundamental Theorem of Arithmetic.
12. Find the prime factorisation of 756.
13. Determine whether 143 is prime, showing the square-root test.
14. Find all primes not exceeding 30 using the Sieve of Eratosthenes.
15. Find $\gcd(414,662)$ using the Euclidean algorithm.
16. Determine whether 35 and 64 are coprime.
17. Express $\gcd(84,30)$ as a linear combination of 84 and 30.
18. Find integers $x,y$ such that $35x+12y=1$.
19. Find the inverse of 9 modulo 26, or explain why it does not exist.
20. State and explain why the Euclidean algorithm terminates.

### C. Congruences and Fermat's Little Theorem

21. Solve $5x\equiv3\pmod{11}$.
22. Solve $6x\equiv8\pmod{14}$ and list all incongruent solutions modulo 14.
23. Determine whether $4x\equiv3\pmod{10}$ is solvable.
24. Find $2^{50}$ modulo 13 using FLT.
25. Find $5^{100}$ modulo 11 using FLT.
26. Find the inverse of 6 modulo 17 using a suitable theorem or Bézout's identity.
27. State both standard forms of Fermat's Little Theorem and their conditions.
28. Explain why FLT cannot be applied with modulus 15 in the same way as with a prime modulus.

### D. Chinese Remainder Theorem and applications

29. Solve $x\equiv1\pmod2$, $x\equiv2\pmod3$.
30. Solve $x\equiv2\pmod3$, $x\equiv1\pmod4$.
31. Solve $x\equiv1\pmod3$, $x\equiv2\pmod5$, $x\equiv3\pmod7$.
32. Determine whether $x\equiv0\pmod6$, $x\equiv1\pmod9$ has a solution.
33. Solve $x\equiv1\pmod4$, $x\equiv3\pmod6$, if possible.
34. State the uniqueness conclusion in the Chinese Remainder Theorem.
35. Explain the role of a modular inverse in the constructive CRT method.
36. For distinct primes $p=5,q=11$, calculate $n=pq$ and $\varphi(n)$.
37. Explain why $\gcd(e,\varphi(n))=1$ is required in the classroom RSA construction.
38. Explain, at a conceptual level, why modular exponentiation is useful when working with large powers.
39. Identify which number-theory topics are used in a public-key cryptography example: primes, GCD, modular inverse, congruences and modular powers.
40. Explain why small classroom cryptography parameters should not be used to protect real information.

---

## 5. Detailed answer key

1. Yes: $203=7(29)$, so $7\mid203$.
2. $-53=8(-7)+3$, so $q=-7,r=3$.
3. Write $a=dm,b=dn$. Then $5a-3b=d(5m-3n)$, so it is divisible by $d$.
4. Yes, since $145-25=120=12(10)$.
5. $347\equiv6$ and $589\equiv6\pmod{11}$; sum $12\equiv1$. Remainder 1.
6. $37\equiv1$ and $46\equiv1\pmod9$; product remainder 1.
7. Cancelling $c$ from $ac\equiv bc\pmod n$ is valid when $c$ has an inverse modulo $n$, which is equivalent to $\gcd(c,n)=1$.
8. $32+16+4+1=53$.
9. Repeated division gives $(101101)_2$.
10. $2(25)+3(5)+4=69$.
11. Every integer greater than 1 is a product of primes, uniquely apart from the order of factors.
12. $756=2^2\cdot3^3\cdot7$.
13. $\sqrt{143}\approx11.96$. Check primes 2, 3, 5, 7 and 11. Since $143=11\cdot13$, it is composite.
14. $2,3,5,7,11,13,17,19,23,29$.
15. $662=414+248$; $414=248+166$; $248=166+82$; $166=2(82)+2$; $82=41(2)$. GCD = 2.
16. Yes, $\gcd(35,64)=1$.
17. $84=2(30)+24$, $30=24+6$, so $6=30-(84-2(30))=-84+3(30)$.
18. $35=2(12)+11$, $12=11+1$, so $1=12-11=3(12)-35$. Thus $x=-1,y=3$.
19. It exists because $\gcd(9,26)=1$. Since $9(3)=27\equiv1\pmod{26}$, the inverse is 3.
20. Each non-zero remainder is a non-negative integer smaller than the preceding divisor. The decreasing sequence must reach zero; the last non-zero remainder is the GCD.
21. Inverse of 5 modulo 11 is 9. Thus $x\equiv27\equiv5\pmod{11}$.
22. $d=\gcd(6,14)=2$ divides 8. Divide by 2: $3x\equiv4\pmod7$. Inverse of 3 is 5, so $x\equiv20\equiv6\pmod7$. Modulo 14 the two solutions are $x\equiv6,13$.
23. No. $\gcd(4,10)=2$ does not divide 3.
24. $2^{12}\equiv1\pmod{13}$ and $50=12(4)+2$, so $2^{50}\equiv2^2=4\pmod{13}$.
25. $5^{10}\equiv1\pmod{11}$ and 100 is a multiple of 10, so the remainder is 1.
26. $17=2(6)+5$, $6=1(5)+1$, so $1=3(6)-17$. Hence $6^{-1}\equiv3\pmod{17}$.
27. For prime $p$, $a^p\equiv a\pmod p$ for all integers $a$. If additionally $p\nmid a$, then $a^{p-1}\equiv1\pmod p$.
28. The theorem's modulus must be prime. Since 15 is composite, the stated prime-modulus conclusion is not guaranteed.
29. $x=5$ satisfies both; $x\equiv5\pmod6$.
30. $x=10$ satisfies both; $x\equiv10\pmod{12}$.
31. $x=8$ satisfies all three; the product modulus is 105, so $x\equiv8\pmod{105}$.
32. No. $\gcd(6,9)=3$ does not divide the difference 1.
33. Yes. $\gcd(4,6)=2$ divides $3-1=2$. Testing gives $x\equiv9\pmod{12}$.
34. For pairwise coprime moduli, the solution is unique modulo the product of all moduli.
35. It allows each partial term to be made congruent to 1 for one modulus and 0 for the others, then combines the residue conditions.
36. $n=55$ and $\varphi(n)=(5-1)(11-1)=40$.
37. It guarantees that $e$ has a multiplicative inverse modulo $\varphi(n)$, as required by the mathematical construction.
38. Reduce intermediate products modulo the modulus, keeping numbers smaller while preserving the final remainder.
39. Prime numbers/factorisation, coprimality via GCD, modular inverses via extended Euclid, congruences and modular exponentiation.
40. Small parameters can be exhaustively analysed and do not provide real security; actual cryptography needs large parameters and carefully reviewed implementations and protocols.

---

## 6. 50-mark mock examination

**Suggested time:** 90 minutes. **Total:** 50 marks. These are original mock questions, not a claimed past paper.

### Section A — Short answer (5 × 2 = 10)

1. Define divisibility and state the division algorithm. (2)
2. Define congruence modulo $n$. (2)
3. State the Fundamental Theorem of Arithmetic. (2)
4. State Bézout's identity. (2)
5. State Fermat's Little Theorem for a prime modulus. (2)

### Section B — Medium answer (4 × 5 = 20)

6. Find the prime factorisation of 540 and use it to find $\gcd(540,360)$. (5)
7. Use the Euclidean algorithm to find $\gcd(414,662)$, showing every division. (5)
8. Solve $8x\equiv12\pmod{20}$ and list all incongruent solutions modulo 20. (5)
9. Use Fermat's Little Theorem to find $3^{100}\pmod7$. State why the theorem applies. (5)

### Section C — Long answer (2 × 10 = 20)

10. (a) Find the inverse of 7 modulo 26 using extended Euclid. (5) (b) Verify the inverse. (2) (c) State the condition for a modular inverse to exist. (3)
11. (a) State the Chinese Remainder Theorem. (3) (b) Solve $x\equiv2\pmod3$, $x\equiv3\pmod5$, $x\equiv2\pmod7$. (5) (c) State the modulus of uniqueness. (2)

### Mock answer outline

1. $a\mid b$ iff $b=ak$ for an integer $k$; $a=dq+r$, $0\le r<d$ for positive $d$.
2. $a\equiv b\pmod n$ iff $n\mid(a-b)$.
3. Every integer greater than 1 has a unique prime factorisation apart from order.
4. There are integers $x,y$ with $ax+by=\gcd(a,b)$.
5. For prime $p$, $a^p\equiv a\pmod p$; if $p\nmid a$, then $a^{p-1}\equiv1\pmod p$.
6. $540=2^2\cdot3^3\cdot5$; $360=2^3\cdot3^2\cdot5$, so GCD $=2^2\cdot3^2\cdot5=180$.
7. $662=414+248$; $414=248+166$; $248=166+82$; $166=2(82)+2$; $82=41(2)$. GCD 2.
8. GCD is 4 and divides 12. Reduced congruence $2x\equiv3\pmod5$ gives $x\equiv4\pmod5$. Solutions modulo 20: 4, 9, 14, 19.
9. $7$ is prime and does not divide 3. $3^6\equiv1\pmod7$; $100=6(16)+4$, so result $3^4\equiv4\pmod7$.
10. $26=3(7)+5$, $7=5+2$, $5=2(2)+1$. Back-substitute $1=3(26)-11(7)$; inverse $-11\equiv15\pmod{26}$. Check $7(15)=105\equiv1$. Inverse exists iff GCD is 1.
11. Pairwise coprime moduli give one solution modulo their product. $x=23$ satisfies all three; product is 105, so $x\equiv23\pmod{105}$.

---

## 7. Common mistakes to avoid

1. Allowing a negative or too-large remainder in the division algorithm.
2. Treating divisibility as ordinary division that may produce a fraction.
3. Confusing equality with congruence and omitting the modulus.
4. Cancelling a common factor in a congruence without checking its GCD with the modulus.
5. Calling 1 prime or forgetting that 2 is prime.
6. Testing primality beyond $\sqrt n$ without explaining why.
7. Reporting a Euclidean quotient instead of the last non-zero remainder.
8. Giving Bézout coefficients that do not reproduce the GCD when substituted.
9. Claiming an inverse exists when the GCD is not 1.
10. Forgetting that a solvable linear congruence can have multiple solutions modulo the original modulus.
11. Applying $a^{p-1}\equiv1\pmod p$ when $p\mid a$.
12. Using the standard CRT product formula without checking pairwise coprimality.
13. Failing to verify a CRT answer in every original congruence.
14. Treating a classroom cryptography example as a secure real-world system.

## 8. Readiness tracker

- [ ] I can prove basic divisibility statements using integer multiples.
- [ ] I can apply the division algorithm to positive and negative dividends.
- [ ] I can calculate with congruences without unsafe cancellation.
- [ ] I can convert numbers between positional bases.
- [ ] I can factorise integers and justify primality tests.
- [ ] I can find GCDs using the Euclidean algorithm.
- [ ] I can find Bézout coefficients using back-substitution.
- [ ] I can test for and calculate modular inverses.
- [ ] I can solve linear congruences and list all solutions.
- [ ] I can apply Fermat's Little Theorem with its conditions.
- [ ] I can solve compatible CRT systems and verify them.
- [ ] I can explain the number-theory ideas behind a basic public-key cryptography example.

**Completion standard:** Attempt the 40 practice questions without the key, show every Euclidean division and back-substitution step, and verify every modular answer in its original congruence. Finish with the timed mock and correct errors in conditions as well as arithmetic.
