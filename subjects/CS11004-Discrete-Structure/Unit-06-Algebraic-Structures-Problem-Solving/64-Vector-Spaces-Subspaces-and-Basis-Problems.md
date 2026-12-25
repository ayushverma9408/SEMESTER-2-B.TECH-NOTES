# Lesson 64 — Vector Spaces, Subspaces and Basis Problems

## 1. Vector-space idea

A vector space is a set of vectors where two operations are defined:
- vector addition;
- scalar multiplication, where scalars come from a field.

The familiar example is \(\mathbb R^2\), with ordinary coordinate addition and real scalar multiplication.

A vector space must satisfy the standard laws: closure, associativity and commutativity of addition, a zero vector, additive inverses, and the distributive and compatibility laws for scalar multiplication.

## 2. Subspaces

A subset \(W\) of a vector space \(V\) is a subspace if it is itself a vector space using the same operations.

A practical test over a field:
1. \(W\) contains the zero vector.
2. If \(u,v\in W\), then \(u+v\in W\).
3. If \(c\) is any scalar and \(u\in W\), then \(cu\in W\).

Equivalently, check that \(au+bv\in W\) for all \(u,v\in W\) and all scalars \(a,b\).

## 3. Worked subspace examples

### Example A: a line through the origin

Let
\[
W=\{(x,y)\in\mathbb R^2:y=2x\}.
\]
Every vector has the form \((t,2t)=t(1,2)\). The zero vector occurs at \(t=0\), and linear combinations remain multiples of \((1,2)\). Hence \(W\) is a subspace.

### Example B: a shifted line

Let \(U=\{(x,y):y=2x+1\}\). It does not contain \((0,0)\), because \(0\ne1\). Hence it is not a subspace.

**Key geometric rule:** A line or plane in a coordinate vector space is a subspace only if it passes through the origin.

## 4. Span, linear independence and basis

- The **span** of vectors is the set of all their linear combinations.
- Vectors are **linearly independent** if the only combination giving zero uses all zero coefficients.
- A **basis** is a linearly independent set that spans the whole space.
- The **dimension** is the number of vectors in a basis for a finite-dimensional vector space.

In \(\mathbb R^2\), the vectors \((1,0)\) and \((0,1)\) form a basis. Every \((x,y)\) equals \(x(1,0)+y(0,1)\), and the representation is unique.

## 5. Testing two vectors in \(\mathbb R^2\)

Two vectors \((a,b)\) and \((c,d)\) are linearly independent exactly when
\[
ad-bc\ne0.
\]

For \((1,2)\) and \((3,1)\), the determinant is \(1-6=-5\ne0\). They form a basis of \(\mathbb R^2\).

For \((1,2)\) and \((2,4)\), the determinant is \(4-4=0\). The second vector is twice the first, so they are dependent.

## Practice

1. Is \(\{(x,y):x+y=0\}\) a subspace of \(\mathbb R^2\)?
2. Is \(\{(x,y):x+y=1\}\) a subspace?
3. Determine whether \((1,1)\) and \((1,-1)\) are independent.
4. State the definition of a basis.

### Answers

1. Yes; it is the set of multiples of \((1,-1)\).
2. No; it excludes the zero vector.
3. Determinant \(1(-1)-1(1)=-2\ne0\), so independent.
4. A linearly independent set that spans the vector space.