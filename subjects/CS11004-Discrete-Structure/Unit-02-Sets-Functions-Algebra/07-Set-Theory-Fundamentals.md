# Lesson 07 — Set Theory Fundamentals

> **Unit II: Set Theory, Functions and Algebraic Structures**  
> **Learning goal:** Understand what a set is, how to describe sets, and how to compare sets using membership, subsets, equality and power sets.

---

## 1. Why do we study sets?

A set is a mathematical way to collect distinct objects into one group.

Examples:
- The set of vowels in English: \(\{a,e,i,o,u\}\)
- The set of even natural numbers less than 10: \(\{2,4,6,8\}\)
- The set of students enrolled in a course.

Sets are useful in discrete mathematics because relations, functions, graphs, probability and databases can all be described using collections of objects.

## 2. What is a set?

A **set** is a well-defined collection of distinct objects. The objects inside a set are called its **elements** or **members**.

We usually name sets using capital letters such as \(A,B,S\), and write their elements inside curly braces.

Example:

\[
A=\{2,4,6,8\}
\]

Here, \(2,4,6,8\) are elements of \(A\).

### Membership symbols

- \(x\in A\): \(x\) is an element of \(A\).
- \(x\notin A\): \(x\) is not an element of \(A\).

For the set above, \(4\in A\), but \(5\notin A\).

**Important:** A collection is well-defined when we can decide unambiguously whether a particular object belongs to it. “The set of small numbers” is not well-defined until “small” is given a precise meaning.

## 3. Ways to represent a set

### 3.1 Roster or tabular form

List every element between braces.

\[
V=\{a,e,i,o,u\}
\]

This is convenient when the set has a small number of elements.

### 3.2 Set-builder form

Describe the property that every element must satisfy.

\[
E=\{x\in\mathbb{N}\mid x\text{ is even and }x<10\}
\]

Read the symbol \(\mid\) as “such that”.

The same set in roster form is:

\[
E=\{2,4,6,8\}
\]

The symbol \(\mathbb{N}\) can have different conventions across textbooks. In these notes, we will state explicitly when zero is included. For this example, the result is unchanged either way.

### 3.3 Descriptive form

Describe the collection in words.

Example: “The set of positive multiples of 3 less than 15.”

Its roster form is \(\{3,6,9,12\}\).

## 4. Basic types of sets

### 4.1 Empty set

A set containing no elements is called the **empty set** or **null set**.

Symbols: \(\varnothing\) or \(\{\}\).

Example:

\[
A=\{x\in\mathbb{N}\mid x<0\}=\varnothing
\]

Do not confuse \(\varnothing\) with \(\{\varnothing\}\):
- \(\varnothing\) has zero elements.
- \(\{\varnothing\}\) has one element, and that element is the empty set.

### 4.2 Singleton set

A set containing exactly one element is a singleton.

\[
A=\{7\}
\]

### 4.3 Finite and infinite sets

A set is **finite** if its elements can be counted and the count ends.

\[
A=\{1,2,3,4\}
\]

A set is **infinite** if it does not have a finite number of elements.

\[
\mathbb{N}=\{1,2,3,\ldots\}
\]

### 4.4 Equal sets

Two sets are equal if they contain exactly the same elements.

\[
A=\{1,2,3\},\quad B=\{3,2,1\}
\]

Therefore, \(A=B\).

The order of elements does not matter, and repeated listing does not create new elements:

\[
\{1,1,2,3\}=\{1,2,3\}
\]

### 4.5 Universal set

The **universal set**, usually written \(U\), is the complete collection of objects currently being considered.

For example, if we are discussing the numbers from 1 to 10, we may choose:

\[
U=\{1,2,3,4,5,6,7,8,9,10\}
\]

The universal set depends on the problem; there is no single universal set for every situation.

## 5. Subsets

A set \(A\) is a **subset** of \(B\) if every element of \(A\) is also an element of \(B\).

Notation:

\[
A\subseteq B
\]

Example:

\[
A=\{1,2\},\quad B=\{1,2,3,4\}
\]

Since every element of \(A\) occurs in \(B\), \(A\subseteq B\).

### How to test a subset

To prove \(A\subseteq B\):
1. Take an arbitrary element \(x\in A\).
2. Use the definition of \(A\) to understand what \(x\) satisfies.
3. Show that \(x\) must also belong to \(B\).
4. Conclude \(A\subseteq B\).

To disprove it, find just one element of \(A\) that is not in \(B\). This element is called a **counterexample**.

### Proper subset

If \(A\subseteq B\) and \(A\ne B\), then \(A\) is a **proper subset** of \(B\).

Some books use \(A\subset B\) for a proper subset, while others use it for an ordinary subset. To avoid ambiguity, these notes use:
- \(A\subseteq B\): subset, equality allowed.
- \(A\subsetneq B\): proper subset, equality not allowed.

### Two important facts

1. Every set is a subset of itself: \(A\subseteq A\).
2. The empty set is a subset of every set: \(\varnothing\subseteq A\).

Why is the second fact true? There is no element in the empty set that could violate the subset condition. This is called a **vacuous truth**.

## 6. Power set

The **power set** of \(A\), written \(\mathcal{P}(A)\), is the set containing all subsets of \(A\).

Example:

\[
A=\{a,b\}
\]

Its subsets are:
- \(\varnothing\)
- \(\{a\}\)
- \(\{b\}\)
- \(\{a,b\}\)

Therefore,

\[
\mathcal{P}(A)=\{\varnothing,\{a\},\{b\},\{a,b\}\}
\]

Notice that the elements of a power set are themselves sets.

### Number of subsets

If a finite set has \(n\) distinct elements, then:

\[
\boxed{|\mathcal{P}(A)|=2^n}
\]

Reason: for each element, there are two independent choices:
- include it in a subset;
- do not include it.

For \(n\) elements, the total number of choices is \(2\times2\times\cdots\times2=2^n\).

Example: If \(A=\{1,2,3\}\), then it has \(2^3=8\) subsets.

## 7. Worked examples

### Example 1 — Convert set-builder form to roster form

Write the set

\[
A=\{x\in\mathbb{Z}\mid -2\le x<3\}
\]

in roster form.

**Solution:** The integers satisfying the condition are \(-2,-1,0,1,2\).

\[
\boxed{A=\{-2,-1,0,1,2\}}
\]

### Example 2 — Check whether a set is a subset

Let \(A=\{2,4\}\) and \(B=\{2,4,6,8\}\). Is \(A\subseteq B\)?

**Solution:** Both elements of \(A\), namely 2 and 4, are present in \(B\). Hence:

\[
\boxed{A\subseteq B}
\]

### Example 3 — Find a power set

Find \(\mathcal{P}(\{p,q,r\})\).

**Solution:** List subsets by their size.

- Zero elements: \(\varnothing\)
- One element: \(\{p\},\{q\},\{r\}\)
- Two elements: \(\{p,q\},\{p,r\},\{q,r\}\)
- Three elements: \(\{p,q,r\}\)

Thus,

\[
\begin{aligned}
\mathcal{P}(A)=\{&\varnothing,\{p\},\{q\},\{r\},\\
&\{p,q\},\{p,r\},\{q,r\},\{p,q,r\}\}
\end{aligned}
\]

There are \(8=2^3\) subsets.

### Example 4 — Distinguish an element from a subset

Let \(A=\{1,2,\{3\}\}\). Decide whether \(3\in A\), \(\{3\}\in A\), and \(\{3\}\subseteq A\).

**Solution:**
- \(3\notin A\), because the element listed is the set \(\{3\}\), not the number 3.
- \(\{3\}\in A\), because it appears as one complete element.
- \(\{3\}\subseteq A\), because its only element, 3, is not in \(A\). Therefore this statement is false.

So the answers are **No, Yes, No**.

## 8. Common mistakes to avoid

1. **Mixing up \(\in\) and \(\subseteq\):** Membership asks whether an object is an element; subset asks whether every element of one set belongs to another.
2. **Thinking order matters:** \(\{1,2\}=\{2,1\}\).
3. **Counting duplicates:** \(\{a,a,b\}\) has two distinct elements.
4. **Forgetting the empty set:** Every set has the empty set as a subset.
5. **Confusing \(\varnothing\) and \(\{\varnothing\}\):** Their cardinalities are 0 and 1 respectively.
6. **Forgetting the whole set:** Every set is one of its own subsets.

## 9. Quick revision sheet

| Concept | Meaning / fact |
|---|---|
| \(x\in A\) | \(x\) is an element of \(A\) |
| \(A\subseteq B\) | Every element of \(A\) belongs to \(B\) |
| \(A\subsetneq B\) | Proper subset |
| \(\varnothing\) | Set with no elements |
| \(|A|\) | Cardinality: number of distinct elements (for finite sets) |
| \(\mathcal{P}(A)\) | Set of all subsets of \(A\) |
| \(|\mathcal{P}(A)|\) | \(2^{|A|}\), when \(A\) is finite |
| \(A=B\) | \(A\subseteq B\) and \(B\subseteq A\) |

## 10. Practice questions

Try these before checking the answers.

1. Write the set of odd positive integers less than 10 in roster form.
2. Express \(\{2,4,6,8\}\) in set-builder form using positive integers.
3. If \(A=\{a,b,c\}\), how many elements does \(\mathcal{P}(A)\) contain?
4. List all subsets of \(\{x,y\}\).
5. Is \(\varnothing\subseteq\{1,2\}\)?
6. Is \(\{1,3\}\subseteq\{1,2,3,4\}\)?
7. Are \(\{a,b,a\}\) and \(\{b,a\}\) equal?
8. If \(A=\{1,\{2\}\}\), is \(2\in A\)? Is \(\{2\}\in A\)?
9. If \(|A|=5\), find the number of proper subsets of \(A\).
10. Explain why \(\{0\}\ne\varnothing\).

<details>
<summary><strong>Answer check</strong></summary>

1. \(\{1,3,5,7,9\}\)
2. \(\{x\in\mathbb{Z}^{+}\mid x\text{ is even and }2\le x\le8\}\)
3. \(2^3=8\)
4. \(\varnothing,\{x\},\{y\},\{x,y\}\)
5. Yes.
6. Yes.
7. Yes; duplicates do not matter.
8. \(2\notin A\), but \(\{2\}\in A\).
9. \(2^5-1=31\). The only subset excluded is the set itself.
10. \(\{0\}\) contains one element, while \(\varnothing\) contains none.

</details>

## 11. Exam-style questions

**2 marks**
- Define a set and explain the meaning of \(x\in A\).
- Define a power set.
- Distinguish between an empty set and a singleton set.

**3–4 marks**
- Convert a set-builder description into roster form and vice versa.
- Find the power set of a set containing three elements.
- Explain subset and proper subset with examples.

**5 marks**
- Prove that if \(A\subseteq B\) and \(B\subseteq A\), then \(A=B\).
- If a finite set has \(n\) elements, explain why its power set has \(2^n\) elements.

---

## Before moving on

You should now be able to:
- represent a set in roster and set-builder forms;
- distinguish elements from subsets;
- test subset and equality statements;
- identify empty, finite, infinite and universal sets;
- construct a power set and count its elements.

**Next lesson:** Set Operations and Laws — union, intersection, difference, complement, symmetric difference and Cartesian product.
