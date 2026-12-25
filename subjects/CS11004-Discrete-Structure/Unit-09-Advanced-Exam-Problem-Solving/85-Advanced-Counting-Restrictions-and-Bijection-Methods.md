# Lesson 85 — Advanced Counting: Restrictions and Bijection Methods

## 1. Count by building a valid object

For strings, positions are often the easiest way to count. For subsets, choose included elements. For distributions, use stars and bars. For restrictions, count the complement or split into disjoint cases.

## 2. Strings with no equal adjacent symbols

Suppose an alphabet has q symbols and strings have length n, with adjacent symbols required to differ.

- First position: q choices.
- Every later position: q−1 choices.

Total:
\[
q(q-1)^{n-1}.
\]
For q=4 and n=5, the count is \(4\cdot3^4=324\).

## 3. Strings with at least one specified symbol

For length n strings over q symbols, with one distinguished symbol:
\[
q^n-(q-1)^n.
\]
For length 6 over 10 digits, at least one zero:
\[
10^6-9^6=1,000,000-531,441=468,559.
\]
This is a string count; leading zero is allowed unless the question says “integer”.

## 4. Bijection as a counting proof

A bijection pairs each object in one set with exactly one object in another. Therefore the two sets have equal cardinality.

Example: Subsets of an n-element set correspond to binary strings of length n. Write 1 if an element is selected and 0 otherwise. Hence there are \(2^n\) subsets.

## 5. Counting onto functions

Number of surjections from an m-element set to an n-element labeled set:
\[
\sum_{j=0}^{n}(-1)^j\binom nj(n-j)^m.
\]
This is inclusion–exclusion: subtract functions that miss at least one codomain element.

Example: onto functions from a 3-element set to a 2-element set:
\[
2^3-\binom21 1^3=8-2=6.
\]

## 6. Circular arrangements

For n distinct objects arranged around a circle, rotations are considered identical:
\[
(n-1)!.
\]
Reason: fix one object as an anchor, then arrange the remaining n−1 objects.

If mirror images are also considered identical, a further division by 2 is valid for n≥3 with distinct objects.

## 7. Worked problems

**A.** Number of 4-letter strings from 5 symbols with no equal adjacent symbols:
\[
5\cdot4^3=320.
\]

**B.** Number of subsets of a 7-element set containing a particular element:
choose freely among the other six, giving \(2^6=64\).

**C.** Number of onto functions from a 4-element set to a 2-element set:
\[
2^4-2(1^4)=14.
\]

## 8. Practice

1. Count length-5 strings over 3 symbols with no equal adjacent symbols.
2. Count subsets of a 9-element set containing a specified pair.
3. Count onto functions from a 3-element set to a 3-element set.
4. Count circular arrangements of 6 distinct people, rotations identical.
5. Count length-4 decimal strings with at least one 7.

### Answers

1. \(3\cdot2^4=48\).
2. \(2^7=128\).
3. \(3!=6\), since an onto function between equal finite sizes is bijective.
4. \(5!=120\).
5. \(10^4-9^4=10,000-6,561=3,439\).

## Exam checklist

- Decide whether objects are labeled or identical.
- Decide whether order and rotation matter.
- For “at least one”, try complement counting.
- For onto functions, use inclusion–exclusion.
- State what the bijection maps and why it is reversible.
