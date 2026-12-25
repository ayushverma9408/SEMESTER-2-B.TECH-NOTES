# Lesson 60 — Semigroups, Monoids and Operation Tables

## 1. Semigroup and monoid

A **semigroup** is a nonempty set with a closed, associative binary operation.

A **monoid** is a semigroup that also has an identity element. The identity must work on both sides:
\[
e*a=a*e=a.
\]

If the operation is also commutative, the monoid is called a commutative monoid.

Examples:
- \((\mathbb Z,+)\): abelian group, and therefore also a monoid and semigroup.
- Positive integers under multiplication: commutative monoid with identity \(1\).
- Nonempty strings under concatenation: monoid; the empty string is the identity if it is included in the set.

## 2. Reading a Cayley table

For a finite set, an operation can be shown in a table. The entry in row \(a\), column \(b\) is \(a*b\).

Consider addition modulo 3 on \(S=\{0,1,2\}\):

| \(+\_3\) | 0 | 1 | 2 |
|---|---:|---:|---:|
| 0 | 0 | 1 | 2 |
| 1 | 1 | 2 | 0 |
| 2 | 2 | 0 | 1 |

Every entry belongs to \(S\), so closure holds. The row and column labelled 0 reproduce the headings, so 0 is the identity. Addition modulo 3 is associative, hence this is a monoid; every element also has an additive inverse, so it is a group.

## 3. How to test a finite table

- **Closure:** every cell must contain an element of the set.
- **Commutativity:** the table must be symmetric across its main diagonal.
- **Identity:** find a row and column that reproduce the header order.
- **Inverse:** in the row of \(a\), locate the identity; the column label is a right inverse. Check the reverse product if the operation is not known to be commutative.
- **Associativity:** do not assume symmetry proves it. Check triples, or use a known operation whose associativity is established.

## 4. Identity is unique

Suppose \(e\) and \(f\) are both identities. Then
\[
e=e*f=f,
\]
because \(f\) is a right identity and \(e\) is a left identity. Thus \(e=f\).

This short argument is a standard proof question.

## 5. Cancellation is not the same as having inverses

An operation has left cancellation if \(a*b=a*c\) implies \(b=c\). Right cancellation is defined similarly.

For example, addition on integers has cancellation. But cancellation alone does not automatically give a group unless additional assumptions are available.

## 6. Worked questions

**Q1.** Is \((\mathbb Z_{\ge 0},+)\) a monoid?

Yes. Addition is closed and associative, and 0 is the identity.

**Q2.** In the modulo-3 table, find the inverse of each element.

The identity is 0. The inverse pairs are \(0^{-1}=0\), \(1^{-1}=2\), and \(2^{-1}=1\).

**Q3.** Can a semigroup have no identity?

Yes. The positive integers under addition form a semigroup, but 0 is not in the set, so there is no identity within that set.

## Practice

1. Give the identity of strings under concatenation.
2. Explain why positive integers under addition have no identity.
3. Is multiplication modulo 4 on \(\{0,1,2,3\}\) commutative?
4. Prove that a monoid has at most one identity.

### Answers

1. The empty string.
2. The required additive identity is 0, which is excluded.
3. Yes, because integer multiplication is commutative and reducing modulo 4 preserves equality.
4. If \(e,f\) are identities, \(e=e*f=f\).