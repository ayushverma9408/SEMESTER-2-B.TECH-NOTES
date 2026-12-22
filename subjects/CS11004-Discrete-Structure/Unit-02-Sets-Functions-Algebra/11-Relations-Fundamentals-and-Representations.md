# Lesson 11 — Relations: Fundamentals and Representations

> **Unit II: Set Theory, Functions and Algebraic Structures**  
> **Prerequisite:** Lessons 07–10 — Sets, Cartesian Products and Inductive Definitions  
> **Learning goal:** Understand binary relations, ordered pairs, domain, range and common ways to represent relations.

---

## 1. What is a relation?

A **binary relation** describes how elements of one set are connected to elements of another set.

Examples:
- A student is enrolled in a course.
- A number is less than another number.
- One city is connected to another city by a road.
- A person is a sibling of another person.

Mathematically, a relation from set $A$ to set $B$ is any subset of the Cartesian product $A\times B$.

$$
\boxed{R\subseteq A\times B}
$$

If $(a,b)\in R$, we say that $a$ is related to $b$, and write $aRb$.

## 2. Ordered pairs and Cartesian products

An ordered pair records two elements in a particular order.

$$
(a,b)=(c,d)\iff a=c\text{ and }b=d
$$

In general, $(a,b)\ne(b,a)$.

Let:

$$
A=\{1,2\},\qquad B=\{x,y\}
$$

Then:

$$
A\times B=\{(1,x),(1,y),(2,x),(2,y)\}
$$

A relation from $A$ to $B$ can select any subset of these pairs. For example:

$$
R=\{(1,x),(2,y)\}
$$

This relation connects 1 to $x$ and 2 to $y$.

If $|A|=m$ and $|B|=n$, then $A\times B$ contains $mn$ ordered pairs. Since a relation is any subset of this product, the number of possible relations from $A$ to $B$ is:

$$
\boxed{2^{mn}}
$$

## 3. Relations on a set

A relation **on** $A$ is a subset of $A\times A$:

$$
\boxed{R\subseteq A\times A}
$$

Example: Let $A=\{1,2,3\}$ and define:

$$
R=\{(1,1),(1,2),(2,3)\}
$$

This is a relation on $A$ because every ordered pair has both entries in $A$.

The relation need not contain every possible pair.

## 4. Domain and range

For a relation $R\subseteq A\times B$:

- The **domain** is the set of first components that actually appear.
- The **range** is the set of second components that actually appear.

For:

$$
R=\{(1,x),(1,y),(2,y)\}
$$

we have:

$$
\operatorname{Dom}(R)=\{1,2\}
$$

$$
\operatorname{Ran}(R)=\{x,y\}
$$

The range is always a subset of the codomain set $B$, but it need not equal $B$.

## 5. Inverse relation

The inverse relation reverses every ordered pair.

$$
R^{-1}=\{(b,a)\mid(a,b)\in R\}
$$

If:

$$
R=\{(1,x),(2,y)\}
$$

then:

$$
R^{-1}=\{(x,1),(y,2)\}
$$

The inverse of a relation from $A$ to $B$ is a relation from $B$ to $A$.

## 6. Ways to represent a relation

Consider:

$$
A=\{1,2,3\},\qquad R=\{(1,1),(1,2),(2,3)\}
$$

### 6.1 Roster (ordered-pair) form

Simply list all pairs:

$$
R=\{(1,1),(1,2),(2,3)\}
$$

### 6.2 Arrow diagram

Draw one node for each element of the source set and one for each element of the target set. Draw an arrow $a\to b$ whenever $(a,b)\in R$.

For the example:
- Draw an arrow from 1 to 1.
- Draw an arrow from 1 to 2.
- Draw an arrow from 2 to 3.

### 6.3 Matrix representation

If $A=\{a_1,a_2,\ldots,a_n\}$, the relation matrix $M_R=[m_{ij}]$ is defined by:

$$
m_{ij}=
\begin{cases}
1,&(a_i,a_j)\in R\\
0,&(a_i,a_j)\notin R
\end{cases}
$$

For $A=\{1,2,3\}$ and $R=\{(1,1),(1,2),(2,3)\}$:

$$
M_R=
\begin{bmatrix}
1&1&0\\
0&0&1\\
0&0&0
\end{bmatrix}
$$

Rows represent the first component; columns represent the second component.

### 6.4 Directed graph (digraph)

For a relation on a set, represent each element as a vertex. Draw a directed edge $a\to b$ for every pair $(a,b)\in R$.

- A pair $(a,a)$ creates a loop.
- A pair $(a,b)$ creates an arrow from $a$ to $b$.
- Opposite pairs $(a,b)$ and $(b,a)$ create arrows in both directions.

The digraph is useful for visually checking relation properties in the next lesson.

## 7. Counting relations

If $|A|=m$ and $|B|=n$, then:

$$
|A\times B|=mn
$$

Every one of these $mn$ pairs can either be included or excluded from a relation. Therefore:

$$
\boxed{\text{Number of relations from }A\text{ to }B=2^{mn}}
$$

For a set $A$ with $n$ elements, the number of relations **on** $A$ is:

$$
\boxed{2^{n^2}}
$$

### Worked example

If $A$ has 2 elements, the number of relations on $A$ is:

$$
2^{2^2}=2^4=\boxed{16}
$$

## 8. Worked examples

### Example 1 — Is this a relation from A to B?

Let $A=\{1,2\}$ and $B=\{a,b\}$. Consider:

$$
R=\{(1,a),(2,b)\}
$$

Every pair has its first component in $A$ and second component in $B$. Hence $R\subseteq A\times B$, so it is a relation from $A$ to $B$.

### Example 2 — Find domain, range and inverse

Let:

$$
R=\{(1,2),(1,3),(2,3),(3,1)\}
$$

Then:

$$
\operatorname{Dom}(R)=\{1,2,3\}
$$

$$
\operatorname{Ran}(R)=\{1,2,3\}
$$

$$
R^{-1}=\{(2,1),(3,1),(3,2),(1,3)\}
$$

### Example 3 — Write the relation matrix

Let $A=\{a,b\}$ and $R=\{(a,a),(a,b),(b,b)\}$.

Using row and column order $a,b$:

$$
M_R=
\begin{bmatrix}
1&1\\
0&1
\end{bmatrix}
$$

## 9. Common mistakes

1. **Confusing a relation with a function:** A relation may connect one element to several elements, or to none.
2. **Reversing ordered pairs:** $(a,b)$ and $(b,a)$ are generally different.
3. **Mixing domain and range:** Domain uses first components; range uses second components.
4. **Confusing range and codomain:** The range contains only outputs that actually occur.
5. **Wrong matrix orientation:** Rows correspond to first components and columns to second components.
6. **Counting relations as $mn$:** $mn$ counts pairs in the Cartesian product; the number of possible relations is $2^{mn}$.

## 10. Quick revision sheet

| Concept | Meaning / formula |
|---|---|
| Relation from $A$ to $B$ | Any subset of $A\times B$ |
| Relation on $A$ | Any subset of $A\times A$ |
| Domain | First components appearing |
| Range | Second components appearing |
| Inverse | Reverse every ordered pair |
| Relation matrix | 1 if pair belongs, otherwise 0 |
| Digraph | Vertices and directed edges |
| Number from $A$ to $B$ | $2^{|A||B|}$ |
| Number on an $n$-element set | $2^{n^2}$ |

## 11. Practice questions

1. Let $A=\{1,2\}$ and $B=\{p,q\}$. List $A\times B$.
2. Is $\{(1,p),(2,q)\}$ a relation from $A$ to $B$?
3. Find the domain and range of $R=\{(1,2),(1,3),(2,3)\}$.
4. Find $R^{-1}$ for the relation in Question 3.
5. Write the matrix of $R=\{(1,1),(1,2),(2,2)\}$ on $\{1,2\}$.
6. How many relations are possible from a 2-element set to a 3-element set?
7. How many relations are possible on a 3-element set?
8. Explain one difference between a relation and a function.

<details>
<summary><strong>Answer check</strong></summary>

1. $\{(1,p),(1,q),(2,p),(2,q)\}$.
2. Yes, it is a subset of $A\times B$.
3. Domain $\{1,2\}$; range $\{2,3\}$.
4. $\{(2,1),(3,1),(3,2)\}$.
5. $\begin{bmatrix}1&1\\0&1\end{bmatrix}$.
6. $2^{2\cdot3}=64$.
7. $2^{3^2}=512$.
8. A function assigns exactly one output to every input in its domain; a general relation need not.

</details>

## 12. Exam-style questions

**2 marks**
- Define a binary relation from $A$ to $B$.
- Define the domain and range of a relation.
- What is the inverse of a relation?

**3–4 marks**
- Represent a given relation using a matrix and a digraph.
- Find the domain, range and inverse of a relation.
- Calculate the number of relations possible on a finite set.

**5 marks**
- Explain the different representations of a relation with a suitable example.
- Given a relation on a finite set, construct its matrix and directed graph.

---

## Before moving on

You should now be able to:
- define relations using Cartesian products;
- find domain, range and inverse;
- represent relations as ordered pairs, matrices and digraphs;
- count possible relations on finite sets.

**Next lesson:** Properties of Relations — reflexive, irreflexive, symmetric, antisymmetric and transitive relations.