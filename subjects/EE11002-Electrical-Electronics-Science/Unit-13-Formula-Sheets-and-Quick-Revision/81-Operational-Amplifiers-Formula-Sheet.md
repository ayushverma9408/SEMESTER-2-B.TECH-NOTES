# Lesson 81 — Operational Amplifiers — Formula Sheet and Concept Checks

**Subject:** EE11002 — Electrical and Electronics Science  
**Use:** Last-minute revision and formula verification. Formulae are accompanied by assumptions and conceptual checks; they are not a substitute for the derivations in earlier lessons.

## Ideal op-amp assumptions under negative feedback

- Input currents: $I_+=I_-=0$.
- In linear closed-loop operation: $V_+\approx V_-$ (virtual short).
- The virtual-short approximation is not valid when the output is saturated or feedback is positive/open-loop.

## Common configurations

- Inverting amplifier: $A_v=V_o/V_i=-R_f/R_{in}$.
- Non-inverting amplifier: $A_v=1+R_f/R_g$.
- Inverting summing amplifier: $V_o=-R_f(V_1/R_1+V_2/R_2+\cdots)$.
- Difference amplifier with matched resistor ratios: $V_o=(R_2/R_1)(V_2-V_1)$ for the standard configuration and stated polarity.
- Ideal inverting integrator: $V_o(t)=-\dfrac{1}{RC}\int V_i(t)\,dt$ (plus initial-condition term).
- Ideal inverting differentiator: $V_o=-RC\,dV_i/dt$.

## Practical limits

- Output cannot exceed the available output swing.
- Slew rate limits maximum output voltage change per unit time.
- Finite gain-bandwidth, input offset, bias currents and noise cause departures from the ideal model.

## Concept checks

1. Why is the inverting input called virtual ground in some circuits? Negative feedback holds it near the grounded non-inverting input, but it is not physically connected to ground.
2. What happens if the calculated output exceeds the rails? The amplifier saturates or clips.
3. What does the minus sign in an inverting gain mean? Output polarity is inverted relative to input in the linear region.
4. Does an ideal op-amp draw input current? No.
5. Why is a practical differentiator bandwidth-limited? To reduce high-frequency noise amplification and improve stability.

## Exam traps

- Apply virtual short only with negative feedback and linear operation.
- Keep the sign in inverting configurations.
- For a summing amplifier, account for every input resistor separately.
- Check output swing after calculating the ideal output.

## Revision routine

- [ ] Rewrite the formulae from memory and define every symbol.
- [ ] State the assumptions under which each formula is valid.
- [ ] Solve one numerical problem without looking at the worked examples.
- [ ] Explain the concept checks aloud and correct any uncertain answer.
