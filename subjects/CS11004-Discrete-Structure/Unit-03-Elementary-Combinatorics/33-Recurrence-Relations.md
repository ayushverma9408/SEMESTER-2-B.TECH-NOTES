# Lesson 33 — Recurrence Relations

> **Unit III: Elementary Combinatorics**  
> **Goal:** Describe a sequence using earlier terms and initial conditions.

## 1. What is a recurrence relation?

A recurrence relation defines each term of a sequence using one or more earlier terms.

Example:

$$a_n=a_{n-1}+3,\qquad a_0=2$$

The initial value is $a_0=2$. Then:

- $a_1=2+3=5$
- $a_2=5+3=8$
- $a_3=8+3=11$

So the sequence begins $2,5,8,11,\ldots$.

A recurrence needs enough initial conditions to determine the sequence uniquely.

## 2. Order of a recurrence

The **order** is the number of previous terms needed.

- $a_n=2a_{n-1}+1$ is first order.
- $a_n=a_{n-1}+a_{n-2}$ is second order.
- $a_n=3a_{n-1}-2a_{n-3}$ is third order.

For a recurrence involving $a_{n-2}$, usually two initial values are required.

## 3. Linear and non-linear recurrences

A recurrence is linear if previous sequence terms appear only to the first power and are not multiplied together.

Linear example:

$$a_n=4a_{n-1}-3a_{n-2}+n$$

Non-linear examples:

$$a_n=(a_{n-1})^2+1$$

$$a_n=a_{n-1}a_{n-2}+2$$

## 4. Homogeneous and non-homogeneous

A linear recurrence is **homogeneous** when there is no separate forcing term depending only on $n$.

Homogeneous:

$$a_n=5a_{n-1}-6a_{n-2}$$

Non-homogeneous:

$$a_n=5a_{n-1}-6a_{n-2}+2^n$$

The added $2^n$ is the forcing term.

## 5. Modelling with recurrences

**Example 1: A growing savings sequence.** Start with 100 points and add 10 each round:

$$a_0=100,\qquad a_n=a_{n-1}+10$$

**Example 2: A simple branching count.** If each stage's count is twice the previous stage's count and the first count is 1:

$$a_0=1,\qquad a_n=2a_{n-1}$$

Thus $1,2,4,8,\ldots$.

**Example 3: Fibonacci sequence.** Each term after the first two is the sum of the previous two:

$$F_0=0,\quad F_1=1,\quad F_n=F_{n-1}+F_{n-2}\ (n\geq2)$$

The sequence is $0,1,1,2,3,5,8,\ldots$.

## 6. Iteration (expanding the recurrence)

Consider:

$$a_n=a_{n-1}+4,\qquad a_0=3$$

Expand:

$$a_n=a_{n-2}+4+4=a_{n-2}+8$$

Continuing until the initial term:

$$a_n=a_0+4n=3+4n$$

This gives an explicit formula, not just a recursive definition.

## 7. Common mistakes

- Forgetting initial conditions.
- Confusing the order with the degree.
- Calling a recurrence homogeneous when it has an independent forcing term.
- Starting Fibonacci at a different index without stating the convention.
- Giving a recurrence that does not match the described process.

## 8. Practice

1. Find the first four terms if $a_0=4$ and $a_n=a_{n-1}+2$.
2. State the order of $a_n=3a_{n-1}-a_{n-2}$.
3. Is $a_n=2a_{n-1}+n$ homogeneous?
4. Is $a_n=(a_{n-1})^2$ linear?
5. Write the Fibonacci recurrence with initial values.
6. Find an explicit formula for $a_0=5$, $a_n=a_{n-1}+3$.
7. How many initial values are normally needed for a second-order recurrence?

<details>
<summary><strong>Answer check</strong></summary>

1. $4,6,8,10$. 2. Second order. 3. No; $n$ is a forcing term. 4. No. 5. $F_0=0,F_1=1,F_n=F_{n-1}+F_{n-2}$. 6. $a_n=5+3n$. 7. Two.

</details>

## 9. Exam practice

**2 marks:** Define recurrence relation and order.  
**3–4 marks:** Classify a recurrence as linear/non-linear and homogeneous/non-homogeneous.  
**5 marks:** Form a recurrence from a counting situation and calculate initial terms or derive a simple explicit expression.

**Next:** Solving Linear Recurrence Relations.