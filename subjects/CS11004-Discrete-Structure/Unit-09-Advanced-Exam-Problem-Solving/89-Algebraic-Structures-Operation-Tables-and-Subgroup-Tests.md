# Lesson 89 — Algebraic Structures: Operation Tables and Subgroup Tests

## 1. Read an operation table systematically

For a finite set S, a binary operation table must have exactly one entry in S for every ordered pair of inputs. Closure is visible if every table entry belongs to S.

For a group table:
- each row and column contains the identity exactly once;
- each element has an inverse;
- associativity must hold (it is not guaranteed merely by a Latin-square pattern).

## 2. Example: addition modulo 4

On \(S=\{0,1,2,3\}\), define addition modulo 4.

| +₄ | 0 | 1 | 2 | 3 |
|---|---:|---:|---:|---:|
| 0 | 0 | 1 | 2 | 3 |
| 1 | 1 | 2 | 3 | 0 |
| 2 | 2 | 3 | 0 | 1 |
| 3 | 3 | 0 | 1 | 2 |

Identity is 0. Inverses:
- inverse of 0 is 0;
- inverse of 1 is 3;
- inverse of 2 is 2;
- inverse of 3 is 1.

Associativity follows from associativity of integer addition, followed by taking residues. Hence this is an abelian group.

## 3. Subgroup test

A nonempty subset H of a group G is a subgroup if it is closed under the operation and inverses. A compact test is:
\[
a,b\in H\Rightarrow ab^{-1}\in H.
\]
For additive groups, this becomes \(a-b\in H\).

Example: \(2\mathbb Z\) is a subgroup of \((\mathbb Z,+)\): it is nonempty and the difference of two even integers is even.

## 4. A subset that fails

The positive integers are not a subgroup of \((\mathbb Z,+)\), because additive inverses of positive integers are negative and are not in the set.

## 5. Cyclic groups

A group is cyclic if some element g generates every group element by repeated operation.

Under addition modulo 6, element 1 generates:
\(0,1,2,3,4,5\), so the group is cyclic.

Element 2 generates only \(0,2,4\), so it does not generate the entire group.

## 6. Rings and zero divisors

In \(\mathbb Z_n\), a nonzero residue can fail to have a multiplicative inverse when it shares a factor with n.

Example modulo 8: 2 has no multiplicative inverse because \(\gcd(2,8)=2\ne1\). Also \(2\cdot4\equiv0\pmod8\), showing zero divisors.

For prime p, every nonzero residue modulo p has a multiplicative inverse, so \(\mathbb Z_p\) is a field.

## 7. Practice

1. In addition modulo 5, find the inverse of 2.
2. Is \(\{0,2,4\}\) a subgroup of addition modulo 6?
3. Does 3 generate the additive group modulo 6?
4. Does 3 have an inverse modulo 8?
5. Is \(\mathbb Z_7\) a field?

### Answers

1. 3, since \(2+3\equiv0\pmod5\).
2. Yes; it contains 0 and is closed under addition modulo 6 and additive inverses.
3. No; its generated elements are 0 and 3.
4. No; gcd(3,8)=1, so yes it does: inverse is 3 because \(3\cdot3=9\equiv1\pmod8\). (This is a useful reminder to check the gcd rather than guess.)
5. Yes, since 7 is prime.

## Exam checklist

For a proposed group or subgroup, check closure, identity, inverses and associativity. For modular inverses, use the GCD condition.
