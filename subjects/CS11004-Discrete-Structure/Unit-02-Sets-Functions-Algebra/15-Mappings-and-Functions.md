# Lesson 15 — Mappings and Functions

> **Unit II: Set Theory, Functions and Algebraic Structures**  
> **Prerequisite:** Lessons 07–14 — Sets and Relations  
> **Learning goal:** Understand functions as special relations and identify domain, codomain, range and common types of functions.

---

## 1. Why do we need functions?

A function is a rule that assigns an output to every allowed input.

Examples:
- Each student has a roll number.
- Each natural number is assigned its square.
- Each product has a price.
- Each character in a string has a position.

Functions are essential in mathematics and computer science because they describe predictable input-output relationships.

## 2. Definition of a function

Let $A$ and $B$ be two sets. A function $f$ from $A$ to $B$ assigns **exactly one** element of $B$ to every element of $A$.

We write:

$$
\boxed{f:A\to B}
$$

For every $a\in A$, there must exist one and only one $b\in B$ such that $f(a)=b$.

A function is therefore a special kind of relation.

### Two conditions to remember

1. **Every input must have an output.**
2. **An input cannot have two different outputs.**

Different inputs are allowed to have the same output.

## 3. Domain, codomain and range

Consider:

$$
A=\{1,2,3\},\qquad B=\{a,b,c,d\}
$$

Define:

$$
f(1)=a,\quad f(2)=b,\quad f(3)=b
$$

Then:

- **Domain:** the set of allowed inputs, $A=\{1,2,3\}$.
- **Codomain:** the declared target set, $B=\{a,b,c,d\}$.
- **Range (image):** the outputs actually obtained, $\{a,b\}$.

Therefore:

$$
\operatorname{Range}(f)=\{a,b\}\subseteq B
$$

The range need not equal the codomain.

## 4. Function vs general relation

Let $A=\{1,2\}$ and $B=\{x,y\}$.

### Example 1

$$
R_1=\{(1,x),(2,y)\}
$$

This is a function from $A$ to $B$: each input appears exactly once as a first component.

### Example 2

$$
R_2=\{(1,x),(1,y),(2,x)\}
$$

This is not a function because input 1 has two different outputs.

### Example 3

$$
R_3=\{(1,x)\}
$$

This is not a function from all of $A$ to $B$ because input 2 has no output.

## 5. Ways to represent a function

A function can be represented using:

1. **Formula:** $f(x)=x^2$.
2. **Ordered pairs:** $f=\{(1,1),(2,4),(3,9)\}$ for a finite domain.
3. **Table:** a list of inputs and corresponding outputs.
4. **Arrow diagram:** arrows from each input to its unique output.
5. **Graph:** points $(x,f(x))$ in the coordinate plane.

Each representation must satisfy the function rule.

## 6. Functions defined by formulas

A formula alone does not fully specify a function. The domain and codomain matter.

For example:

$$
f:\mathbb R\to\mathbb R,\qquad f(x)=x^2
$$

is a valid function. Its range is $[0,\infty)$.

But:

$$
g:\mathbb R\to\mathbb R,\qquad g(x)=\frac{1}{x}
$$

is not defined for $x=0$, so it is not a function from all of $\mathbb R$ to $\mathbb R$ as written.

We can correct the domain:

$$
g:\mathbb R\setminus\{0\}\to\mathbb R,\qquad g(x)=\frac1x
$$

## 7. Image and preimage

For a subset $S\subseteq A$, its image is:

$$
f(S)=\{f(x)\mid x\in S\}
$$

For a subset $T\subseteq B$, its preimage is:

$$
f^{-1}(T)=\{x\in A\mid f(x)\in T\}
$$

Here $f^{-1}(T)$ means the preimage of a set; it can be defined even when the function does not have an inverse function.

### Worked example

Let $f:\mathbb Z\to\mathbb Z$ be $f(x)=x^2$ and let $S=\{-2,1,3\}$.

Then:

$$
f(S)=\{4,1,9\}=\{1,4,9\}
$$

If $T=\{1,4\}$, then:

$$
f^{-1}(T)=\{-2,-1,1,2\}
$$

because these are exactly the integers whose squares are 1 or 4.

## 8. Number of functions between finite sets

Suppose $|A|=m$ and $|B|=n$.

Each of the $m$ elements of $A$ can independently be assigned any of the $n$ elements of $B$.

Therefore:

$$
\boxed{\text{Number of functions from }A\text{ to }B=n^m}
$$

### Example

If $A$ has 2 elements and $B$ has 3 elements:

$$
3^2=\boxed{9}
$$

functions are possible.

## 9. Worked examples

### Example 1 — Is the mapping a function?

Let $A=\{1,2,3\}$ and $B=\{p,q\}$. Consider:

$$
f=\{(1,p),(2,q),(3,p)\}
$$

Every element of $A$ appears exactly once as a first component. Hence this is a function from $A$ to $B$.

### Example 2 — Find range

Let $f:\{1,2,3,4\}\to\{1,4,9,16,25\}$ be $f(x)=x^2$.

The range is:

$$
\{1,4,9,16\}
$$

The codomain contains 25 as well, but 25 is not attained.

### Example 3 — Find the domain restriction

For $f(x)=\sqrt{x-2}$ over the real numbers, we need:

$$
x-2\geq0\implies x\geq2
$$

So the natural real domain is $[2,\infty)$.

## 10. Common mistakes

1. **Allowing an input to have two outputs:** This violates the function definition.
2. **Leaving an input without an output:** A function must be defined on its entire stated domain.
3. **Assuming different inputs need different outputs:** They do not; that is an injectivity condition.
4. **Confusing codomain with range:** The range contains actual outputs; the codomain is declared.
5. **Ignoring domain restrictions:** Denominators, square roots and logarithms may restrict inputs.
6. **Treating every relation as a function:** A general relation need not satisfy the two function conditions.

## 11. Quick revision sheet

| Concept | Meaning |
|---|---|
| Function | Every input has exactly one output |
| Domain | Set of inputs |
| Codomain | Declared target set |
| Range | Set of outputs actually attained |
| Image of $S$ | Outputs of elements in $S$ |
| Preimage of $T$ | Inputs whose outputs lie in $T$ |
| Number of functions | $n^m$ if $|A|=m, |B|=n$ |

## 12. Practice questions

1. Define a function from $A$ to $B$.
2. Is $\{(1,a),(2,b),(3,a)\}$ a function from $\{1,2,3\}$ to $\{a,b\}$?
3. Is $\{(1,a),(1,b),(2,a)\}$ a function from $\{1,2\}$ to $\{a,b\}$?
4. Find the range of $f(x)=x^2$ for domain $\{-2,-1,0,1,2\}$.
5. If $|A|=3$ and $|B|=2$, how many functions from $A$ to $B$ exist?
6. Find the natural real domain of $f(x)=\sqrt{5-x}$.
7. Explain the difference between range and codomain.
8. Find the preimage of $\{1,9\}$ under $f:\mathbb Z\to\mathbb Z$, $f(x)=x^2$.

<details>
<summary><strong>Answer check</strong></summary>

1. A relation assigning exactly one output in $B$ to every input in $A$.
2. Yes.
3. No; input 1 has two outputs.
4. $\{0,1,4\}$.
5. $2^3=8$.
6. $(-\infty,5]$.
7. Codomain is the declared target set; range is the set of attained outputs.
8. $\{-3,-1,1,3\}$.

</details>

## 13. Exam-style questions

**2 marks**
- Define a function and state its two conditions.
- Distinguish domain, codomain and range.
- What is the image of a subset under a function?

**3–4 marks**
- Determine whether a given relation is a function.
- Find the domain and range of a function defined by a formula.
- Count the number of functions between two finite sets.

**5 marks**
- Explain different representations of functions with examples.
- Given a function and subsets of its domain/codomain, calculate image and preimage.

---

## Before moving on

You should now be able to:
- distinguish functions from general relations;
- identify domain, codomain and range;
- determine valid domains for common formulas;
- calculate images and preimages;
- count functions between finite sets.

**Next lesson:** Injective, Surjective and Bijective Functions.