# Lesson 47 — Chinese Remainder Theorem

## 1. The basic idea

The Chinese Remainder Theorem (CRT) combines several remainder conditions into one.

For example, find an integer $x$ such that:

$$x\\equiv2\\pmod3,\\qquad x\\equiv3\\pmod5.$$

The number 8 satisfies both. CRT tells us that the solution is unique modulo $3\\times5=15$.

## 2. Statement

If $n_1,n_2,\\ldots,n_k$ are pairwise coprime positive integers, then the system

$$x\\equiv a_i\\pmod{n_i}\\quad (i=1,2,\\ldots,k)$$

has a solution, and that solution is unique modulo

$$N=n_1n_2\\cdots n_k.$$

Pairwise coprime means that the GCD of every pair of different moduli is 1.

## 3. Solve by inspection

Solve:

$$x\\equiv2\\pmod3,\\qquad x\\equiv3\\pmod5.$$

Numbers congruent to 2 modulo 3 are 2, 5, 8, 11, 14, ... The number 8 leaves remainder 3 modulo 5.

Therefore:

$$\\boxed{x\\equiv8\\pmod{15}}.$$

All integer solutions are $x=8+15k$, where $k$ is any integer.

## 4. Constructive method

For pairwise coprime moduli, define:

$$N=n_1n_2\\cdots n_k,\\qquad N_i=\\frac{N}{n_i}.$$

Find $M_i$, the inverse of $N_i$ modulo $n_i$:

$$N_iM_i\\equiv1\\pmod{n_i}.$$

Then a solution is:

$$x\\equiv\\sum_{i=1}^{k}a_iN_iM_i\\pmod N.$$

### Worked example

Solve:

$$x\\equiv2\\pmod3,\quad x\\equiv3\\pmod5,\quad x\\equiv2\\pmod7.$$

The moduli are pairwise coprime and $N=3\\cdot5\\cdot7=105$.

| $n_i$ | $a_i$ | $N_i=N/n_i$ | Inverse $M_i$ |
|---:|---:|---:|---:|
| 3 | 2 | 35 | 2, since $35\\cdot2\\equiv1\\pmod3$ |
| 5 | 3 | 21 | 1, since $21\\equiv1\\pmod5$ |
| 7 | 2 | 15 | 1, since $15\\equiv1\\pmod7$ |

Substitute:

$$x\\equiv2(35)(2)+3(21)(1)+2(15)(1)\\pmod{105}$$

$$x\\equiv233\\equiv23\\pmod{105}.$$

Check: 23 leaves remainders 2, 3 and 2 on division by 3, 5 and 7 respectively.

Thus $\\boxed{x\\equiv23\\pmod{105}}$.

## 5. What if the moduli are not coprime?

The pairwise-coprime theorem cannot be applied directly. For two congruences

$$x\\equiv a\\pmod m,\\qquad x\\equiv b\\pmod n,$$

a solution exists exactly when

$$\\gcd(m,n)\\mid(a-b).$$

Example:

$$x\\equiv1\\pmod4,\\qquad x\\equiv3\\pmod6.$$

Here $\\gcd(4,6)=2$ and $3-1=2$ is divisible by 2, so a solution exists. Testing gives $x\\equiv9\\pmod{12}$.

But $x\\equiv0\\pmod4$, $x\\equiv1\\pmod6$ has no solution because 2 does not divide 1.

## 6. Where CRT is useful

- Combining remainder conditions.
- Calendar and repeating-cycle problems.
- Efficient modular calculations.
- Some computer arithmetic and cryptographic methods.

## 7. Common mistakes

- Forgetting to check pairwise coprimality before using the standard theorem.
- Finding the correct residues but reporting the wrong combined modulus.
- Calculating a modular inverse incorrectly.
- Not checking the final answer in every original congruence.

## 8. Practice

1. Solve $x\\equiv1\\pmod2$, $x\\equiv2\\pmod3$.
2. Solve $x\\equiv2\\pmod3$, $x\\equiv1\\pmod4$.
3. Solve $x\\equiv1\\pmod3$, $x\\equiv2\\pmod5$.
4. Does $x\\equiv0\\pmod4$, $x\\equiv1\\pmod6$ have a solution?
5. State the uniqueness part of CRT.

### Answer check

1. $x\\equiv5\\pmod6$.
2. $x\\equiv10\\pmod{12}$.
3. $x\\equiv7\\pmod{15}$.
4. No; the GCD is 2, which does not divide the difference 1.
5. For pairwise coprime moduli, the solution is unique modulo their product.

## 9. Exam-style questions

**2 marks:** State the Chinese Remainder Theorem.

**3 marks:** Solve $x\\equiv1\\pmod2$ and $x\\equiv2\\pmod3$.

**5 marks:** Solve a system of three congruences using the constructive CRT method. Show each modular inverse and verify the answer.

## Quick revision

- Check pairwise coprimality.
- Multiply the moduli to get $N$.
- Find the required modular inverses.
- Construct $x$ and reduce modulo $N$.
- Verify every original congruence.
