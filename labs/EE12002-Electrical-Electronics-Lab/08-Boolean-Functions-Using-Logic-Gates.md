# Experiment 8 — Implementation of Boolean Functions Using Logic Gates

## Aim
To implement specified Boolean functions using basic logic gates and verify their truth tables.

## Apparatus
Digital logic trainer or breadboard, regulated logic supply matching the IC family, logic-gate ICs, connecting wires, switches and logic probe/LED indicators with appropriate resistors.

## Theory
Boolean variables take values 0 or 1. The basic operations are:

| Operation | Symbol | Meaning |
|---|---|---|
| AND | \(A\cdot B\) | 1 only if both inputs are 1 |
| OR | \(A+B\) | 1 if at least one input is 1 |
| NOT | \(\overline A\) | Complement of A |
| NAND | \(\overline{AB}\) | Complement of AND |
| NOR | \(\overline{A+B}\) | Complement of OR |
| XOR | \(A\oplus B\) | 1 when inputs differ |
| XNOR | \(\overline{A\oplus B}\) | 1 when inputs agree |

NAND and NOR are universal gates: any Boolean function can be implemented using only NAND gates or only NOR gates.

For example, the function
\[
F(A,B)=\overline A B + A\overline B
\]
is XOR. Its truth table is:

| A | B | \(\overline A\) | \(\overline B\) | F |
|---:|---:|---:|---:|---:|
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 | 0 |

Use the function specified by the instructor for the actual experiment; the example above only demonstrates the method.

## Procedure
1. Write the given Boolean expression and construct its truth table before wiring.
2. Simplify the expression if required, showing each Boolean-algebra step.
3. Identify the IC pinout from its datasheet; do not rely on memory alone.
4. With supply OFF, connect the IC supply pins and ground to the trainer’s specified logic rails.
5. Build the logic network, ensuring unused inputs are tied to a defined logic level as instructed.
6. Obtain instructor verification, then power the circuit using the correct logic voltage.
7. Apply every input combination and record the output.
8. Compare measured outputs with the theoretical truth table; switch OFF before rewiring.

## Observation table
Use one row for every input combination. For an \(n\)-input function there are \(2^n\) combinations.

| A | B | C (if used) | Theoretical F | Observed F |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | | |
| 0 | 0 | 1 | | |
| 0 | 1 | 0 | | |
| 0 | 1 | 1 | | |
| 1 | 0 | 0 | | |
| 1 | 0 | 1 | | |
| 1 | 1 | 0 | | |
| 1 | 1 | 1 | | |

## Verification
The circuit is verified when every observed output agrees with the theoretical truth table. If a row differs, check IC orientation, supply pins, input wiring, floating inputs and the expression’s simplification.

## Precautions and common errors
- Use the exact supply voltage specified for the IC family.
- Check pin numbers and notch orientation from the datasheet.
- Never leave CMOS inputs floating.
- Do not short logic outputs together.
- Switch OFF before changing connections.

## Viva questions
1. What is a Boolean function?
2. State the truth table of AND, OR and NOT.
3. Why are NAND and NOR called universal gates?
4. What is the difference between XOR and OR?
5. What is a minterm?
6. What is a truth table used for?
7. Why should unused logic inputs not float?
8. How can a Boolean expression be implemented using NAND gates only?

## Result
The specified Boolean function was implemented and [verified/not verified] against its complete truth table.

## Logic-gate symbol and signal-flow illustrations

A simple two-input AND implementation:

\`\`\`text
 A ─────┐
        ├──[ AND ]──── F = A · B
 B ─────┘
\`\`\`

An inverter:

\`\`\`text
 A ─────────[ NOT ]○──── F = NOT A
\`\`\`

A two-input XOR function can be built from the expression:
\[
F=\overline A B+A\overline B.
\]

## Example logic waveform

For \(F=A\oplus B\), the output is high only while the two inputs differ. The following timing sketch uses equal time slots for the four input combinations.

\`\`\`text
Time slot:  | 00 | 01 | 10 | 11 |
A:          |  0 |  0 |  1 |  1 |
B:          |  0 |  1 |  0 |  1 |
F = A XOR B:|  0 |  1 |  1 |  0 |
\`\`\`

The table is a digital timing illustration, not a physical voltage-versus-time scale. Use the truth table for verification.
