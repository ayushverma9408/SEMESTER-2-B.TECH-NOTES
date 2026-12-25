# Lesson 106 — Digital Logic Design and Troubleshooting Challenge

## 1. Translate the requirement into Boolean logic

A digital design question is easiest when converted into a truth table before selecting gates.

Suppose an output \(F\) must be HIGH whenever input \(C\) is HIGH, regardless of \(A\) and \(B\). For three variables ordered as \(ABC\), the HIGH rows are:

\[
001,\ 011,\ 101,\ 111
\]

These correspond to minterms \(m(1,3,5,7)\), so:

\[
F(A,B,C)=\Sigma m(1,3,5,7)=C
\]

The simplification is sensible: the output depends only on \(C\).

## 2. Implement the same function using a 4:1 MUX

A 4:1 multiplexer has two select inputs. Choose \(A\) and \(B\) as the select lines.

For each fixed value of \(AB\), the output must equal \(C\). Therefore connect:

\[
I_0=C,\quad I_1=C,\quad I_2=C,\quad I_3=C
\]

The MUX output is then \(F=C\), independent of the selected data input.

This is a useful design technique: treat the unselected variable as the MUX data function and determine each data input from the truth table.

## 3. A second simplification example

Simplify:

\[
F=AB+AB'+A'B
\]

Group the first two terms:

\[
AB+AB'=A(B+B')=A
\]

Therefore:

\[
F=A+A'B
\]

Using the absorption identity \(X+X'Y=X+Y\):

\[
\boxed{F=A+B}
\]

Check the four input combinations for \(A,B\): the output is 0 only when both inputs are 0.

## 4. Troubleshooting checklist

| Symptom | First checks |
|---|---|
| Output is always 0 | Supply/ground in the logic model, output connection, active-high vs active-low convention |
| Output is always 1 | Stuck input, inverted output interpretation, missing complement |
| Only some rows are wrong | Variable order, minterm numbering, select-line order |
| MUX output differs from truth table | Data-input mapping and select-bit significance |
| Simplified expression fails | Recheck grouping and use a truth-table equivalence check |

For three variables, minterm index is the binary value of \(ABC\), with \(A\) as the most significant bit. For example, \(ABC=101_2\) is minterm 5.

## 5. Practice

A function is HIGH for minterms \(m(0,2,4,6)\) in variable order \(ABC\). Simplify it.

The listed binary combinations are 000, 010, 100 and 110. In every row \(C=0\), while \(A\) and \(B\) vary.

\[
\boxed{F=C'}
\]

## 6. Common errors

- Changing variable order halfway through a minterm problem.
- Treating \(A'B\) as \(AB'\).
- Forgetting that adjacent K-map cells differ in exactly one variable.
- Mapping MUX select lines in the reverse order.
- Confusing an active-low output with a logic function that is always zero.

**Exam takeaway:** Build the truth table, label the variable order, simplify, then verify the expression against every row or with an equivalent MUX mapping.