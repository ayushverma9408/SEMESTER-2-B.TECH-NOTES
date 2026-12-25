# Lesson 74 — CS11004 Number Theory Full-Unit Mock

**Time:** 90 minutes · **Maximum marks:** 40  
This is supplementary practice, not an official institute question paper.

## Section A — Short answers (5 × 2 = 10)

1. Define \(a\mid b\).
2. State the condition for a modular inverse of \(a\) modulo \(m\) to exist.
3. State Fermat's Little Theorem.
4. Find \(\gcd(84,30)\).
5. State the pairwise-coprime version of the Chinese Remainder Theorem.

## Section B — Problems (4 × 5 = 20)

6. Use the Euclidean algorithm to find \(\gcd(414,168)\).

7. Find the inverse of 13 modulo 40 using the extended Euclidean algorithm.

8. Solve \(9x\equiv6\pmod{15}\), listing every incongruent solution modulo 15.

9. Find the least nonnegative solution of
\[
x\equiv2\pmod3,\quad x\equiv1\pmod4,\quad x\equiv3\pmod5.
\]

## Section C — Challenge (2 × 5 = 10)

10. Evaluate \(7^{100}\pmod{13}\), showing how Fermat's Little Theorem reduces the exponent.

11. Solve \(18x+30y=12\) in all integers, or explain why no solution exists.

## Worked answer key

1. \(a\mid b\) means \(b=ak\) for some integer \(k\).
2. Exactly when \(\gcd(a,m)=1\).
3. If \(p\) is prime and \(p\nmid a\), then \(a^{p-1}\equiv1\pmod p\).
4. \(84=2(30)+24\), \(30=24+6\), \(24=4(6)\). GCD = 6.
5. For pairwise coprime moduli, every system has one solution modulo the product of the moduli.
6. \(414=2(168)+78\), \(168=2(78)+12\), \(78=6(12)+6\), \(12=2(6)\). GCD = 6.
7. \(40=3(13)+1\), so \(1=40-3(13)\). The inverse is \(-3\equiv37\pmod{40}\).
8. \(\gcd(9,15)=3\) divides 6. Divide by 3: \(3x\equiv2\pmod5\). Inverse of 3 is 2, so \(x\equiv4\pmod5\). Modulo 15, solutions are \(4,9,14\).
9. From the first two congruences, \(x\equiv10\pmod{12}\). Write \(x=10+12k\). Modulo 5, \(10+12k\equiv2+2k\equiv3\), so \(2k\equiv1\pmod5\), giving \(k\equiv3\pmod5\). Thus \(x=46\pmod{60}\); least nonnegative solution is 46.
10. Since \(13\) is prime, \(7^{12}\equiv1\pmod{13}\). Since \(100=12(8)+4\), \(7^{100}\equiv7^4=2401\equiv9\pmod{13}\).
11. The gcd is 6, and 6 divides 12, so solutions exist. Divide by 6: \(3x+5y=2\). One solution is \(x=4,y=-2\), since \(12-10=2\). All solutions:
\[
x=4+5t,\qquad y=-2-3t,\qquad t\in\mathbb Z.
\]

## Marking guide

- **35–40:** strong command; retain a short error log and redo missed questions.
- **28–34:** good preparation; revisit CRT compatibility and modular inverses.
- **20–27:** revise Euclid, congruence conditions and theorem hypotheses.
- **Below 20:** return to Lessons 39–50 and then retry this paper.

## Final exam checklist

- State the gcd before solving a linear congruence.
- Verify whether an inverse exists.
- Check CRT compatibility before combining non-coprime moduli.
- Use FLT only when the modulus is prime and the base is coprime to it.
- Give all integer solutions when asked for a Diophantine solution set.
- Reduce the final answer to the requested least nonnegative residue.