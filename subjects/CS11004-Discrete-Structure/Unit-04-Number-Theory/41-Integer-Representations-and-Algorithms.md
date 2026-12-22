# Lesson 41 — Integer Representations and Algorithms

## 1. Why represent integers in different bases?

We normally write numbers in base 10, using digits 0 through 9. Computers commonly use base 2, using only 0 and 1.

A positional number system represents a number using powers of its base.

For base $b$, a digit string

$$(a_ka_{k-1}\cdots a_1a_0)_b$$

represents

$$a_kb^k+a_{k-1}b^{k-1}+\cdots+a_1b+a_0.$$

Each digit must be between 0 and $b-1$.

## 2. Decimal representation

For example,

$$472_{10}=4(10^2)+7(10^1)+2(10^0).$$

So $472=400+70+2$.

## 3. Binary representation

Binary is base 2, so every digit is either 0 or 1.

Example:

$$(1011)_2=1(2^3)+0(2^2)+1(2^1)+1(2^0)
=8+0+2+1=11.$$

Therefore, $(1011)_2=(11)_{10}$.

## 4. Convert decimal to another base

Repeatedly divide the decimal number by the new base. Record each remainder. Read the remainders from bottom to top.

### Worked example: Convert 25 to binary

| Division | Quotient | Remainder |
|---|---:|---:|
| $25\div2$ | 12 | 1 |
| $12\div2$ | 6 | 0 |
| $6\div2$ | 3 | 0 |
| $3\div2$ | 1 | 1 |
| $1\div2$ | 0 | 1 |

Read remainders upward:

$$(25)_{10}=(11001)_2.$$

Check: $16+8+1=25$.

## 5. Convert another base to decimal

Expand the digits using powers of the base.

Example:

$$(132)_4=1(4^2)+3(4^1)+2(4^0)
=16+12+2=30.$$

So $(132)_4=(30)_{10}$.

## 6. Binary and hexadecimal

Hexadecimal is base 16. Its digits are

$$0,1,\ldots,9,A,B,C,D,E,F,$$

where $A=10$, $B=11$, through $F=15$.

Each hexadecimal digit corresponds to exactly four binary bits:

| Hex | Binary | Hex | Binary |
|---|---|---|---|
| 0 | 0000 | 8 | 1000 |
| 1 | 0001 | 9 | 1001 |
| 2 | 0010 | A | 1010 |
| 3 | 0011 | B | 1011 |
| 4 | 0100 | C | 1100 |
| 5 | 0101 | D | 1101 |
| 6 | 0110 | E | 1110 |
| 7 | 0111 | F | 1111 |

Example: $(10111100)_2=(BC)_{16}$, because $1011=B$ and $1100=C$.

## 7. Euclidean division as an algorithm

The division algorithm says that for an integer $a$ and positive integer $b$,

$$a=bq+r,\qquad0\leq r<b.$$

The quotient and remainder can be found by integer division. This repeated quotient-remainder process is also the foundation of the Euclidean algorithm for GCD, covered separately.

## 8. Algorithms and correctness

An algorithm is a finite, unambiguous sequence of steps that solves a problem.

A good integer-arithmetic algorithm should specify:
- its input and required output;
- the permitted operations;
- why each step is valid;
- why it eventually stops.

For base conversion, each repeated division produces a smaller non-negative quotient, so the process eventually reaches zero.

## 9. Common mistakes

- Allowing a digit greater than or equal to the base.
- Reading remainders from top to bottom rather than bottom to top.
- Forgetting that the rightmost digit has power $b^0=1$.
- Treating hexadecimal letters as ordinary alphabetic digits.
- Failing to verify a conversion by expanding the result.

## 10. Quick revision

- Base-$b$ positional value is a sum of digit times a power of $b$.
- Decimal to base $b$: repeated division, then reverse the remainders.
- Base $b$ to decimal: expand by powers of $b$.
- One hexadecimal digit corresponds to four binary bits.

## 11. Practice

1. Convert $(1101)_2$ to decimal.
2. Convert $(19)_{10}$ to binary.
3. Convert $(243)_5$ to decimal.
4. Convert $(11101010)_2$ to hexadecimal.
5. What is the largest valid digit in base 7?

### Answer check

1. $8+4+1=13$.
2. $(10011)_2$.
3. $2(25)+4(5)+3=73$.
4. $(EA)_{16}$, since $1110=E$ and $1010=A$.
5. 6.

## 12. Exam-style questions

1. Explain positional representation in base $b$.
2. Convert $(156)_{10}$ to binary, showing the repeated divisions.
3. Convert $(110101)_2$ to decimal.
4. Explain why repeated-division base conversion terminates.

**Checkpoint:** Always show the powers of the base or the quotient-remainder table; these make your conversion easy to verify.