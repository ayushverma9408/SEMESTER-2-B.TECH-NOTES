# Lesson 09 — Cardinality and Countability

> **Unit II: Set Theory, Functions and Algebraic Structures**  
> **Prerequisite:** Lessons 07–08 — Set Theory Fundamentals; Set Operations and Laws  
> **Learning goal:** Measure the size of finite sets, compare sizes of infinite sets, and understand countable and uncountable sets.

---

## 1. What is cardinality?

The **cardinality** of a set is the number of distinct elements in that set.

It is written as $|A|$ or sometimes $n(A)$.

Example:

$$
A=\{2,4,6,8,10\}
$$

There are five distinct elements, so:

$$
|A|=5
$$

Remember that repetition does not increase cardinality:

$$
|\{a,a,b,b,c\}|=|\{a,b,c\}|=3
$$

The order of elements also does not matter.

## 2. Cardinality of finite sets

A set is **finite** if its elements can be counted and the counting ends.

Examples:

- $\{a,b,c\}$ has cardinality 3.
- $\varnothing$ has cardinality 0.
- A set containing one element is called a singleton.

For finite sets, the following formulas are useful.

### 2.1 Subsets and power sets

If a set has $n$ elements, its power set contains $2^n$ subsets:

$$
\boxed{|\mathcal P(A)|=2^{|A|}}
$$

Example: If $A=\{p,q,r\}$, then:

$$
|\mathcal P(A)|=2^3=8
$$

Why? Each element has two independent choices: either it is included in a subset or it is not.

### 2.2 Cartesian product

For finite sets $A$ and $B$:

$$
\boxed{|A\times B|=|A|\cdot|B|}
$$

If $|A|=3$ and $|B|=4$, then $|A\times B|=12$.

### 2.3 Number of subsets of a fixed size

If a set has $n$ distinct elements, the number of ways to choose exactly $r$ of them is:

$$
\binom{n}{r}=\frac{n!}{r!(n-r)!}
$$

Example: The number of 2-element subsets of a 5-element set is:

$$
\binom{5}{2}=\frac{5!}{2!3!}=10
$$

This connects cardinality with combinations, which will be studied in Unit III.

## 3. Counting unions: inclusion-exclusion

For two finite sets:

$$
\boxed{|A\cup B|=|A|+|B|-|A\cap B|}
$$

The intersection is subtracted because its elements were counted twice when adding $|A|$ and $|B|$.

### Worked example

In a class of students:

- 28 study Mathematics.
- 20 study Physics.
- 8 study both.

The number studying at least one subject is:

$$
|M\cup P|=28+20-8=\boxed{40}
$$

If the class has 45 students, the number studying neither subject is:

$$
45-40=\boxed{5}
$$

For three finite sets:

$$
\begin{aligned}
|A\cup B\cup C|={}&|A|+|B|+|C|\\
&-|A\cap B|-|A\cap C|-|B\cap C|\\
&+|A\cap B\cap C|
\end{aligned}
$$

The pattern is: add individual sizes, subtract pairwise overlaps, then add the triple overlap back.

## 4. Comparing the sizes of sets

For finite sets, comparing sizes is straightforward. For infinite sets, we need a different idea.

Two sets $A$ and $B$ have the **same cardinality** if there is a one-to-one correspondence (a bijection) between them.

A bijection pairs every element of $A$ with exactly one element of $B$, with no element left unmatched on either side.

### Example: Natural numbers and even natural numbers

Let:

$$
\mathbb N=\{1,2,3,4,\ldots\}
$$

and:

$$
E=\{2,4,6,8,\ldots\}
$$

Define:

$$
f:\mathbb N\to E,\qquad f(n)=2n
$$

The pairing is:

| Natural number $n$ | Even number $2n$ |
|---:|---:|
| 1 | 2 |
| 2 | 4 |
| 3 | 6 |
| 4 | 8 |
| 5 | 10 |
| $\vdots$ | $\vdots$ |

Every natural number has exactly one paired even number, and every positive even number is paired.

Therefore, $f$ is a bijection and:

$$
\boxed{|\mathbb N|=|E|}
$$

This may feel surprising: the even natural numbers are only part of the natural numbers, yet both sets have the same cardinality.

**Key idea:** For infinite sets, a proper subset can have the same cardinality as the whole set.

## 5. Countably infinite sets

A set is **countably infinite** if its elements can be placed in a sequence:

$$
a_1,a_2,a_3,\ldots
$$

Equivalently, its elements can be put into one-to-one correspondence with $\mathbb N$.

Examples include:

- $\mathbb N=\{1,2,3,\ldots\}$.
- The set of even positive integers.
- The integers $\mathbb Z$.
- The rational numbers $\mathbb Q$.

A set that is finite or countably infinite is called **countable**.

### 5.1 Why are the integers countable?

The integers can be listed in this order:

$$
0,1,-1,2,-2,3,-3,\ldots
$$

Every integer appears at a finite position in the list. Thus the integers can be paired with natural numbers.

One possible bijection $f:\mathbb N\to\mathbb Z$ is:

$$
f(n)=
\begin{cases}
n/2,&n\text{ is even}\\
-(n-1)/2,&n\text{ is odd}
\end{cases}
$$

This particular formula lists $0,-1,1,-2,2,\ldots$ when $n=1,2,3,4,5,\ldots$; every integer appears exactly once.

Hence $\mathbb Z$ is countably infinite.

### 5.2 Why are rational numbers countable?

A rational number can be written as:

$$
\frac pq,\qquad p\in\mathbb Z,\ q\in\mathbb N
$$

Think of fractions arranged in a grid by numerator and denominator. We can traverse the grid diagonally and skip fractions that are duplicates of earlier ones, such as $2/2$ when $1/1$ has already appeared.

This gives a systematic listing of all rational numbers. Therefore:

$$
\boxed{\mathbb Q\text{ is countably infinite}}
$$

The proof requires care because each rational has many possible fraction representations, but the diagonal-listing idea establishes countability.

## 6. Uncountable sets

A set is **uncountable** if it is not finite and its elements cannot be listed in a sequence indexed by $\mathbb N$.

A major example is the set of real numbers in the interval $(0,1)$.

$$
(0,1)=\{x\in\mathbb R:0<x<1\}
$$

Georg Cantor's diagonal argument shows that no complete list of all real numbers in this interval is possible.

### The diagonal idea — an intuitive outline

Suppose someone claims to have listed every real number between 0 and 1 as an infinite decimal.

1. Look at the first digit after the decimal point in the first number.
2. Look at the second digit in the second number, the third digit in the third number, and so on.
3. Construct a new decimal by choosing each digit to differ from the corresponding diagonal digit.
4. The new number differs from the first listed number in its first decimal digit, from the second in its second digit, and so on.
5. Therefore, it is not anywhere in the claimed complete list.

This contradicts the claim that every number was listed.

Thus:

$$
\boxed{(0,1)\text{ is uncountable}}
$$

The real numbers $\mathbb R$ are also uncountable.

## 7. Countable vs uncountable — comparison

| Set | Cardinality type | Reason / idea |
|---|---|---|
| $\{1,2,3,4\}$ | Finite | Four elements |
| $\mathbb N$ | Countably infinite | Already listed in order |
| Even positive integers | Countably infinite | Pair $n$ with $2n$ |
| $\mathbb Z$ | Countably infinite | Can be listed by alternating signs |
| $\mathbb Q$ | Countably infinite | Can be listed systematically |
| $(0,1)$ | Uncountable | Cantor's diagonal argument |
| $\mathbb R$ | Uncountable | Contains an uncountable interval |

**Important distinction:** Countably infinite does not mean “small” in the everyday sense. It means that a one-to-one correspondence with the natural numbers exists.

## 8. Useful facts about countability

These facts are frequently used in discrete mathematics.

1. Every subset of a countable set is countable (it may be finite).
2. The union of two countable sets is countable.
3. A finite union of countable sets is countable.
4. The Cartesian product of two countable sets is countable.
5. The set of all finite strings over a finite alphabet is countable.

For example, $\mathbb N\times\mathbb N$ is countable: its ordered pairs can be listed diagonally:

$$
(1,1),(1,2),(2,1),(1,3),(2,2),(3,1),\ldots
$$

The diagonal traversal eventually reaches every pair of positive integers.

## 9. Common mistakes

1. **Confusing countable with finite:** Countable sets may be infinite.
2. **Assuming every infinite set is countable:** The real numbers are uncountable.
3. **Using a one-way mapping to prove equal cardinality:** A bijection must be both one-to-one and onto.
4. **Forgetting duplicate fractions:** Fractions such as $1/2$ and $2/4$ represent the same rational number.
5. **Misapplying inclusion-exclusion:** Pairwise intersections are subtracted, but the triple intersection is added back in the three-set formula.
6. **Confusing a proper subset with a smaller infinite cardinality:** A proper subset can have the same cardinality as an infinite set.

## 10. Worked examples

### Example 1 — Power set cardinality

A set $A$ has 6 elements. Find the number of subsets.

**Solution:**

$$
|\mathcal P(A)|=2^{|A|}=2^6=\boxed{64}
$$

### Example 2 — Number of ordered pairs

If $|A|=5$ and $|B|=7$, find $|A\times B|$.

**Solution:**

$$
|A\times B|=|A||B|=5\times7=\boxed{35}
$$

### Example 3 — Inclusion-exclusion

In a survey of 60 students, 35 like tea, 30 like coffee and 12 like both. Find the number who like neither.

**Solution:**

First find the number who like at least one:

$$
|T\cup C|=35+30-12=53
$$

Therefore, the number who like neither is:

$$
60-53=\boxed{7}
$$

### Example 4 — Compare two infinite sets

Show that the positive integers and positive multiples of 5 have the same cardinality.

Define:

$$
f(n)=5n
$$

This function is one-to-one: if $5a=5b$, then $a=b$.

It is onto the positive multiples of 5: every such number has the form $5n$ for some $n\in\mathbb N$.

Thus $f$ is a bijection, so the two sets have the same cardinality.

## 11. Quick revision sheet

| Concept | Key fact |
|---|---|
| Cardinality | Number of distinct elements |
| Power set | $|\mathcal P(A)|=2^{|A|}$ |
| Cartesian product | $|A\times B|=|A||B|$ for finite sets |
| Two-set inclusion-exclusion | $|A\cup B|=|A|+|B|-|A\cap B|$ |
| Same cardinality | A bijection exists |
| Countable | Finite or countably infinite |
| Countably infinite | Can be listed as a sequence |
| Uncountable | Cannot be listed in a sequence |
| Examples of countable sets | $\mathbb N,\mathbb Z,\mathbb Q$ |
| Example of uncountable set | $\mathbb R$ and $(0,1)$ |

## 12. Practice questions

1. Find the cardinality of $A=\{a,b,c,d,e\}$.
2. How many subsets does a set with 8 elements have?
3. If $|A|=4$ and $|B|=9$, find $|A\times B|$.
4. If $|A|=25$, $|B|=18$ and $|A\cap B|=7$, find $|A\cup B|$.
5. In a group of 80 students, 42 study CSE, 35 study ECE and 15 study both. How many study neither?
6. What is the difference between countable and countably infinite?
7. Give a bijection between $\mathbb N$ and the positive multiples of 3.
8. Is $\mathbb Z$ countable? Give the listing idea.
9. Is $(0,1)$ countable or uncountable?
10. Explain in one or two sentences why a proper subset of an infinite set can have the same cardinality as the full set.

<details>
<summary><strong>Answer check</strong></summary>

1. $5$.
2. $2^8=256$.
3. $4\times9=36$.
4. $25+18-7=36$.
5. At least one: $42+35-15=62$. Neither: $80-62=\boxed{18}$.
6. Countable means finite or countably infinite; countably infinite specifically means infinite and in bijection with $\mathbb N$.
7. $f(n)=3n$.
8. Yes. List $0,1,-1,2,-2,\ldots$.
9. Uncountable.
10. Infinite sets can be paired with some of their proper subsets by a bijection; for example, $n\mapsto2n$ pairs $\mathbb N$ with the even positive integers.

</details>

## 13. Exam-style questions

**2 marks**
- Define cardinality and countability.
- What is a countably infinite set? Give two examples.
- State the cardinality formula for a power set.

**3–4 marks**
- Prove that the positive integers and positive even integers have the same cardinality.
- Use inclusion-exclusion to solve a two-group survey problem.
- Explain why the integers are countable.

**5 marks**
- Explain Cantor's diagonal argument and state its conclusion.
- Show that the rational numbers are countable (outline the diagonal enumeration).
- Prove that the union of two countable sets is countable.

---

## Before moving on

You should now be able to:
- calculate cardinalities of finite sets, power sets and Cartesian products;
- apply inclusion-exclusion;
- explain how a bijection compares set sizes;
- distinguish countable and uncountable sets;
- identify standard examples such as $\mathbb N$, $\mathbb Z$, $\mathbb Q$ and $\mathbb R$.

**Next lesson:** Inductive Definitions — how sets and objects can be defined using a starting rule and recursive construction rules.
