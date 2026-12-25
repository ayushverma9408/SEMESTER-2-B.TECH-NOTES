# Lesson 80 — BJT and MOSFET — Formula Sheet and Concept Checks

**Subject:** EE11002 — Electrical and Electronics Science  
**Use:** Last-minute revision and formula verification. Formulae are accompanied by assumptions and conceptual checks; they are not a substitute for the derivations in earlier lessons.

## BJT relationships

- $I_E=I_C+I_B$.
- Common-emitter current gain: $\beta=I_C/I_B$.
- Common-base current gain: $\alpha=I_C/I_E$.
- Relationship: $\beta=\alpha/(1-\alpha)$ and $\alpha=\beta/(1+\beta)$.
- Approximate silicon base-emitter drop in a simple model: use the value specified by the problem; 0.7 V is a common first approximation.
- For a simple fixed-bias NPN circuit: $I_B=(V_{CC}-V_{BE})/R_B$ and $I_C\approx\beta I_B$ only if the active-region assumption is valid.
- Collector loop: $V_{CE}=V_{CC}-I_CR_C$ for the stated simple circuit with emitter grounded.

## Enhancement NMOS region checks

- Cutoff: $V_{GS}\le V_{th}$.
- Triode/linear: $V_{GS}>V_{th}$ and $0\le V_{DS}<V_{GS}-V_{th}$.
- Saturation: $V_{GS}>V_{th}$ and $V_{DS}\ge V_{GS}-V_{th}$.
- These are the long-channel enhancement-NMOS region conditions in the basic model; use the device model given in the question for current equations.

## Concept checks

1. Why is the BJT base thin? To reduce recombination and allow most injected carriers to reach the collector.
2. What defines active operation for a typical NPN BJT? BE forward biased and BC reverse biased.
3. Why can $I_C=\beta I_B$ fail? The transistor may be saturated, cut off, or outside the assumed active-region model.
4. Why is MOSFET gate current ideally tiny? The gate is insulated from the channel.
5. Is MOSFET threshold voltage the same as a guaranteed fully-on gate voltage? No; threshold marks the onset criterion, not necessarily low-resistance full enhancement.

## Exam traps

- Check the assumed BJT region after calculating $I_C$ and $V_{CE}$.
- Do not assume a transistor remains active if the collector circuit cannot supply the calculated current.
- For MOSFET region selection, compare $V_{DS}$ with the overdrive $V_{GS}-V_{th}$.
- Distinguish enhancement and depletion device conventions.

## Revision routine

- [ ] Rewrite the formulae from memory and define every symbol.
- [ ] State the assumptions under which each formula is valid.
- [ ] Solve one numerical problem without looking at the worked examples.
- [ ] Explain the concept checks aloud and correct any uncertain answer.
