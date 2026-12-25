# Lesson 61 — Groups, Subgroups and Finite-Group Tests

## 1. Group definition

A group \((G,*)\) satisfies:
1. Closure: \(a*b\in G\).
2. Associativity: \((a*b)*c=a*(b*c)\).
3. Identity: some \(e\in G\) has \(e*a=a*e=a\).
4. Inverses: every \(a\in G\) has an inverse in \(G\).

If \(a*b=b*a\) for all elements, the group is **abelian**.

Examples: \((\mathbb Z,+)\) is abelian; nonzero real numbers under multiplication form an abelian group.

## 2. Subgroups

A subset \(H\subseteq G\) is a subgroup if it is itself a group under the operation inherited from \(G\).

A useful subgroup test: for a nonempty subset \(H\), if
\[
a,b\in H\implies a*b^{-1}\in H,
\]
then \(H\) is a subgroup. This test is used when the ambient structure is already a group.

For additive groups, the condition becomes \(a-b\in H\).

### Example: even integers

Let \(G=(\mathbb Z,+)\) and \(H=2\mathbb Z\). It is nonempty. If \(a=2m\) and \(b=2n\), then
\[
a-b=2(m-n)\in 2\mathbb Z.
\]
Therefore \(2\mathbb Z\) is a subgroup of \(\mathbb Z\).

### Non-example: positive integers

The positive integers are not a subgroup of \((\mathbb Z,+)\), because they do not contain the additive identity 0 and do not contain additive inverses.

## 3. Finite nonempty subset shortcut

If \(H\) is a nonempty finite subset of a group and is closed under the group operation, then \(H\) is a subgroup. Why? Repeated powers of any element must eventually repeat; cancellation then gives an identity and an inverse inside \(H\).

Use this shortcut only when **finite, nonempty and closed** are all established.

## 4. Order of a group and an element

For a finite group, its order \(|G|\) is its number of elements.

The order of an element \(a\) is the smallest positive integer \(k\) such that \(a^k=e\), when such a positive integer exists.

In the additive group modulo 6, the order of 2 is 3 because
\(2, 2+2=4, 4+2=0\pmod 6\).

## 5. Lagrange's theorem

For a finite group \(G\), the order of every subgroup \(H\) divides \(|G|\):
\[
|H|\mid |G|.
\]

For example, a group of order 12 cannot have a subgroup of order 5. This theorem gives a necessary condition, not a guarantee that every divisor occurs as a subgroup order.

## 6. Worked problems

**Q1.** Is \(3\mathbb Z\) a subgroup of \((\mathbb Z,+)\)?

Yes. It is nonempty, and the difference of two multiples of 3 is a multiple of 3.

**Q2.** A finite group has order 15. Can it have a subgroup of order 4?

No, because 4 does not divide 15.

**Q3.** Is every subgroup of an abelian group abelian?

Yes. The operation in the subgroup is inherited from the group, so commutativity remains true.

## Practice

1. Test whether \(5\mathbb Z\) is a subgroup of \(\mathbb Z\).
2. Can a group of order 18 have a subgroup of order 6?
3. State the four group axioms.
4. Why is \(\{1,2,3\}\) under ordinary multiplication not a group?

### Answers

1. Yes, using the additive subgroup test.
2. Yes; 6 divides 18. Divisibility alone does not prove existence.
3. Closure, associativity, identity and inverses.
4. It has no multiplicative identity within the set: the required identity is 1, which is present, but 2 has no inverse in the set because no \(x\in\{1,2,3\}\) gives \(2x=1\).