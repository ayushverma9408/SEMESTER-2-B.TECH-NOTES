# Lesson 24 — Vector Spaces

> **Unit II: Set Theory, Functions and Algebraic Structures**  
> **Prerequisite:** Fields and basic linear algebra  
> **Learning goal:** Understand vector spaces, their axioms, familiar examples and the idea of a subspace.

---

## 1. What is a vector space?

You may already know vectors such as:

$$
\begin{bmatrix}2\\3\end{bmatrix}
$$

A vector space is a collection of objects called vectors where we can:
- add two vectors;
- multiply a vector by a scalar.

The scalars come from a field, such as $\mathbb R$ or $\mathbb Q$.

A vector does not have to be an arrow or a column of numbers. It can also be a polynomial, a matrix or a function.

## 2. Formal definition

Let $F$ be a field. A non-empty set $V$ is a **vector space over $F$** if it has vector addition and scalar multiplication satisfying the vector-space axioms.

For all $u,v,w\in V$ and scalars $a,b\in F$:

### Vector addition

1. Closure: $u+v\in V$.
2. Commutativity: $u+v=v+u$.
3. Associativity: $(u+v)+w=u+(v+w)$.
4. Zero vector: there is $0_V$ such that $v+0_V=v$.
5. Additive inverse: for every $v$, there is $-v$ such that $v+(-v)=0_V$.

### Scalar multiplication

6. Closure: $av\in V$.
7. Distributivity over vector addition:

$$
a(u+v)=au+av
$$

8. Distributivity over scalar addition:

$$
(a+b)v=av+bv
$$

9. Compatibility:

$$
a(bv)=(ab)v
$$

10. Scalar identity:

$$
1v=v
$$

Here $0$ and $1$ are the zero and unity of the field $F$.

## 3. Standard example: $\mathbb R^2$

Let:

$$
V=\mathbb R^2
$$

Its elements are ordered pairs $(x,y)$ of real numbers.

Define:

$$
(x_1,y_1)+(x_2,y_2)
=(x_1+x_2,y_1+y_2)
$$

and:

$$
a(x,y)=(ax,ay)
$$

The result of each operation remains in $\mathbb R^2$, and the vector-space axioms follow from ordinary real-number arithmetic.

Therefore $\mathbb R^2$ is a vector space over $\mathbb R$.

## 4. More examples of vector spaces

### Real coordinate spaces

$$
\mathbb R^n
$$

is a vector space over $\mathbb R$ for every positive integer $n$.

### Polynomials

The set of all real polynomials of degree at most 2:

$$
P_2=\{a+bx+cx^2:a,b,c\in\mathbb R\}
$$

is a vector space over $\mathbb R$.

Adding two such polynomials or multiplying one by a real scalar keeps the result in $P_2$.

### Matrices

The set of all $m\times n$ real matrices forms a vector space over $\mathbb R$ under ordinary matrix addition and scalar multiplication.

### Functions

The set of all real-valued functions on a fixed domain is also a vector space under pointwise addition and scalar multiplication.

## 5. Non-examples

### Positive real numbers

The set $(0,\infty)$ is not a vector space over $\mathbb R$ under ordinary addition and scalar multiplication because it does not contain the zero vector and multiplying a positive number by a negative scalar can produce a negative number.

### A line not passing through the origin

Consider:

$$
L=\{(x,y)\in\mathbb R^2:y=x+1\}
$$

It does not contain $(0,0)$, so it cannot be a vector space under the usual operations.

A line through the origin can be a subspace of $\mathbb R^2$.

## 6. Subspaces

A subset $W$ of a vector space $V$ is a **subspace** if it is itself a vector space under the same operations.

A useful test is:

1. $W$ is non-empty.
2. For all $u,v\in W$ and scalars $a,b\in F$:

$$
\boxed{au+bv\in W}
$$

This single condition checks closure under linear combinations.

### Example: A line through the origin

Let:

$$
W=\{(t,2t):t\in\mathbb R\}
$$

Take $(a,2a),(b,2b)\in W$ and scalars $\alpha,\beta\in\mathbb R$.

Then:

$$
\alpha(a,2a)+\beta(b,2b)
=(\alpha a+\beta b,2(\alpha a+\beta b))
$$

This is again in $W$. Hence $W$ is a subspace of $\mathbb R^2$.

## 7. Span and linear combinations

A **linear combination** of vectors $v_1,\ldots,v_k$ is an expression:

$$
a_1v_1+\cdots+a_kv_k
$$

where each $a_i$ is a scalar.

The **span** of a collection of vectors is the set of all their linear combinations.

Example: In $\mathbb R^2$, the vectors:

$$
v_1=(1,0),\qquad v_2=(0,1)
$$

span all of $\mathbb R^2$, because:

$$
(x,y)=x(1,0)+y(0,1)
$$

## 8. Linear independence

Vectors $v_1,\ldots,v_k$ are linearly independent if:

$$
a_1v_1+\cdots+a_kv_k=0
$$

implies:

$$
a_1=a_2=\cdots=a_k=0
$$

If a non-trivial choice of coefficients gives the zero vector, the vectors are linearly dependent.

For example, $(1,0)$ and $(0,1)$ are linearly independent. But $(1,2)$ and $(2,4)$ are dependent because the second is twice the first.

## 9. Basis and dimension

A **basis** is a set of vectors that:
1. spans the vector space;
2. is linearly independent.

The **dimension** is the number of vectors in a basis for a finite-dimensional vector space.

For $\mathbb R^2$, the standard basis is:

$$
\{(1,0),(0,1)\}
$$

Therefore:

$$
\dim(\mathbb R^2)=2
$$

For $P_2$, a standard basis is $\{1,x,x^2\}$, so its dimension is 3.

## 10. Worked example: Test a subspace

Let:

$$
W=\{(x,y)\in\mathbb R^2:x+y=0\}
$$

Take $(x_1,y_1),(x_2,y_2)\in W$. Then:

$$
x_1+y_1=0,\qquad x_2+y_2=0
$$

For scalars $a,b$:

$$
a(x_1,y_1)+b(x_2,y_2)
=(ax_1+bx_2,ay_1+by_2)
$$

The sum of its coordinates is:

$$
a(x_1+y_1)+b(x_2+y_2)=0
$$

So the result remains in $W$. Hence $W$ is a subspace.

## 11. Common mistakes

1. **Thinking vectors must be arrows:** Polynomials, matrices and functions can be vectors.
2. **Ignoring the scalar field:** A vector space is always defined over a field.
3. **Forgetting the zero vector:** Every vector space must contain it.
4. **Checking only addition closure:** Scalar multiplication closure is also required.
5. **Assuming every line is a subspace:** Under usual operations, a line must pass through the origin.
6. **Confusing span with basis:** A basis must span and be linearly independent.

## 12. Quick revision sheet

| Concept | Meaning |
|---|---|
| Vector space | Set with vector addition and scalar multiplication satisfying axioms |
| Scalar field | Field from which scalars are taken |
| Zero vector | Additive identity |
| Subspace | Subset that is itself a vector space |
| Linear combination | Scalar-weighted sum of vectors |
| Span | Set of all linear combinations |
| Linear independence | Only trivial coefficients give zero |
| Basis | Linearly independent spanning set |
| Dimension | Number of vectors in a finite basis |

## 13. Practice questions

1. Define a vector space over a field.
2. Give two examples of vector spaces other than $\mathbb R^2$.
3. Why is the set of positive real numbers not a vector space over $\mathbb R$?
4. Is a line through the origin in $\mathbb R^2$ a subspace?
5. State the subspace test using linear combinations.
6. What is the span of $(1,0)$ and $(0,1)$ in $\mathbb R^2$?
7. Are $(1,2)$ and $(2,4)$ linearly independent?
8. Give a basis and dimension for $\mathbb R^3$.
9. Give a standard basis for polynomials of degree at most 2.
10. What two conditions must a basis satisfy?

<details>
<summary><strong>Answer check</strong></summary>

1. A set with vector addition and scalar multiplication satisfying the ten vector-space axioms over a field.
2. Real polynomials of degree at most 2; real matrices of a fixed size.
3. It does not contain the zero vector and is not closed under all real scalar multiplications.
4. Yes, under the usual operations.
5. $W$ is non-empty and $au+bv\in W$ for all $u,v\in W$ and scalars $a,b$.
6. All of $\mathbb R^2$.
7. No; $(2,4)=2(1,2)$.
8. $\{(1,0,0),(0,1,0),(0,0,1)\}$; dimension 3.
9. $\{1,x,x^2\}$.
10. It must span the space and be linearly independent.

</details>

## 14. Exam-style questions

**2 marks**
- Define a vector space and a subspace.
- Define linear independence.
- What is the dimension of $\mathbb R^n$?

**3–4 marks**
- Verify that a given set is a subspace.
- Find the span of given vectors.
- Test whether a set of vectors is linearly independent.

**5 marks**
- State the vector-space axioms and verify them for $\mathbb R^2$.
- Find a basis and dimension for a given simple vector space or subspace.
- Explain span, basis and linear independence with examples.

---

## Before moving on

You should now understand vector spaces as sets of objects that can be added and scaled, and be able to test simple subspaces.

**Next lesson:** Lattices.