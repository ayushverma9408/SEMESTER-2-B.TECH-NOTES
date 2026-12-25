# Lesson 39 — Multiplexers and Applications

## 1. What is a multiplexer?

A multiplexer (MUX) is a **many-to-one** combinational circuit. Select lines choose which data input is connected to the output.

A \(2^n\)-to-1 MUX has \(2^n\) data inputs, \(n\) select lines and one output.

## 2. 2-to-1 MUX

Inputs: \(I_0,I_1\); select: \(S\); output: \(Y\).

| S | Y |
|---:|---|
| 0 | \(I_0\) |
| 1 | \(I_1\) |

Boolean equation:

\[
\boxed{Y=\bar S I_0+SI_1}
\]

When \(S=0\), the first term selects \(I_0\). When \(S=1\), the second term selects \(I_1\).

## 3. 4-to-1 MUX

A 4-to-1 MUX has inputs \(I_0,I_1,I_2,I_3\), select lines \(S_1,S_0\), and output \(Y\).

| \(S_1S_0\) | Output |
|---|---|
| 00 | \(I_0\) |
| 01 | \(I_1\) |
| 10 | \(I_2\) |
| 11 | \(I_3\) |

\[
Y=\bar S_1\bar S_0I_0+\bar S_1S_0I_1+S_1\bar S_0I_2+S_1S_0I_3
\]

## 4. Worked example

A 4-to-1 MUX has \(I_0=0,I_1=1,I_2=1,I_3=0\). If \(S_1S_0=10\), the selected input is \(I_2\). Therefore, \(Y=1\).

## 5. Implementing a Boolean function

A MUX can implement logic by connecting variables or constants to data inputs and using other variables as select lines. The reliable procedure is:

1. Choose select variables.
2. List all select combinations.
3. For each combination, simplify the function with the select variables fixed.
4. Connect the resulting 0, 1, or remaining variable expression to the corresponding data input.

## 6. Applications

- Selecting one data source from many.
- Sharing a communication channel.
- Input selection inside processors and digital systems.
- Implementing Boolean functions.

## 7. Common mistakes

- Confusing data inputs with select lines.
- Reversing the order \(S_1S_0\).
- Assuming a 4-to-1 MUX has four select lines; it has two.
- Forgetting that the output follows exactly one selected data input.

## 8. Practice

1. How many select lines are needed for an 8-to-1 MUX? **Answer:** 3.
2. How many data inputs does a 16-to-1 MUX have? **Answer:** 16.
3. For a 2-to-1 MUX, what is selected when \(S=0\)? **Answer:** \(I_0\).
4. Is a MUX many-to-one or one-to-many? **Answer:** Many-to-one.
5. A 4-to-1 MUX has select 11. Which input is selected? **Answer:** \(I_3\).

## 9. Quick formula

\[
\boxed{\text{Number of data inputs}=2^{\text{number of select lines}}}
\]