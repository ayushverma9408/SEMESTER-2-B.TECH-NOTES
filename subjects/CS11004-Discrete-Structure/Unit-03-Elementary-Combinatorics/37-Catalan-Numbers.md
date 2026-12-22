# Lesson 37 — Catalan Numbers

## 1. What are Catalan numbers?

Catalan numbers count structures that are balanced, nested or recursively split. Applications include balanced parentheses, full parenthesisations of ordered products, and shapes of full binary trees.

The sequence begins

$$1,1,2,5,14,42,132,\ldots$$

We use the indexing convention $C_0=1$.

## 2. Recurrence relation

$$C_0=1,\qquad
C_n=\sum_{i=0}^{n-1}C_iC_{n-1-i}\quad(n\geq1).$$

The sum considers every possible split into a left part of size $i$ and a right part of size $n-1-i$.

For example,

$$C_1=C_0C_0=1,$$

$$C_2=C_0C_1+C_1C_0=1+1=2,$$

$$C_3=C_0C_2+C_1C_1+C_2C_0=2+1+2=5,$$

and $C_4=5+2+2+5=14$.

## 3. Closed-form formula

$$\boxed{C_n=\frac{1}{n+1}\binom{2n}{n}
=\frac{(2n)!}{n!(n+1)!}}.$$

**Example:** Find $C_4$.

$$C_4=\frac{1}{5}\binom{8}{4}
=\frac{70}{5}=14.$$

## 4. Application: Balanced parentheses

A balanced-parentheses string has equal numbers of opening and closing brackets, and no prefix has more closing than opening brackets.

For two pairs, the valid strings are:
- (())
- ()()

There are 2, equal to $C_2$. For three pairs, there are 5, equal to $C_3$.

**Prefix test:** Scan from left to right. Add 1 for an opening bracket and subtract 1 for a closing bracket. Every running balance must be non-negative, and the final balance must be zero.

## 5. Application: Full parenthesisation

The number of ways to fully parenthesise a product of $m$ ordered factors is $C_{m-1}$.

For four factors $a,b,c,d$, the count is $C_3=5$.

| Ordered factors | Full parenthesisations |
|---:|---:|
| 1 | 1 |
| 2 | 1 |
| 3 | 2 |
| 4 | 5 |
| 5 | 14 |

The index is $m-1$ because $m$ factors are joined by $m-1$ binary operations.

## 6. Application: Full binary trees

The number of structurally different full binary-tree shapes with $n$ internal nodes is $C_n$. A full binary tree is one in which every internal node has exactly two children; left and right positions are distinguished.

For two internal nodes, the root's internal child can be on the left or right, giving 2 shapes: $C_2=2$.

## 7. Generating-function connection

Let $C(x)=C_0+C_1x+C_2x^2+\cdots$. The recurrence becomes

$$C(x)=1+xC(x)^2.$$

Solving the quadratic and choosing the solution with constant term 1 gives

$$C(x)=\frac{1-\sqrt{1-4x}}{2x}.$$

Its power-series coefficients are the Catalan numbers.

## 8. Common mistakes

- Forgetting the indexing convention $C_0=1$.
- Using $C_m$ instead of $C_{m-1}$ for $m$ ordered factors.
- Counting all strings with equal numbers of brackets without checking prefixes.
- Forgetting the factor $1/(n+1)$.
- Confusing a full binary tree with an arbitrary binary tree.

## 9. Quick revision

$$C_0=1,\qquad
C_n=\sum_{i=0}^{n-1}C_iC_{n-1-i},\qquad
C_n=\frac{1}{n+1}\binom{2n}{n}.$$

First values: $1,1,2,5,14,42,\ldots$

$n$ pairs of balanced parentheses are counted by $C_n$; $m$ ordered factors have $C_{m-1}$ full parenthesisations.

## 10. Practice

1. Find $C_5$.
2. How many balanced-parentheses strings have four pairs?
3. How many full parenthesisations are possible for five ordered factors?
4. State the Catalan recurrence.
5. Consider a string with opening, closing, closing, opening parentheses in that order. Is it balanced? Explain using the prefix test.

### Answers

1. $C_5=\frac{1}{6}\binom{10}{5}=42$.
2. $C_4=14$.
3. $C_4=14$.
4. $C_0=1$ and $C_n=\sum_{i=0}^{n-1}C_iC_{n-1-i}$.
5. No; the running balance becomes negative.

## 11. Exam questions

1. Define Catalan numbers and calculate the first five terms using the recurrence.
2. Count balanced strings with five pairs of parentheses.
3. Count full parenthesisations of six ordered factors.
4. Explain one application in binary trees.

**Checkpoint:** Identify whether the question gives pairs, internal nodes or factors before selecting the Catalan index.