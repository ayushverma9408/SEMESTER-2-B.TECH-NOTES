# Lesson 79 — Algebraic Structures: Classification and Counterexamples

## 1. A structure is a set together with operations

To classify an algebraic structure, identify:
- the underlying set;
- the operation(s);
- closure;
- associativity;
- identity and inverses;
- commutativity;
- distributive laws where relevant.

Do not classify a structure from the operation's name alone.

## 2. Operation checklist

For a binary operation \(*\) on S:
- Closure: \(a*b\in S\).
- Associativity: \((a*b)*c=a*(b*c)\).
- Commutativity: \(a*b=b*a\).
- Identity e: \(a*e=e*a=a\).
- Inverse of a: some b satisfies \(a*b=b*a=e\).

A semigroup has closure and associativity. A monoid is a semigroup with identity. A group is a monoid in which every element has an inverse. An abelian group is also commutative.

## 3. Fast classifications

**Integers under addition \((\mathbb Z,+)\):** abelian group. Identity 0; inverse of a is −a.

**Nonnegative integers under addition:** commutative monoid. Identity 0, but positive elements do not have additive inverses inside the set.

**Positive integers under multiplication:** commutative monoid. Identity 1; most elements do not have multiplicative inverses in the set.

**Nonzero rationals under multiplication:** abelian group. Identity 1; inverse of q is 1/q.

## 4. Rings and fields

A ring has addition forming an abelian group, multiplication associative, and multiplication distributes over addition. A commutative ring has commutative multiplication.

A field is a commutative ring with identity \(1\ne0\), in which every nonzero element has a multiplicative inverse.

Examples:
- \(\mathbb Z\) is a commutative ring but not a field: 2 has no integer multiplicative inverse.
- \(\mathbb Q,\mathbb R,\mathbb C\) are fields.
- \(\mathbb Z_6\) with modular addition and multiplication is not a field: \(2\cdot3\equiv0\pmod6\), although neither factor is zero modulo 6.

## 5. Vector spaces and subspaces

A vector space over a field F supports vector addition and scalar multiplication satisfying the vector-space axioms.

A nonempty subset W of V is a subspace if:
1. \(u+v\in W\) for all u,v in W;
2. \(cu\in W\) for every scalar c and u in W.

Example: In \(\mathbb R^2\), \(W=\{(x,0):x\in\mathbb R\}\) is a subspace. It contains zero and is closed under addition and scalar multiplication.

The set \(\{(x,1):x\in\mathbb R\}\) is not a subspace because it does not contain \((0,0)\).

## 6. Lattices and Boolean algebra

A lattice is a partially ordered set in which every pair has a greatest lower bound (meet) and least upper bound (join).

For the power set \(\mathcal P(S)\), ordered by inclusion:
- meet is intersection;
- join is union;
- bottom is the empty set;
- top is S.

Boolean algebra adds complement and satisfies Boolean identities such as:
\[
x\land(x\lor y)=x,\qquad x\lor(x\land y)=x.
\]

## 7. Counterexample-first reasoning

To disprove “every element has an inverse”, one element without an inverse is enough.

To disprove associativity, find one triple a,b,c for which the two bracketings differ.

For multiplication modulo 6, the presence of zero divisors proves it is not a field. Avoid claiming that every nonzero residue has an inverse.

## 8. Practice

1. Classify \((\mathbb Z,+)\).
2. Is \((\mathbb Z,\times)\) a group?
3. Is \(\mathbb Z_7\) a field under modular addition and multiplication?
4. Is the subset \(\{(x,y)\in\mathbb R^2:y=2x\}\) a subspace?
5. In \(\mathcal P(\{a,b\})\), find the meet and join of \(\{a\}\) and \(\{b\}\).

### Answers

1. Abelian group.
2. No: most integers have no multiplicative inverse in Z.
3. Yes, because 7 is prime; every nonzero residue has a multiplicative inverse modulo 7.
4. Yes: it is the line through the origin; sums and scalar multiples remain on it.
5. Meet = empty set; join = \(\{a,b\}\).

## Quick revision

- Semigroup = associative operation.
- Monoid = semigroup + identity.
- Group = monoid + inverses.
- Field = commutative addition and multiplication with nonzero multiplicative inverses.
- Subspace must contain zero and be closed under addition and scalar multiplication.
