# Lesson 17 — Composition and Inverse Functions

> **Unit II: Set Theory, Functions and Algebraic Structures**  
> **Prerequisite:** Lessons 15–16 — Functions and Their Types  
> **Learning goal:** Compose functions in the correct order and determine when an inverse function exists.

---

## 1. Composition of functions

Composition means applying one function and then applying another to the result.

Suppose:

$$
f:A\to B,\qquad g:B\to C
$$

The composition of $g$ after $f$ is:

$$
\boxed{(g\circ f)(x)=g(f(x))}
$$

The function $f$ is applied first, followed by $g$.

**Memory tip:** In $g\circ f$, read from right to left: first $f$, then $g$.

## 2. Worked example: Calculate a composition

Let:

$$
f(x)=2x+1,\qquad g(x)=x^2
$$

Then:

$$
(g\circ f)(x)=g(f(x))
$$

Substitute $f(x)=2x+1$ into $g$:

$$
\boxed{(g\circ f)(x)=(2x+1)^2}
$$

In the other order:

$$
(f\circ g)(x)=f(g(x))
$$

$$
\boxed{(f\circ g)(x)=2x^2+1}
$$

These are generally different.

For $x=1$:

$$
(g\circ f)(1)=9,\qquad(f\circ g)(1)=3
$$

Therefore, function composition is generally **not commutative**.

## 3. Conditions for composition

For $g\circ f$ to be defined, the outputs of $f$ must be valid inputs for $g$.

If:

$$
f:A\to B,\qquad g:B\to C
$$

then:

$$
g\circ f:A\to C
$$

More generally, the range of the first function must lie inside the domain of the second.

Always check the domains before composing functions.

## 4. Properties of composition

### Associativity

For compatible functions $f,g,h$:

$$
\boxed{h\circ(g\circ f)=(h\circ g)\circ f}
$$

Both sides apply $f$ first, then $g$, then $h$.

### Identity function

The identity function on a set $A$ is:

$$
I_A(x)=x
$$

For $f:A\to B$:

$$
f\circ I_A=f
$$

and:

$$
I_B\circ f=f
$$

### Injectivity and surjectivity

- If $f$ and $g$ are injective, then $g\circ f$ is injective.
- If $f$ and $g$ are surjective, then $g\circ f$ is surjective.
- If both are bijective, their composition is bijective.

## 5. Inverse function

An inverse function reverses the input-output mapping.

If $f:A\to B$ is bijective, its inverse is:

$$
\boxed{f^{-1}:B\to A}
$$

It satisfies:

$$
f^{-1}(f(x))=x\quad\text{for every }x\in A
$$

and:

$$
f(f^{-1}(y))=y\quad\text{for every }y\in B
$$

A function has an inverse function from its entire codomain to its entire domain exactly when it is bijective.

## 6. Finding an inverse algebraically

### Example

Let:

$$
f:\mathbb R\to\mathbb R,\qquad f(x)=3x-4
$$

**Step 1:** Write $y=f(x)$.

$$
y=3x-4
$$

**Step 2:** Solve for $x$.

$$
y+4=3x
$$

$$
x=\frac{y+4}{3}
$$

**Step 3:** Replace $y$ by $x$ in the final expression.

$$
\boxed{f^{-1}(x)=\frac{x+4}{3}}
$$

**Step 4:** Verify by composition.

$$
f^{-1}(f(x))=\frac{(3x-4)+4}{3}=x
$$

and:

$$
f(f^{-1}(x))=3\left(\frac{x+4}{3}\right)-4=x
$$

## 7. Why bijectivity is required

### Injectivity is needed

If two different inputs have the same output, reversing the mapping would not tell us which input to choose.

### Surjectivity is needed

If some element of the codomain is never reached, there is no original input to return for that element.

Thus both conditions are required for an inverse function $B\to A$.

A non-bijective function may still have an inverse relation, but that inverse relation is not a function from the full codomain to the full domain.

## 8. Inverse of a composition

If $f$ and $g$ are bijective and their composition is defined, then:

$$
\boxed{(g\circ f)^{-1}=f^{-1}\circ g^{-1}}
$$

Notice the reversed order.

To undo “first $f$, then $g$,” undo $g$ first and then undo $f$.

## 9. Worked examples

### Example 1 — Composition

Let $f(x)=x+3$ and $g(x)=2x$.

$$
(g\circ f)(x)=2(x+3)=2x+6
$$

$$
(f\circ g)(x)=2x+3
$$

### Example 2 — Inverse of a quadratic on a restricted domain

Let:

$$
f:[0,\infty)\to[0,\infty),\qquad f(x)=x^2
$$

This function is bijective on the stated sets.

Solving $y=x^2$ with $x\geq0$ gives:

$$
\boxed{f^{-1}(x)=\sqrt{x}}
$$

The restriction to non-negative inputs is important.

### Example 3 — A function without an inverse on the stated sets

Let:

$$
f:\mathbb R\to\mathbb R,\qquad f(x)=x^2
$$

It is not injective and not surjective, so it has no inverse function $\mathbb R\to\mathbb R$.

## 10. Common mistakes

1. **Wrong composition order:** $(g\circ f)(x)=g(f(x))$, not $f(g(x))$.
2. **Assuming commutativity:** Usually $g\circ f\ne f\circ g$.
3. **Ignoring domains:** The output of the first function must be accepted by the second.
4. **Finding an inverse without checking bijectivity:** The inverse may not exist on the stated sets.
5. **Forgetting domain restrictions:** The inverse of $x^2$ depends on restricting its domain.
6. **Reversing the inverse-composition formula incorrectly:** The order reverses.

## 11. Quick revision sheet

| Concept | Formula |
|---|---|
| Composition | $(g\circ f)(x)=g(f(x))$ |
| Identity | $I_A(x)=x$ |
| Left inverse property | $f^{-1}\circ f=I_A$ |
| Right inverse property | $f\circ f^{-1}=I_B$ |
| Inverse composition | $(g\circ f)^{-1}=f^{-1}\circ g^{-1}$ |
| Inverse exists on full sets | Exactly when $f$ is bijective |

## 12. Practice questions

Let $f(x)=2x+3$ and $g(x)=x^2$.

1. Find $(g\circ f)(x)$.
2. Find $(f\circ g)(x)$.
3. Evaluate $(g\circ f)(1)$.
4. Explain why composition is not generally commutative.
5. Find the inverse of $f(x)=5x-10$ on $\mathbb R$.
6. Does $f:\mathbb R\to\mathbb R$, $f(x)=x^2$ have an inverse function?
7. Find the inverse of $f:[0,\infty)\to[0,\infty)$, $f(x)=x^2$.
8. State the inverse of a composition of two bijections.

<details>
<summary><strong>Answer check</strong></summary>

1. $(2x+3)^2$.
2. $2x^2+3$.
3. $25$.
4. The order of application changes the result in general.
5. $f^{-1}(x)=\frac{x+10}{5}$.
6. No; it is not bijective.
7. $f^{-1}(x)=\sqrt{x}$.
8. $(g\circ f)^{-1}=f^{-1}\circ g^{-1}$.

</details>

## 13. Exam-style questions

**2 marks**
- Define composition of functions.
- Define an inverse function.
- State the condition for a function to possess an inverse from its codomain to its domain.

**3–4 marks**
- Calculate $f\circ g$ and $g\circ f$ for given functions.
- Find the inverse of a linear function.
- Verify an inverse using composition.

**5 marks**
- Prove that the composition of two injective functions is injective.
- Prove that the composition of two bijections is bijective.
- Derive the inverse-of-composition formula.

---

## Before moving on

You should now be able to:
- compose functions in the correct order;
- check compatibility of domains and codomains;
- use associativity and identity functions;
- find inverses algebraically;
- explain why bijectivity is necessary;
- reverse the order when inverting a composition.

**Next lesson:** Special and Recursive Functions.