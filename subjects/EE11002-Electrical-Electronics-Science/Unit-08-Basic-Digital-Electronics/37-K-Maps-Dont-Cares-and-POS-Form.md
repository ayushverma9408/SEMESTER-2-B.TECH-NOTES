# Lesson 37 — K-Maps with Don't-Care Conditions and POS Form

## 1. Don't-care conditions

Some input combinations may never occur or their output may not matter. Mark these cells as \(X\), called don't-cares.

A don't-care may be treated as either 0 or 1, whichever gives a simpler expression. It is optional: do not include an \(X\) if it does not help form a larger group.

Example notation:

\[
F(A,B,C)=\Sigma m(1,3,7),\quad d(A,B,C)=\Sigma m(5).
\]

The cells 1, 3 and 7 must be covered. Cell 5 may be used if it helps.

## 2. POS versus SOP

- **SOP (sum of products):** group 1s; OR the resulting product terms.
- **POS (product of sums):** group 0s; AND the resulting sum terms.

For a POS group, variables that remain constant are written in brackets. If a variable is fixed at 0, write it uncomplemented; if fixed at 1, write it complemented. This is opposite to the literal rule used when deriving SOP terms.

Why? A sum term must become 0 on the grouped zero-cells.

## 3. Small POS example

For two variables, suppose \(F=0\) at minterms 0 and 1, and \(F=1\) at 2 and 3. The zero group has \(A=0\), while \(B\) changes. The corresponding sum term is \(A\).

Thus,

\[
\boxed{F=A}
\]

## 4. Don't-care strategy

1. Draw the K-map and enter required 1s (for SOP) or required 0s (for POS).
2. Mark don't-care cells as \(X\).
3. Use an \(X\) only if it expands a group or reduces the number of terms.
4. Never leave a required 1 uncovered in SOP or a required 0 uncovered in POS.
5. Do not force every \(X\) into a group.

## 5. Common exam traps

- Treating every don't-care as 1.
- Grouping zeros when the question asks for SOP.
- Applying SOP literal rules to POS.
- Forgetting that the final POS terms are multiplied together.
- Assuming a don't-care is an actual specified output.

## 6. Practice

1. In SOP minimization, which cells are grouped? **Answer:** 1s, optionally with useful don't-cares.
2. In POS minimization, which cells are grouped? **Answer:** 0s, optionally with useful don't-cares.
3. Must every don't-care be used? **Answer:** No.
4. For a POS group where \(A=1\) throughout, what literal appears? **Answer:** \(\bar A\).
5. What connects POS sum terms? **Answer:** AND.

## 7. Quick comparison

| Feature | SOP | POS |
|---|---|---|
| Group | 1s | 0s |
| Final operation | OR of products | AND of sums |
| Fixed 0 literal | complemented | uncomplemented |
| Fixed 1 literal | uncomplemented | complemented |

Always state whether you are finding SOP or POS before beginning the K-map.