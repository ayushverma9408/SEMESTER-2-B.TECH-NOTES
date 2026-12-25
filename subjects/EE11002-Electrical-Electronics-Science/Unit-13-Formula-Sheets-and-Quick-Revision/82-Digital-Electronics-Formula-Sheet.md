# Lesson 82 — Digital Electronics — Formula Sheet and Concept Checks

**Subject:** EE11002 — Electrical and Electronics Science  
**Use:** Last-minute revision and formula verification. Formulae are accompanied by assumptions and conceptual checks; they are not a substitute for the derivations in earlier lessons.

## Boolean identities

- Identity: $A+0=A$ and $A\cdot1=A$.
- Null: $A+1=1$ and $A\cdot0=0$.
- Idempotent: $A+A=A$ and $AA=A$.
- Complement: $A+A'=1$ and $AA'=0$.
- Absorption: $A+AB=A$ and $A(A+B)=A$.
- De Morgan: $(A+B)'=A'B'$ and $(AB)'=A'+B'$.
- XOR: $A\oplus B=A'B+AB'$.

## K-map rules

- For $n$ variables, the map has $2^n$ cells.
- Group 1s for SOP minimisation; group 0s for POS minimisation.
- Groups must contain powers of two cells: 1, 2, 4, 8, ...
- Use the largest valid groups; wrapping across edges is allowed, diagonal adjacency is not.
- Don't-care cells may be used when they simplify the expression; they need not be included.

## Adders and data routing

- Half adder: $S=A\oplus B$, $C=AB$.
- Full adder: $S=A\oplus B\oplus C_{in}$; $C_{out}=AB+AC_{in}+BC_{in}$.
- A $2^n:1$ multiplexer needs $n$ select lines.
- A 1:$2^n$ demultiplexer has $2^n$ output lines and $n$ select lines.

## Concept checks

1. Why are NAND and NOR universal? Each can be combined to implement NOT, AND and OR, and therefore any Boolean function.
2. Can K-map edge cells be grouped together? Yes; the map wraps around.
3. Are diagonal cells adjacent? No.
4. Does a MUX generate multiple independent outputs from one data input? No; that is the DEMUX's routing role.
5. Does a half adder accept carry-in? No; a full adder does.

## Exam traps

- Preserve variable order and Gray-code ordering in K-map labels.
- Mark minterm indices consistently with the stated variable order.
- Do not include a don't-care unless it helps form a larger valid group.
- Check both sum and carry equations in adder problems.

## Revision routine

- [ ] Rewrite the formulae from memory and define every symbol.
- [ ] State the assumptions under which each formula is valid.
- [ ] Solve one numerical problem without looking at the worked examples.
- [ ] Explain the concept checks aloud and correct any uncertain answer.
