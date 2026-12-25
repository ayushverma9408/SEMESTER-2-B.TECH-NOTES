# Lesson 59 — Binary Operations and Structure Classification

## 1. What is a binary operation?

A binary operation on a set \(S\) is a rule that takes **two elements of \(S\)** and returns exactly one element of \(S\). The requirement that the result stays inside \(S\) is called **closure**.

Examples:
- Addition on \(\mathbb Z\): closed, because the sum of two integers is an integer.
- Subtraction on \(\mathbb N\): not closed if \(0\in\mathbb N\), because \(2-5=-3\notin\mathbb N\).
- Division on \(\mathbb R\): not a binary operation on all of \(\mathbb R\), because division by zero is undefined.

## 2. The property checklist

For an operation \(*\) on \(S\), test these in order:

1. **Closure:** \(a*b\in S\).
2. **Associativity:** \((a*b)*c=a*(b*c)\).
3. **Commutativity:** \(a*b=b*a\).
4. **Identity:** an element \(e\in S\) satisfies \(a*e=e*a=a\).
5. **Inverse:** for each \(a\), an element \(a^{-1}\) satisfies \(a*a^{-1}=a^{-1}*a=e\).

Do not confuse commutativity with associativity. One changes the order; the other changes the grouping.

## 3. Worked classifications

### Example A: \(a*b=a+b+1\) on \(\mathbb Z\)

- Closure: yes; the result is an integer.
- Associativity: \((a*b)*c=a+b+c+2=a*(b*c)\).
- Commutativity: yes.
- Identity: solve \(a*e=a\). Then \(a+e+1=a\), so \(e=-1\).
- Inverse of \(a\): solve \(a*b=-1\). Thus \(b=-a-2\), which is an integer.

Therefore this operation makes \(\mathbb Z\) an abelian group.

### Example B: multiplication on \(\mathbb Z\)

It is closed, associative and commutative. Its identity is \(1\). But most integers do not have multiplicative inverses in \(\mathbb Z\): for example, no integer \(b\) satisfies \(2b=1\). Hence \((\mathbb Z,\times)\) is a commutative monoid, not a group.

### Example C: \(a*b=a-b\) on \(\mathbb Z\)

It is closed, but not associative:
\[
(5*3)*1=2*1=1,\qquad 5*(3*1)=5*2=3.
\]
It is also not commutative. Therefore it is not a semigroup.

## 4. A fast classification ladder

- Closed + associative → semigroup.
- Semigroup + identity → monoid.
- Monoid + inverse for every element → group.
- Group + commutative → abelian group.

Each step adds a condition. A structure cannot qualify for a later step if it fails an earlier one.

## 5. Practice

1. Classify \((\mathbb N_0,+)\).
2. Is \((\mathbb Z,+)\) a group? State its identity and inverse.
3. On \(\mathbb R\), define \(a*b=a+b-ab\). Find the identity.
4. Give one reason why \((\mathbb Z,\times)\) is not a field.

### Answers

1. A commutative monoid: addition is closed and associative, with identity \(0\).
2. Yes. Identity \(0\); inverse of \(a\) is \(-a\).
3. Solve \(a*e=a\): \(a+e-ae=a\), so \(e(1-a)=0\) for every \(a\). Hence \(e=0\).
4. Nonzero elements such as \(2\) do not have multiplicative inverses in \(\mathbb Z\).

## Exam checklist

Always state the underlying set, test closure first, and show a counterexample when a property fails. A single counterexample is enough to disprove a universal property.