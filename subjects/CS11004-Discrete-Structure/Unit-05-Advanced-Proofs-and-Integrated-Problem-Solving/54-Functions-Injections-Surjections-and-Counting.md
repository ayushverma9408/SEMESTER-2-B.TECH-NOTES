# Lesson 54 — Functions: Injections, Surjections and Counting

## 1. Definitions
A function f:A→B assigns exactly one output in B to each input in A.
- Injective: f(a)=f(b) implies a=b.
- Surjective: every element of B is attained.
- Bijective: both injective and surjective.

## 2. Worked examples
For f:R→R, f(x)=2x+3 is bijective. Given y, solve x=(y−3)/2; this proves surjectivity, and equality of outputs proves injectivity.

For g:R→R, g(x)=x² is not injective since g(1)=g(−1), and not surjective since negative reals are not outputs.

But h:R→[0,∞), h(x)=x² is surjective, still not injective.

## 3. Finite-set counting
If |A|=m and |B|=n, the number of functions A→B is \(n^m\): each of m inputs independently chooses one of n outputs.
If m>n, no injection A→B exists (pigeonhole principle).
If m<n, no surjection A→B exists.

## 4. Composition
If f:A→B and g:B→C, then (g∘f)(x)=g(f(x)).
Composition of injective functions is injective; composition of surjective functions is surjective.

## 5. Practice
1. Determine whether f:Z→Z, f(n)=n+5 is bijective.
2. Is x³ from R to R bijective?
3. How many functions exist from a 3-element set to a 2-element set?

**Answers:** 1) Yes; inverse m↦m−5. 2) Yes; strictly increasing and every real has a real cube root. 3) \(2^3=8\).

## Common trap
Injectivity depends on the stated domain and codomain, not only on the formula.