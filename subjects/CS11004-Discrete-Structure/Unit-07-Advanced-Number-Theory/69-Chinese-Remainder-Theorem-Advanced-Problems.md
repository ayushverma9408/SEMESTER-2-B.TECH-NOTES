# Lesson 69 — Chinese Remainder Theorem: Advanced Problems

## 1. Pairwise coprime moduli

The Chinese Remainder Theorem (CRT) says that if \(m_1,\ldots,m_k\) are pairwise coprime, then the system
\[
x\equiv a_i\pmod{m_i}
\]
has a unique solution modulo \(M=m_1m_2\cdots m_k\).

Pairwise coprime means every pair of moduli has gcd 1.

## 2. Worked example

Solve
\[
x\equiv2\pmod3,\quad x\equiv3\pmod5,\quad x\equiv2\pmod7.
\]

The moduli are pairwise coprime, and \(M=105\).

Set \(M_1=105/3=35\), \(M_2=105/5=21\), \(M_3=105/7=15\).

Find inverses:
- \(35\equiv2\pmod3\), inverse 2.
- \(21\equiv1\pmod5\), inverse 1.
- \(15\equiv1\pmod7\), inverse 1.

Therefore
\[
x\equiv2(35)(2)+3(21)(1)+2(15)(1)\pmod{105}.
\]
The right side is \(140+63+30=233\), and \(233\equiv23\pmod{105}\). Thus
\[
\boxed{x\equiv23\pmod{105}}.
\]
Check: remainders are 2, 3 and 2.

## 3. When moduli are not coprime

For two congruences
\[
x\equiv a\pmod m,\qquad x\equiv b\pmod n,
\]
a solution exists exactly when
\[
a\equiv b\pmod{\gcd(m,n)}.
\]

### Compatible example

Solve \(x\equiv2\pmod6\) and \(x\equiv5\pmod9\).

The gcd is 3, and \(2\equiv5\pmod3\), so a solution exists. Values congruent to 2 modulo 6 are 2, 8, 14, 20, ...; 14 is congruent to 5 modulo 9. Hence
\[
\boxed{x\equiv14\pmod{18}}.
\]

### Incompatible example

\(x\equiv1\pmod4\) and \(x\equiv2\pmod6\) have no common solution: the residues 1 and 2 disagree modulo \(\gcd(4,6)=2\).

## 4. Practice

1. Solve \(x\equiv1\pmod4\), \(x\equiv2\pmod5\).
2. Solve \(x\equiv3\pmod4\), \(x\equiv5\pmod6\).
3. Determine whether \(x\equiv1\pmod6\), \(x\equiv4\pmod9\) is compatible.
4. State the uniqueness modulus in the pairwise-coprime case.

### Answers

1. \(x\equiv17\pmod{20}\).
2. \(x\equiv11\pmod{12}\): 11 leaves remainders 3 and 5.
3. Compatible because \(1\equiv4\pmod3\). One solution is \(x\equiv13\pmod{18}\).
4. The product \(m_1m_2\cdots m_k\).

## Common mistakes

- Multiplying moduli when they are not pairwise coprime.
- Forgetting to calculate the modular inverses in the CRT construction.
- Giving a residue without its modulus.
- Failing to check each congruence after obtaining the answer.