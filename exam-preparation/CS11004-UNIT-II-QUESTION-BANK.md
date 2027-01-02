# CS11004 — Unit II Question Bank
## Set Theory, Functions and Algebraic Structures

> **Coverage:** Official CS11004 Unit II syllabus and the 20 Unit II lessons (Lessons 07–26) in the subject repository.  
> **Question provenance:** All questions in this bank are **ORIGINAL-PRACTICE** unless explicitly stated otherwise. They are not represented as copied textbook exercises, assignment questions or verified PYQs. Use the original tutorial and assignment PDFs in their own order.

---

## 1. Syllabus checklist

- [ ] Set notation, subsets, power sets and set operations
- [ ] Cardinality; finite, countable and uncountable sets
- [ ] Inductive definitions
- [ ] Relations, representations and properties
- [ ] Equivalence relations, equivalence classes and partitions
- [ ] Partial orders, posets and well-ordered sets; Hasse diagrams
- [ ] Mappings; injections, surjections and bijections
- [ ] Composition, inverse and special/recursive functions
- [ ] Binary operations and their properties
- [ ] Semigroups, monoids, groups and subgroups
- [ ] Rings and fields
- [ ] Vector spaces, subspaces, span, independence, basis and dimension
- [ ] Lattices and Boolean algebra

## 2. Formula and theorem sheet

### Sets and cardinality

For finite sets:
$$|A\cup B|=|A|+|B|-|A\cap B|.$$
$$|A\times B|=|A||B|,\qquad |\mathcal P(A)|=2^{|A|}.$$

- $A=B$ iff $A\subseteq B$ and $B\subseteq A$.
- $A\setminus B=A\cap B^c$.
- $(A\cup B)^c=A^c\cap B^c$ and $(A\cap B)^c=A^c\cup B^c$.
- A set is countably infinite if it can be put in bijection with $\mathbb N$; countable is often used to mean finite or countably infinite.
- For finite sets, an injection $A\to B$ implies $|A|\le |B|$; a bijection implies equal cardinalities.

### Relations and orders

A relation $R$ on $A$ is a subset of $A\times A$.

- Reflexive: $aRa$ for every $a$.
- Symmetric: $aRb\Rightarrow bRa$.
- Antisymmetric: $aRb$ and $bRa\Rightarrow a=b$.
- Transitive: $aRb$ and $bRc\Rightarrow aRc$.
- Equivalence relation = reflexive + symmetric + transitive.
- Partial order = reflexive + antisymmetric + transitive.
- Equivalence classes partition the underlying set.
- In a poset, a Hasse diagram omits loops, transitive edges and arrowheads; higher elements are placed above lower elements.

### Functions

For $f:A\to B$:

- Injective: $f(a_1)=f(a_2)\Rightarrow a_1=a_2$.
- Surjective: every $b\in B$ has a preimage in $A$.
- Bijective: both injective and surjective; precisely when an inverse function $f^{-1}:B\to A$ exists.
- $(g\circ f)(x)=g(f(x))$; composition is evaluated right to left.
- $(g\circ f)^{-1}=f^{-1}\circ g^{-1}$ when both inverses exist.
- For finite sets, if $|A|=|B|$, injective iff surjective.

### Algebraic structures

- Binary operation on $S$: a function $S\times S\to S$ (closure is built in).
- Associative: $(a*b)*c=a*(b*c)$.
- Identity $e$: $e*a=a*e=a$.
- Inverse of $a$: an element $a^{-1}$ with $a*a^{-1}=a^{-1}*a=e$.
- Semigroup: nonempty set with an associative binary operation.
- Monoid: semigroup with identity.
- Group: monoid in which every element has an inverse.
- Abelian group: group whose operation is commutative.
- Ring: additive abelian group with associative multiplication and distributivity; conventions about multiplicative identity vary, so state the convention used.
- Field: commutative ring with identity in which every nonzero element has a multiplicative inverse.

### Vector spaces and lattices

- Subspace test: nonempty $W$ is a subspace if $au+bv\in W$ for all $u,v\in W$ and scalars $a,b$.
- Span = all linear combinations; basis = linearly independent spanning set; dimension = number of vectors in a finite basis.
- Lattice: every pair has a meet (GLB, $a\wedge b$) and join (LUB, $a\vee b$).
- Boolean algebra is a bounded, distributive, complemented lattice.

---

## 3. Worked examples

### Example 1 — Set identity by element-wise proof

Prove $A\setminus(B\cup C)=(A\setminus B)\cap(A\setminus C)$.

**Solution.** Let $x$ be arbitrary.
$$
x\in A\setminus(B\cup C)
\iff x\in A\text{ and }x\notin B\cup C
$$
$$
\iff x\in A,\ x\notin B,\ x\notin C
\iff x\in(A\setminus B)\cap(A\setminus C).
$$
Both inclusions follow from the equivalence, so the sets are equal.

### Example 2 — Cardinality and power set

If $|A|=4$, $|B|=7$ and $|A\cap B|=2$, find $|A\cup B|$ and the number of subsets of $A$.

**Solution.**
$$|A\cup B|=4+7-2=9,\qquad |\mathcal P(A)|=2^4=16.$$

### Example 3 — Equivalence relation and classes

On $\mathbb Z$, define $a\sim b$ iff $a-b$ is divisible by 4. Show it is an equivalence relation and list the classes.

**Solution.** Reflexivity follows since $a-a=0$ is divisible by 4. If $4\mid(a-b)$, then $4\mid(b-a)$, giving symmetry. If $4\mid(a-b)$ and $4\mid(b-c)$, then $4\mid(a-c)$, giving transitivity. The four classes are $[0],[1],[2],[3]$ modulo 4, containing integers with the corresponding remainders.

### Example 4 — Poset and Hasse diagram description

Consider the positive divisors of 12 ordered by divisibility: $D=\{1,2,3,4,6,12\}$. Identify the cover relations.

**Solution.** The cover pairs are $1\prec2$, $1\prec3$, $2\prec4$, $2\prec6$, $3\prec6$, $4\prec12$ and $6\prec12$. A Hasse diagram places 1 at the bottom, 2 and 3 above it, 4 and 6 above those, and 12 at the top. Edges such as $1\to4$ are omitted because they are transitive.

### Example 5 — Injectivity, surjectivity and inverse

Let $f:\mathbb R\to\mathbb R$ be $f(x)=3x-5$. Determine its type and inverse.

**Solution.** If $f(x_1)=f(x_2)$, then $3x_1-5=3x_2-5$, hence $x_1=x_2$; it is injective. For any $y\in\mathbb R$, choose $x=(y+5)/3$, so $f(x)=y$; it is surjective. Thus it is bijective and
$$f^{-1}(y)=\frac{y+5}{3}.$$

### Example 6 — Composition

Let $f(x)=x+2$ and $g(x)=x^2$. Find $g\circ f$ and $f\circ g$.

**Solution.**
$$
(g\circ f)(x)=g(x+2)=(x+2)^2,
\quad
(f\circ g)(x)=f(x^2)=x^2+2.
$$
They are generally different; composition is not commutative.

### Example 7 — Group test

Show that $(\mathbb Z_6,+_6)$ is an abelian group.

**Solution.** Addition modulo 6 is closed and associative. The identity is 0. Each element has an additive inverse: $0\leftrightarrow0$, $1\leftrightarrow5$, $2\leftrightarrow4$, and $3\leftrightarrow3$. Addition modulo 6 is commutative. Therefore it is an abelian group.

### Example 8 — Subspace, basis and dimension

Let $W=\{(x,y,z)\in\mathbb R^3:x+y+z=0\}$. Find a basis and dimension.

**Solution.** The condition gives $z=-x-y$, so
$$
(x,y,z)=x(1,0,-1)+y(0,1,-1).
$$
The two displayed vectors are linearly independent and span $W$. Hence they form a basis and $\dim W=2$.

---

## 4. Original practice questions

### A. Sets, cardinality and inductive definitions

1. Let $A=\{1,2,\{3\}\}$. Decide whether $3\in A$, $\{3\}\in A$ and $\{3\}\subseteq A$.
2. If $|S|=5$, how many proper subsets does $S$ have?
3. Let $A=\{1,2,3,4\}$ and $B=\{3,4,5\}$. Find $A\cup B$, $A\cap B$, $A\setminus B$ and $B\setminus A$.
4. Prove the identity $A\cap(B\cup C)=(A\cap B)\cup(A\cap C)$.
5. If $|A|=22$, $|B|=17$ and $|A\cup B|=31$, find $|A\cap B|$.
6. If $|A|=3$ and $|B|=4$, find $|A\times B|$ and $|\mathcal P(A\times B)|$.
7. Explain why $\mathbb Z$ is countably infinite by describing an enumeration.
8. Give a one-to-one correspondence between $\mathbb N_0$ and the even nonnegative integers.
9. Define the set of nonnegative multiples of 3 recursively, giving a basis clause and a recursive clause.
10. For the recursive sequence $a_0=2$, $a_{n+1}=2a_n+1$, calculate $a_1,a_2,a_3$.

### B. Relations, equivalence and orders

11. On $A=\{1,2,3\}$, let $R=\{(1,1),(2,2),(3,3),(1,2),(2,1)\}$. Test reflexivity, symmetry, antisymmetry and transitivity.
12. On $\mathbb Z$, define $aRb$ iff $a\le b$. Which of the four relation properties hold?
13. On $\mathbb Z$, define $aRb$ iff $a-b$ is even. Prove that $R$ is an equivalence relation.
14. List the equivalence classes of congruence modulo 3 on $\mathbb Z$.
15. State the relationship between equivalence relations and partitions.
16. On $\{1,2,3,6\}$, order by divisibility. List all cover relations for its Hasse diagram.
17. Is divisibility on positive integers a partial order? Justify using the three axioms.
18. Distinguish a minimal element from a least element in a poset.
19. Is every totally ordered set a poset? Is every poset totally ordered? Explain.
20. Give an example of a well-ordered set and explain why every nonempty subset has a least element.

### C. Functions

21. Let $f:\mathbb Z\to\mathbb Z$ be $f(n)=n+4$. Test injectivity and surjectivity.
22. Let $f:\math R\to\math R$ be $f(x)=x^2$. Test injectivity and surjectivity, giving counterexamples where appropriate.
23. Let $f:\math R\to[0,\infty)$ be $f(x)=x^2$. Is it injective? Is it surjective?
24. Let $f:A\to B$ be bijective. Explain why its inverse is a function from $B$ to $A$.
25. If $f(x)=2x+1$ and $g(x)=x-3$, find $f\circ g$ and $g\circ f$.
26. If $f(x)=5x-10$, find $f^{-1}(x)$.
27. Define a recursive function by $F(0)=1$ and $F(n+1)=2F(n)+3$. Find $F(1),F(2),F(3)$.
28. For finite sets $A,B$ with $|A|=|B|$, prove that an injective function $f:A\to B$ is also surjective.

### D. Algebraic structures, vector spaces, lattices and Boolean algebra

29. On $\mathbb Z$, define $a*b=a+b+1$. Check closure and associativity; find the identity.
30. On $\mathbb Z$, define $a*b=a+b$. Is $(\mathbb Z,*)$ a semigroup, monoid or group?
31. Is $(\mathbb Z,\times)$ a group? Identify the failed group requirement(s).
32. Show that the nonzero real numbers form an abelian group under multiplication.
33. In $(\mathbb Z_8,+_8)$, find the additive inverse of each element.
34. State the defining properties of a ring and a field, and give one example of each.
35. Explain why $\mathbb Q$ is a field but $\mathbb Z$ is not a field under the usual operations.
36. Test whether $W=\{(x,y)\in\mathbb R^2:y=2x\}$ is a subspace of $\mathbb R^2$.
37. Determine whether $(1,1)$ and $(2,2)$ are linearly independent in $\mathbb R^2$.
38. Find a basis and dimension of $W=\{(x,y,z)\in\mathbb R^3:x-y=0\}$.
39. In the divisibility poset of $D=\{1,2,3,6}$, find the meet and join of 2 and 3. Is this poset a lattice?
40. Simplify the Boolean expression $A+\overline A B$ and state the laws used.

---

## 5. Answer key

1. $3\notin A$; $\{3\}\in A$; $\{3\}\nsubseteq A$ because $3\notin A$.
2. $2^5-1=31$.
3. Union $\{1,2,3,4,5\}$; intersection $\{3,4\}$; differences $\{1,2\}$ and $\{5\}$.
4. For arbitrary $x$, membership in either side is equivalent to $x\in A$ and ($x\in B$ or $x\in C$).
5. $22+17-31=8$.
6. $|A\times B|=12$ and its power set has $2^{12}=4096$ elements.
7. One enumeration is $0,1,-1,2,-2,3,-3,\ldots$ (adjust the first term if $\mathbb N$ starts at 1).
8. $f(n)=2n$ is a bijection from $\math N_0$ to the even nonnegative integers.
9. Basis: $0$ belongs. Recursive rule: if $m$ belongs, then $m+3$ belongs; no other elements are admitted.
10. $a_1=5$, $a_2=11$, $a_3=23$.
11. Reflexive, symmetric and transitive; not antisymmetric because $(1,2)$ and $(2,1)$ occur but $1\ne2$. (Transitivity holds within the two-element class and the singleton 3.)
12. Reflexive, antisymmetric and transitive; not symmetric.
13. Reflexive since $a-a=0$ is even; symmetric since the negative of an even integer is even; transitive since a sum of even integers is even.
14. $[0]=\{3k:k\in\mathbb Z\}$, $[1]=\{3k+1:k\in\mathbb Z\}$, $[2]=\{3k+2:k\in\mathbb Z\}$.
15. Every equivalence relation partitions the set into disjoint equivalence classes; every partition defines an equivalence relation by “belong to the same block”.
16. $1\prec2$, $1\prec3$, $2\prec6$, $3\prec6$.
17. Yes: $a\mid a$; if $a\mid b$ and $b\mid a$ for positive integers then $a=b$; divisibility is transitive.
18. Minimal means no distinct element lies below it; least means it lies below every element. A least element, if present, is unique and minimal; minimal elements need not be unique.
19. Yes; total order is a partial order with comparability added. No; a poset may contain incomparable elements.
20. Example $\mathbb N_0$ with usual $\le$. Every nonempty subset has a smallest natural number by the well-ordering principle.
21. Injective and surjective; inverse map is $m\mapsto m-4$.
22. Neither: $f(1)=f(-1)$ with $1\ne-1$; no negative real number is in its image.
23. Surjective onto $[0,\infty)$, but not injective because $f(x)=f(-x)$ for nonzero $x$.
24. Bijectivity gives exactly one preimage for each element of $B$, so assigning that unique preimage defines a function $f^{-1}:B\to A$.
25. $(f\circ g)(x)=2x-5$; $(g\circ f)(x)=2x-2$.
26. $y=5x-10\Rightarrow x=(y+10)/5$, so $f^{-1}(x)=(x+10)/5$.
27. $F(1)=5$, $F(2)=13$, $F(3)=29$.
28. An injection maps $|A|$ distinct elements to $|A|$ distinct elements of $B$. Since $|A|=|B|$, its image contains all elements of $B$, so it is onto.
29. Closed on integers. Associative: $(a*b)*c=a+b+c+2=a*(b*c)$. Identity is $-1$ because $a+(-1)+1=a$.
30. Semigroup and monoid: addition is associative and identity is 0. Not a group because most integers have no additive inverse? Correction: under addition every integer has inverse $-a$, so it **is an abelian group**.
31. Not a group: multiplication on $\mathbb Z$ has identity 1, but most elements (e.g. 2) have no multiplicative inverse in $\mathbb Z$.
32. Multiplication is closed on $\mathbb R\setminus\{0\}$, associative and commutative; identity 1; inverse of $a$ is $1/a$.
33. $0\leftrightarrow0$, $1\leftrightarrow7$, $2\leftrightarrow6$, $3\leftrightarrow5$, and $4\leftrightarrow4$.
34. Ring: additive abelian group, associative multiplication and distributivity (mention whether identity is required by the convention). Example $\mathbb Z$. Field: commutative ring with identity and inverses for every nonzero element. Example $\math Q$.
35. Every nonzero rational has a rational reciprocal; 2 has no multiplicative inverse in $\mathbb Z$.
36. Yes. It contains $(0,0)$ and is closed under linear combinations: $a(x_1,2x_1)+b(x_2,2x_2)=(ax_1+bx_2,2(ax_1+bx_2))$.
37. Dependent because $(2,2)=2(1,1)$.
38. $y=x$, so $(x,y,z)=x(1,1,0)+z(0,0,1)$. Basis ${(1,1,0),(0,0,1)}$; dimension 2.
39. Meet $=\gcd(2,3)=1$; join $=\operatorname{lcm}(2,3)=6$. Every pair in this divisor poset has a meet and join in $D$, so it is a lattice.
40. $A+\overline A B=(A+\overline A)(A+B)=1\cdot(A+B)=A+B$, using distributivity and complement/identity laws.

---

## 6. 50-mark mock examination

**Suggested time:** 90 minutes. **Total:** 50 marks. All questions are original mock questions, not a claimed past paper.

### Section A — Short answer (5 × 2 = 10)

1. Define an equivalence relation and name its three properties. (2)
2. Define a bijection. (2)
3. What is a monoid? (2)
4. Define the meet and join of two elements in a poset. (2)
5. State the formula for the cardinality of a finite power set. (2)

### Section B — Medium answer (4 × 5 = 20)

6. Let $A=\{1,2,3,4,5\}$ and $B=\{4,5,6,7\}$. Find union, intersection, both differences and verify one De Morgan identity using $U=\{1,2,3,4,5,6,7,8\}$. (5)
7. On $\math Z$, define $a\sim b$ iff $a-b$ is divisible by 5. Prove that this is an equivalence relation and state the number of equivalence classes. (5)
8. Let $f:\mathbb R\to\mathbb R$ be $f(x)=4x+7$. Prove it is bijective and find its inverse. (5)
9. Test whether $(\math Z_5,+_5)$ is a group. Identify its identity and inverses. (5)

### Section C — Long answer (2 × 10 = 20)

10. Consider $D=\{1,2,3,4,6,12\}$ ordered by divisibility. (a) Draw/describe its Hasse diagram and list cover relations. (4) (b) Find meet and join of 4 and 6. (2) (c) Explain why this poset is a lattice. (4)
11. Let $W=\{(x,y,z)\in\mathbb R^3:x+y+z=0\}$. (a) Prove that $W$ is a subspace. (4) (b) Find a basis. (4) (c) State its dimension and justify. (2)

### Mock answer outline

1. Reflexive, symmetric, transitive.
2. A function that is both injective and surjective.
3. A set with an associative binary operation and an identity.
4. Meet = greatest lower bound; join = least upper bound.
5. $2^n$ for a set of $n$ elements.
6. Union $\{1,2,3,4,5,6,7\}$; intersection $\{4,5\}$; differences $\{1,2,3\}$ and $\{6,7\}$. $A^c=\{6,7,8\}$, $B^c=\{1,2,3,8\}$, so $(A\cup B)^c=\{8\}=A^c\cap B^c$.
7. Same modular proof as Practice 13; five classes, represented by residues 0 through 4.
8. Injective by cancellation. For arbitrary $y$, choose $x=(y-7)/4$; inverse $f^{-1}(y)=(y-7)/4$.
9. Addition modulo 5 is closed, associative and commutative; identity 0; inverses: 0↔0, 1↔4, 2↔3. Hence abelian group.
10. Covers: $1\prec2$, $1\prec3$, $2\prec4$, $2\prec6$, $3\prec6$, $4\prec12$, $6\prec12$. Meet(4,6)=2; join(4,6)=12. Every pair of divisors has its gcd and lcm in $D$.
11. If $u,v\in W$ and $a,b\in\mathbb R$, coordinate sum of $au+bv$ is zero, so it is closed under linear combinations and contains zero. Write $z=-x-y$: $(x,y,z)=x(1,0,-1)+y(0,1,-1)$. These two vectors are independent, hence basis; dimension 2.

---

## 7. Common mistakes to avoid

1. Confusing element membership ($\in$) with subset ($\subseteq$).
2. Treating a relation as an equivalence relation without checking all three properties.
3. Confusing antisymmetry with asymmetry.
4. Omitting transitive edges incorrectly when drawing a Hasse diagram; remove only edges implied by transitivity.
5. Calling a minimal element the least element.
6. Testing a function without stating its domain and codomain.
7. Assuming $f(x)=f(-x)$ automatically means every function is non-injective; it is a counterexample only when $x\ne -x$ in the domain.
8. Reversing composition order: $g\circ f$ means apply $f$ first.
9. Assuming closure and associativity alone make a group; identity and inverses are also required.
10. Forgetting that the multiplicative inverse requirement in a field applies only to nonzero elements.
11. Checking only addition closure when testing a vector subspace.
12. Confusing a lattice with a totally ordered set.

## 8. Readiness tracker

- [ ] I can prove set identities using arbitrary-element arguments.
- [ ] I can calculate finite cardinalities and power-set sizes.
- [ ] I can write and evaluate simple recursive definitions.
- [ ] I can test all four standard relation properties.
- [ ] I can derive equivalence classes and partitions.
- [ ] I can draw a Hasse diagram and identify minimal/least and maximal/greatest elements.
- [ ] I can prove injectivity and surjectivity from definitions.
- [ ] I can compute compositions and inverses.
- [ ] I can distinguish semigroups, monoids, groups, rings and fields.
- [ ] I can test a subspace and find a simple basis and dimension.
- [ ] I can find meets and joins and simplify Boolean expressions.

**Completion standard:** Solve the practice set without looking at the key, then attempt the mock under timed conditions. Rework every incorrect proof and every missed axiom check.
