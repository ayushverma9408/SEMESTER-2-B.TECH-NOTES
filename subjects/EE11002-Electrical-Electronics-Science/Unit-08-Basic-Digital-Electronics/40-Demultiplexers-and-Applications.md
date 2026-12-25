# Lesson 40 — Demultiplexers and Applications

## 1. What is a demultiplexer?

A demultiplexer (DEMUX) is a **one-to-many** combinational circuit. It takes one data input and routes it to one of several outputs, according to the select lines.

A 1-to-\(2^n\) DEMUX has one data input, \(n\) select lines and \(2^n\) outputs.

## 2. 1-to-2 DEMUX

Input \(D\), select \(S\), outputs \(Y_0,Y_1\).

| S | \(Y_0\) | \(Y_1\) |
|---:|---|---|
| 0 | D | 0 |
| 1 | 0 | D |

\[
\boxed{Y_0=D\bar S},\qquad \boxed{Y_1=DS}
\]

Exactly one output receives the input data for a valid select state.

## 3. 1-to-4 DEMUX

It has input \(D\), select lines \(S_1,S_0\), and outputs \(Y_0\) through \(Y_3\).

| \(S_1S_0\) | \(Y_0\) | \(Y_1\) | \(Y_2\) | \(Y_3\) |
|---|---|---|---|---|
| 00 | D | 0 | 0 | 0 |
| 01 | 0 | D | 0 | 0 |
| 10 | 0 | 0 | D | 0 |
| 11 | 0 | 0 | 0 | D |

Equations:

\[
Y_0=D\bar S_1\bar S_0
\]
\[
Y_1=D\bar S_1S_0
\]
\[
Y_2=DS_1\bar S_0
\]
\[
Y_3=DS_1S_0
\]

## 4. Worked example

A 1-to-4 DEMUX receives \(D=1\), with select \(S_1S_0=10\). Output \(Y_2\) receives 1; all other outputs are 0.

If \(D=0\), every output is 0 regardless of the select state.

## 5. MUX versus DEMUX

| Feature | MUX | DEMUX |
|---|---|---|
| Direction | Many-to-one | One-to-many |
| Data inputs | Many | One |
| Data outputs | One | Many |
| Main purpose | Select a source | Route data to a destination |

## 6. Applications

- Routing a data signal to one destination.
- Serial-to-parallel distribution concepts.
- Communication and channel selection.
- Address-based device selection in digital systems.

## 7. Practice

1. How many select lines does a 1-to-8 DEMUX need? **Answer:** 3.
2. What happens to unselected outputs? **Answer:** They remain 0 in the active-high ideal circuit shown.
3. Is a DEMUX many-to-one? **Answer:** No, it is one-to-many.
4. For select 01 in a 1-to-4 DEMUX, which output receives \(D\)? **Answer:** \(Y_1\).
5. State one difference between MUX and DEMUX. **Answer:** MUX selects one of many inputs; DEMUX routes one input to one of many outputs.

## 8. Exam tip

Always write the select-line order above the truth table. Confirm the output index using binary select values before writing equations.