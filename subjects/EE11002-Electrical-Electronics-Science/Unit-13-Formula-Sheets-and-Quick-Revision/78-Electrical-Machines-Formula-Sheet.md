# Lesson 78 — Electrical Machines — Formula Sheet and Concept Checks

**Subject:** EE11002 — Electrical and Electronics Science  
**Use:** Last-minute revision and formula verification. Formulae are accompanied by assumptions and conceptual checks; they are not a substitute for the derivations in earlier lessons.

## DC machines

- Generated emf: $E_g=\dfrac{P\Phi ZN}{60A}$.
- Back emf in a simple DC motor model: $E_b=V-I_aR_a$ (include brush drop if the problem specifies it).
- Developed electromagnetic power: $P_{dev}=E_bI_a$ for motor operation in the basic model.
- Symbols: $P$ poles, $\Phi$ flux per pole in Wb, $Z$ total armature conductors, $N$ speed in rpm, $A$ parallel paths.

## Transformers

- Ideal turns/voltage ratio: $V_1/V_2=N_1/N_2$.
- Ideal current ratio: $I_1/I_2=N_2/N_1$.
- Sinusoidal emf equation: $E=4.44fN\Phi_m$ per winding.
- Copper loss: $P_{cu}=I^2R$; core loss is commonly modelled as hysteresis plus eddy-current loss.
- Efficiency: $\eta=P_{out}/P_{in}\times100\%$.
- Percentage voltage regulation is commonly $(V_{NL}-V_{FL})/V_{FL}\times100\%$; follow the reference convention stated in the question.

## Three-phase induction motors

- Synchronous speed: $N_s=120f/P$ rpm.
- Slip: $s=(N_s-N_r)/N_s$; percentage slip is $100s$.
- Rotor frequency: $f_r=sf$.

## Concept checks

1. Why does a transformer require changing flux? Mutual induction requires changing flux linkage.
2. Why is transformer rating in kVA? Voltage and current determine heating more directly than load power factor.
3. At standstill, what is induction-motor slip? $s=1$.
4. At synchronous speed, what is ideal induction-motor slip? Zero; induction torque vanishes in the ideal steady-state model.
5. Why is a DC motor starter needed? To limit high initial armature current when back emf is initially zero.

## Exam traps

- Use consistent units in the DC emf equation.
- Do not confuse pole count with pole pairs in $N_s=120f/P$.
- Slip is a ratio, not a percentage, when used in $f_r=sf$.
- Distinguish input, output and developed power when calculating efficiency.

## Revision routine

- [ ] Rewrite the formulae from memory and define every symbol.
- [ ] State the assumptions under which each formula is valid.
- [ ] Solve one numerical problem without looking at the worked examples.
- [ ] Explain the concept checks aloud and correct any uncertain answer.
