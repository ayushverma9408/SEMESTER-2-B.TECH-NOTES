# Lesson 36 — Applications of Generating Functions

## 1. Counting with generating functions

A generating function can encode restrictions in a selection problem. The exponent records the total weight, and the coefficient records the number of ways to obtain that total.

If we may choose zero or one object of value 1, use $1+x$. If any non-negative number may be chosen, use

$$1+x+x^2+\cdots=\frac{1}{1-x}.$$

For objects of value 2, an unrestricted choice is

$$1+x^2+x^4+\cdots=\frac{1}{1-x^2}.$$

## 2. Product rule

For independent choices represented by $A(x)$ and $B(x)$, the combined choices are represented by $A(x)B(x)$. A term $x^i$ from the first factor and $x^j$ from the second produce $x^{i+j}$, so the weights add.

## 3. Worked example: Make total 4 using 1s and 2s

We may use any number of indistinguishable objects of value 1 and value 2:

$$G(x)=\frac{1}{1-x}\cdot\frac{1}{1-x^2}.$$

List the possibilities:
- zero 2s: four 1s;
- one 2: two 1s;
- two 2s: zero 1s.

There are **3 ways**. This is the coefficient of $x^4$ in $G(x)$.

## 4. Worked example: Restricted selection

Choose at most two objects of value 1 and any number of objects of value 3. How many ways make total 4?

The factors are $1+x+x^2$ and $1+x^3+x^6+\cdots=1/(1-x^3)$.

$$G(x)=(1+x+x^2)\frac{1}{1-x^3}.$$

The only way to obtain exponent 4 is $x^1\cdot x^3$. Thus there is **1 way**.

## 5. Non-negative integer solutions

Consider

$$x_1+x_2+\cdots+x_k=n,$$

where each variable is a non-negative integer. Each variable has generating function $1/(1-x)$. Multiplying $k$ independent factors gives

$$\frac{1}{(1-x)^k}
=\sum_{n=0}^{\infty}\binom{n+k-1}{k-1}x^n.$$

Therefore the number of solutions is

$$\boxed{\binom{n+k-1}{k-1}}.$$

This is the stars-and-bars formula, now derived using generating functions.

## 6. Coefficient notation

$[x^n]G(x)$ means the coefficient of $x^n$ in $G(x)$.

For example,

$$[x^3](1+x+x^2)(1+x^2+x^4+\cdots)=1,$$

because the only available exponent pair adding to 3 is $1+2$.

## 7. A reliable method

1. Identify the contribution of each permitted choice.
2. Write one factor for each independent choice.
3. Multiply the factors.
4. Extract the coefficient of the required power.
5. Explain what that coefficient counts.

## 8. Common mistakes

- Using an unrestricted factor when the number of objects is limited.
- Forgetting that $1+x^2+x^4+\cdots$ allows only even contributions.
- Confusing combinations of indistinguishable objects with arrangements.
- Extracting the wrong coefficient.
- Multiplying factors without checking independence.

## 9. Practice

1. Write the factor for choosing zero, one or two objects of value 2.
2. How many ways make total 3 using any number of 1s and 2s?
3. How many non-negative integer solutions satisfy $a+b+c=4$?
4. Find $[x^4](1+x^2+x^4)(1+x+x^2+\cdots)$.
5. If $a$ is 0, 1 or 2 and $b$ is any non-negative integer, write the generating function for $a+2b$.

### Answers

1. $1+x^2+x^4$.
2. 2 ways: $1+1+1$ and $1+2$.
3. $\binom{6}{2}=15$.
4. 3.
5. $(1+x+x^2)/(1-x^2)$.

## 10. Exam questions

1. Explain why multiplication represents independent choices.
2. Use generating functions to count ways to make total 5 using 1s and 2s.
3. Derive the number of non-negative integer solutions of $x_1+\cdots+x_k=n$.
4. Construct a generating function for a restricted selection problem.

**Checkpoint:** Turn a restriction into a factor and interpret the required coefficient.