# Lesson 76 — Sets, Relations and Functions: Integrated Proofs

## 1. Set identities are element-wise statements

To prove \(A=B\), prove both inclusions:
\[
A\subseteq B\quad\text{and}\quad B\subseteq A.
\]
A reliable method is to take an arbitrary x and translate membership using definitions.

Example: Prove \(A\cap(B\cup C)=(A\cap B)\cup(A\cap C)\).

For arbitrary x:
\[
x\in A\cap(B\cup C)
\]
means \(x\in A\) and (\(x\in B\) or \(x\in C\)). By distributivity this is equivalent to
(\(x\in A\) and \(x\in B\)) or (\(x\in A\) and \(x\in C\)), which is exactly membership in the right side.

## 2. Equivalence relations and partitions

A relation R on A is an equivalence relation when it is reflexive, symmetric and transitive.

Example on integers:
\[
a\sim b\iff a\equiv b\pmod 4.
\]
The equivalence classes are the residue classes:
\[
[0],[1],[2],[3].
\]
They are disjoint and their union is \(\mathbb Z\). This illustrates the correspondence between equivalence relations and partitions.

**Proof template:** Verify each property separately. For transitivity, if \(a-b=4r\) and \(b-c=4s\), then \(a-c=4(r+s)\).

## 3. Partial orders

A partial order is reflexive, antisymmetric and transitive.

On the power set \(\mathcal P(S)\), subset inclusion \(\subseteq\) is a partial order:
- \(A\subseteq A\);
- if \(A\subseteq B\) and \(B\subseteq A\), then \(A=B\);
- if \(A\subseteq B\) and \(B\subseteq C\), then \(A\subseteq C\).

It is not generally a total order: for \(S=\{1,2\}\), sets \(\{1\}\) and \(\{2\}\) are incomparable.

## 4. Functions: domain, codomain and image

For \(f:A\to B\):
- domain = A;
- codomain = B;
- image = \(\{f(a):a\in A\}\), a subset of B.

Injective: \(f(a_1)=f(a_2)\Rightarrow a_1=a_2\).

Surjective: every \(b\in B\) has at least one preimage.

Bijective: both; only then does an inverse function \(f^{-1}:B\to A\) exist.

Example: \(f:\mathbb R\to\mathbb R\), \(f(x)=x^2\), is not injective because \(f(1)=f(-1)\), and not surjective because no real x maps to -1.

## 5. Composition and inverse

If \(f:A\to B\) and \(g:B\to C\), then:
\[
(g\circ f)(x)=g(f(x)).
\]
Order matters: apply f first, then g.

If f and g are bijections, then:
\[
(g\circ f)^{-1}=f^{-1}\circ g^{-1}.
\]
The order reverses.

## 6. Cardinality and counting functions

For finite sets with \(|A|=m\) and \(|B|=n\):
- number of functions \(A\to B\): \(n^m\);
- if \(m\le n\), number of injections: \(n(n-1)\cdots(n-m+1)\);
- number of bijections when \(m=n\): \(n!\).

Example: From a 3-element set to a 2-element set, there are \(2^3=8\) functions. There are no injections because the domain is larger than the codomain (pigeonhole principle).

## 7. Worked problems

**A.** On \(\mathbb Z\), define \(aRb\) iff \(a-b\) is divisible by 5. Prove R is an equivalence relation.

Reflexive: \(a-a=0\), divisible by 5. Symmetric: if \(a-b=5k\), then \(b-a=5(-k)\). Transitive: if \(a-b=5k\) and \(b-c=5l\), then \(a-c=5(k+l)\).

**B.** Is \(f:\mathbb Z\to\mathbb Z\), \(f(n)=n+7\), bijective?

Injective: \(a+7=b+7\Rightarrow a=b\). Surjective: for any y in Z, choose \(x=y-7\), giving f(x)=y. Hence bijective; \(f^{-1}(y)=y-7\).

**C.** Let A have 4 elements and B have 3. How many functions A to B?

\[
3^4=81.
\]

## 8. Practice

1. Prove \(A\setminus(B\cup C)=(A\setminus B)\cap(A\setminus C)\).
2. Show divisibility on positive integers is a partial order.
3. Determine whether \(f:\mathbb R\to\mathbb R\), \(f(x)=3x-2\), is bijective; find its inverse.
4. How many injections are there from a 2-element set to a 5-element set?
5. Give two incomparable elements in \((\mathcal P(\{a,b\}),\subseteq)\).

### Answers

1. Membership is \(x\in A\) and \(x\notin B\) and \(x\notin C\).
2. Reflexive \(a\mid a\); antisymmetric for positive integers; transitive.
3. Bijective; \(f^{-1}(y)=(y+2)/3\).
4. \(5\cdot4=20\).
5. \(\{a\}\) and \(\{b\}\).

## Quick revision

- Set equality: prove both inclusions.
- Equivalence: reflexive, symmetric, transitive.
- Partial order: reflexive, antisymmetric, transitive.
- Injection = no collisions; surjection = no codomain element missed.
- Inverse exists exactly for a bijection.
