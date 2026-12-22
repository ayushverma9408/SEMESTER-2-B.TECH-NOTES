# Lesson 18 — Special and Recursive Functions

> **Unit II: Set Theory, Functions and Algebraic Structures**  
> **Prerequisite:** Lessons 15–17 — Mappings, Function Types, Composition and Inverses  
> **Learning goal:** Recognize common special functions and understand functions defined recursively.

---

## 1. What are special functions?

Some functions appear frequently in discrete mathematics, computer science and algorithm analysis.

Important examples include:
- Constant functions
- Identity functions
- Floor and ceiling functions
- Absolute-value functions
- Characteristic (indicator) functions
- Factorial and Fibonacci functions

Understanding their definitions and properties makes later topics easier.

## 2. Constant function

A function $f:A\to B$ is constant if every input has the same output.

$$
\boxed{f(x)=c\quad\text{for every }x\in A}
$$

Example:

$$
f:\mathbb R\to\mathbb R,\qquad f(x)=7
$$

If the domain has at least two elements, a constant function is not injective. Its range is the single-element set $\{7\}$.

## 3. Identity function

The identity function on a set $A$ maps every element to itself:

$$
\boxed{I_A(x)=x}
$$

It is bijective, and its inverse is itself:

$$
I_A^{-1}=I_A
$$

Identity functions are important in composition because they leave a function unchanged.

## 4. Floor and ceiling functions

These functions convert real numbers into integers.

### Floor function

The floor of $x$, written $\lfloor x\rfloor$, is the greatest integer less than or equal to $x$.

$$
\boxed{\lfloor x\rfloor\leq x<\lfloor x\rfloor+1}
$$

Examples:

$$
\lfloor 3.7\rfloor=3
$$

$$
\lfloor -2.3\rfloor=-3
$$

### Ceiling function

The ceiling of $x$, written $\lceil x\rceil$, is the smallest integer greater than or equal to $x$.

$$
\boxed{\lceil x\rceil-1<x\leq\lceil x\rceil}
$$

Examples:

$$
\lceil 3.2\rceil=4
$$

$$
\lceil -2.3\rceil=-2
$$

**Important:** For negative non-integers, floor moves toward the smaller integer and ceiling moves toward the larger integer.

For every integer $n$:

$$
\lfloor n\rfloor=\lceil n\rceil=n
$$

## 5. Absolute-value function

The absolute value gives the non-negative distance of a real number from zero.

$$
\boxed{|x|=
\begin{cases}
x,&x\geq0\\
-x,&x<0
\end{cases}}
$$

Examples:

$$
|5|=5,\qquad|-5|=5
$$

Useful properties:

$$
|x|\geq0
$$

$$
|xy|=|x||y|
$$

$$
|x+y|\leq|x|+|y|
$$

The last inequality is called the triangle inequality.

## 6. Characteristic (indicator) function

For a subset $S$ of a universal set $A$, its characteristic function indicates whether an element belongs to $S$.

$$
\boxed{\chi_S(x)=
\begin{cases}
1,&x\in S\\
0,&x\notin S
\end{cases}}
$$

Example: Let $A=\{1,2,3,4\}$ and $S=\{1,3\}$.

Then:

| $x$ | $\chi_S(x)$ |
|---:|---:|
| 1 | 1 |
| 2 | 0 |
| 3 | 1 |
| 4 | 0 |

This converts a set-membership question into a numerical output.

## 7. Recursive functions

A recursive function is defined using:
1. One or more initial values (base cases).
2. A rule that defines later values using earlier values.

### Example: Factorial

For non-negative integers:

$$
0!=1
$$

$$
\boxed{n!=n(n-1)!,\qquad n\geq1}
$$

Calculate:

$$
1!=1\cdot0!=1
$$

$$
2!=2\cdot1!=2
$$

$$
3!=3\cdot2!=6
$$

$$
4!=4\cdot3!=24
$$

So:

$$
0!,1!,2!,3!,4!=1,1,2,6,24
$$

The base case is essential. Without it, repeated application would never reach a defined starting value.

## 8. Fibonacci function

The Fibonacci sequence is defined recursively by:

$$
F_0=0,\qquad F_1=1
$$

and:

$$
\boxed{F_n=F_{n-1}+F_{n-2},\qquad n\geq2}
$$

The first terms are:

| $n$ | $F_n$ |
|---:|---:|
| 0 | 0 |
| 1 | 1 |
| 2 | 1 |
| 3 | 2 |
| 4 | 3 |
| 5 | 5 |
| 6 | 8 |
| 7 | 13 |

Each new term is the sum of the previous two.

## 9. Recursive function vs closed-form function

A recursive definition describes a value using earlier values.

A closed form gives a direct expression in terms of $n$.

For example, the arithmetic sequence:

$$
a_0=2,\qquad a_n=a_{n-1}+3
$$

has the closed form:

$$
a_n=2+3n
$$

Both descriptions define the same sequence.

For factorial and Fibonacci numbers, recursive definitions are often simpler to state and compute step by step.

## 10. Recursion in computer science

Recursive mathematical definitions are closely connected to recursive algorithms.

A recursive algorithm:
1. Handles a base case directly.
2. Reduces a larger problem to smaller subproblems.
3. Combines or returns the results.

Example: factorial.

\`\`\`text
factorial(n):
    if n == 0:
        return 1
    return n * factorial(n - 1)
\`\`\`

For $n=4$, the calls reduce as:

$$
4!\to4\cdot3!\to4\cdot3\cdot2!\to
4\cdot3\cdot2\cdot1!\to24
$$

A correct recursive algorithm must make progress toward a base case.

## 11. Useful floor and ceiling identities

For real $x$ and integer $n$:

$$
\lfloor x+n\rfloor=\lfloor x\rfloor+n
$$

$$
\lceil x+n\rceil=\lceil x\rceil+n
$$

For every real $x$:

$$
\lfloor x\rfloor\leq x\leq\lceil x\rceil
$$

Also:

$$
\lceil x\rceil=-\lfloor -x\rfloor
$$

These identities are useful in discrete mathematics and algorithm analysis.

## 12. Common mistakes

1. **Floor of a negative number:** $\lfloor-2.3\rfloor=-3$, not $-2$.
2. **Ceiling of a negative number:** $\lceil-2.3\rceil=-2$.
3. **Forgetting base cases:** Recursive definitions need starting values.
4. **Confusing factorial values:** $0!=1$ by definition.
5. **Mixing sequence indices:** Fibonacci conventions must be read carefully; here $F_0=0,F_1=1$.
6. **Confusing characteristic function with a constant function:** Its output depends on membership in a chosen subset.

## 13. Quick revision sheet

| Function | Definition / key fact |
|---|---|
| Constant | $f(x)=c$ |
| Identity | $I_A(x)=x$ |
| Floor | Greatest integer $\leq x$ |
| Ceiling | Smallest integer $\geq x$ |
| Absolute value | Distance from zero |
| Characteristic | 1 inside a set, 0 outside |
| Factorial | $0!=1,\ n!=n(n-1)!$ |
| Fibonacci | $F_0=0,F_1=1,F_n=F_{n-1}+F_{n-2}$ |

## 14. Practice questions

1. Find $\lfloor4.8\rfloor$.
2. Find $\lfloor-4.8\rfloor$.
3. Find $\lceil-4.8\rceil$.
4. Find $|-12|$.
5. If $S=\{2,4\}$ and $A=\{1,2,3,4\}$, write the characteristic-function values for elements of $A$.
6. Calculate $5!$ using the recursive definition.
7. Write the first eight Fibonacci values starting from $F_0$.
8. What are the two essential parts of a recursive function definition?
9. State the identity function on a set $A$.
10. Explain why a recursive algorithm needs a base case.

<details>
<summary><strong>Answer check</strong></summary>

1. 4.
2. -5.
3. -4.
4. 12.
5. $\chi_S(1)=0,\chi_S(2)=1,\chi_S(3)=0,\chi_S(4)=1$.
6. $5!=5\cdot4!=120$.
7. $0,1,1,2,3,5,8,13$.
8. Initial value(s) and recursive rule.
9. $I_A(x)=x$ for every $x\in A$.
10. It provides a stopping condition and prevents endless recursive calls.

</details>

## 15. Exam-style questions

**2 marks**
- Define floor and ceiling functions.
- Define the characteristic function of a subset.
- State the recursive definition of factorial and Fibonacci numbers.

**3–4 marks**
- Evaluate floor and ceiling expressions, including negative values.
- Construct a characteristic function for a given finite set.
- Calculate terms of a recursively defined sequence.

**5 marks**
- Explain special functions used in discrete mathematics with examples.
- Define factorial and Fibonacci functions recursively and calculate specified values.
- Explain the relationship between recursive mathematical definitions and recursive algorithms.

---

## Before moving on

You should now be able to:
- evaluate constant, identity, floor, ceiling and absolute-value functions;
- construct characteristic functions;
- calculate factorial and Fibonacci values recursively;
- explain base cases and recursive rules;
- connect recursive definitions with recursive algorithms.

**Next topic:** Algebraic Structures — binary operations, semigroups, monoids and groups.