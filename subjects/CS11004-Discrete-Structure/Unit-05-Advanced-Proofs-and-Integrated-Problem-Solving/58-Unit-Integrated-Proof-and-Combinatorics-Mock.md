# Lesson 58 — Integrated Proof and Combinatorics Mock

**Suggested time:** 75 minutes · **Marks:** 30  
This is a supplementary practice paper, not an official institute examination.

## Section A — Short answers (5 × 2 = 10)

1. State the contrapositive of “if n² is odd, then n is odd.”
2. Define an equivalence relation.
3. How many functions are there from a 4-element set to a 3-element set?
4. State the pigeonhole principle.
5. Write the characteristic equation for aₙ−7aₙ₋₁+12aₙ₋₂=0.

## Section B — Problems (2 × 5 = 10)

6. Prove by induction that \(1+3+\cdots+(2n-1)=n^2\).
7. In a class of 80, 45 study discrete mathematics, 38 study programming, and 20 study both. Find how many study neither.

## Section C — Challenge (1 × 10 = 10)

8. Solve \(a_n-5a_{n-1}+6a_{n-2}=0\), a₀=1, a₁=4. Then calculate a₅.

## Worked answer key

1. If n is not odd (n is even), then n² is not odd (it is even).
2. Reflexive, symmetric and transitive relation.
3. \(3^4=81\).
4. If N objects are distributed among k boxes, one box contains at least \(\lceil N/k\rceil\) objects.
5. \(r^2-7r+12=0\).
6. Base n=1 holds. Assume sum through k is k². Add 2k+1: k²+2k+1=(k+1)².
7. Union=45+38−20=63; neither=80−63=17.
8. Characteristic roots are 2 and 3. General solution \(a_n=A2^n+B3^n\). Initial values give A=−1,B=2. Thus a₅=2(3⁵)−2⁵=486−32=454.

## Self-evaluation
- 26–30: strong command; revisit only errors.
- 20–25: good foundation; practise proof structure and recurrence algebra.
- 14–19: revise definitions and solve each unit's worked examples again.
- Below 14: return to the relevant foundation lessons before attempting another timed paper.

## Final checking routine
Check the domain and quantifiers in proofs, the stated conditions of counting formulas, initial values in recurrences, and whether a final answer actually satisfies the question.