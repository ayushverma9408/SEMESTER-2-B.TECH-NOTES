# Lesson 16 — Injective, Surjective and Bijective Functions

> **Unit II: Set Theory, Functions and Algebraic Structures**  
> **Prerequisite:** Lesson 15 — Mappings and Functions  
> **Learning goal:** Classify functions as one-to-one, onto or bijective, using definitions, diagrams and algebraic proofs.

---

## 1. Why classify functions?

A function assigns exactly one output to each input. But how do inputs and outputs correspond?

Three important possibilities are:
- Different inputs always produce different outputs.
- Every element in the codomain is reached.
- Both conditions hold.

These are called injectivity, surjectivity and bijectivity.

## 2. Injective (one-to-one) functions

A function $f:A\to B$ is **injective** if different inputs always have different outputs.

Equivalent definition:

$$
\boxed{f(a_1)=f(a_2)\implies a_1=a_2}
$$

No two distinct elements of the domain map to the same element.

### Example

Let $f:\mathbb Z\to\mathbb Z$ be:

$$
f(x)=2x
$$

If $f(a)=f(b)$, then:

$$
2a=2b\implies a=b
$$

So $f$ is injective.

### Non-example

Let $f:\mathbb Z\to\mathbb Z$ be $f(x)=x^2$.

Since:

$$
f(2)=4=f(-2)
$$

but $2\ne-2$, it is not injective.

## 3. Surjective (onto) functions

A function $f:A\to B$ is **surjective** if every element of the codomain is the output of at least one input.

$$
\boxed{\forall b\in B,\ \exists a\in A:f(a)=b}
$$

In other words:

$$
\operatorname{Range}(f)=B
$$

### Example

Let $f:\mathbb R\to\mathbb R$ be:

$$
f(x)=x^3
$$

For any $y\in\mathbb R$, choose $x=\sqrt[3]{y}$. Then $f(x)=y$.

Thus every real number is reached, so $f$ is surjective.

### Non-example

Let $f:\mathbb R\to\mathbb R$ be $f(x)=x^2$.

Its range is $[0,\infty)$, not all of $\mathbb R$. Negative real numbers are not reached, so it is not surjective.

## 4. Bijective functions

A function is **bijective** if it is both injective and surjective.

$$
\boxed{\text{Bijective}=\text{Injective}+\text{Surjective}}
$$

Every codomain element is reached exactly once.

### Example

Let:

$$
f:\mathbb R\to\mathbb R,\qquad f(x)=x+5
$$

- Injective: if $a+5=b+5$, then $a=b$.
- Surjective: for any $y\in\mathbb R$, choose $x=y-5$. Then $f(x)=y$.

Therefore, $f$ is bijective.

## 5. Visual intuition

Think about arrows from the domain to the codomain.

- **Injective:** No two arrows end at the same codomain element.
- **Surjective:** Every codomain element receives at least one arrow.
- **Bijective:** Every codomain element receives exactly one arrow.

A function can be:
- injective but not surjective;
- surjective but not injective;
- both;
- neither.

## 6. Domain and codomain change the classification

Consider:

$$
f(x)=x^2
$$

### Case A

$$
f:\mathbb R\to\mathbb R
$$

Not injective and not surjective.

### Case B

$$
f:[0,\infty)\to[0,\infty)
$$

Injective and surjective, hence bijective.

The formula is unchanged, but the domain and codomain are different. Function properties must always be checked with the stated sets.

## 7. How to prove injectivity

Start with arbitrary $a,b$ in the domain and assume:

$$
f(a)=f(b)
$$

Then use algebra to show:

$$
a=b
$$

If this works for all $a,b$, the function is injective.

To disprove injectivity, find two distinct inputs with the same output.

## 8. How to prove surjectivity

Take an arbitrary element $y$ in the codomain.

Solve:

$$
y=f(x)
$$

for $x$, then show the resulting $x$ belongs to the domain.

If every $y$ has such a preimage, the function is surjective.

To disprove surjectivity, identify one codomain element that cannot be reached.

## 9. Worked examples

### Example 1 — Injective but not surjective

Let:

$$
f:\mathbb Z\to\mathbb Z,\qquad f(x)=2x
$$

It is injective because $2a=2b$ implies $a=b$.

It is not surjective because no odd integer is an output.

### Example 2 — Surjective but not injective

Let:

$$
f:\mathbb R\to[0,\infty),\qquad f(x)=x^2
$$

Every non-negative real number has a square root, so it is surjective.

But $f(1)=f(-1)$ with $1\ne-1$, so it is not injective.

### Example 3 — Bijective

Let:

$$
f:\mathbb Z\to\mathbb Z,\qquad f(x)=x-7
$$

If $a-7=b-7$, then $a=b$, so it is injective.

For any $y\in\mathbb Z$, choose $x=y+7$. Then $f(x)=y$, so it is surjective.

Therefore, it is bijective.

## 10. Finite-set counting facts

Let $|A|=m$ and $|B|=n$.

- If $m>n$, no injective function $A\to B$ exists.
- If $m<n$, no surjective function $A\to B$ exists.
- If $m=n$ and a function is injective, it is also surjective.
- If $m=n$ and a function is surjective, it is also injective.

For finite sets of equal size, injectivity and surjectivity are equivalent.

## 11. Common mistakes

1. **Confusing injective with surjective:** Injective concerns repeated outputs; surjective concerns covering the codomain.
2. **Ignoring the codomain:** Onto depends on the declared codomain.
3. **Using a few sample values as proof:** General proofs must use arbitrary inputs or outputs.
4. **Claiming $x^2$ is always non-injective:** On $[0,\infty)$ it is injective.
5. **Forgetting to verify the chosen preimage is in the domain:** This is essential in a surjectivity proof.

## 12. Quick revision sheet

| Type | Test |
|---|---|
| Injective | $f(a)=f(b)\Rightarrow a=b$ |
| Surjective | Every $y$ in codomain has a preimage |
| Bijective | Both injective and surjective |
| Not injective | Two distinct inputs share an output |
| Not surjective | At least one codomain element is missed |

## 13. Practice questions

Classify each function as injective, surjective, both or neither.

1. $f:\mathbb R\to\mathbb R$, $f(x)=x+2$.
2. $f:\mathbb R\to\mathbb R$, $f(x)=x^2$.
3. $f:\mathbb R\to[0,\infty)$, $f(x)=x^2$.
4. $f:\mathbb Z\to\mathbb Z$, $f(x)=2x$.
5. $f:\mathbb R\to\mathbb R$, $f(x)=x^3$.
6. Can there be an injective function from a 5-element set to a 3-element set?
7. Can there be a surjective function from a 3-element set to a 5-element set?
8. State the condition for a function to be bijective.

<details>
<summary><strong>Answer check</strong></summary>

1. Bijective.
2. Neither.
3. Surjective but not injective.
4. Injective but not surjective.
5. Bijective.
6. No.
7. No.
8. It must be both injective and surjective.

</details>

## 14. Exam-style questions

**2 marks**
- Define injective, surjective and bijective functions.
- Give an example of an injective function that is not onto.
- Why does surjectivity depend on the codomain?

**3–4 marks**
- Test a function for injectivity and surjectivity.
- Prove that a specified function is one-to-one.
- Show that a function is onto by finding a preimage for arbitrary $y$.

**5 marks**
- Classify a function with a complete proof.
- Explain the relationship between injectivity and surjectivity for finite sets of equal size.

---

## Before moving on

You should now be able to:
- define injective, surjective and bijective functions;
- prove or disprove injectivity;
- prove or disprove surjectivity;
- explain why domain and codomain matter;
- use finite-set size arguments.

**Next lesson:** Composition and Inverse Functions.