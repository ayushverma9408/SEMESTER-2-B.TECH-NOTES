# EE12002 — Endsem Practice Paper

**Status:** Original comprehensive practice paper, not a previous-year paper.  
**Suggested time:** 90 minutes · **Total:** 50 marks

## Section A — Short answers (10 × 2 = 20 marks)

1. Define Thevenin voltage.
2. State the relation between Thevenin and Norton equivalents.
3. Why is superposition limited to linear circuits?
4. Define active power and give its SI unit.
5. State the balanced star line-phase relations.
6. Distinguish a clipper and a clamper.
7. What is the depletion region?
8. Why are NAND and NOR called universal gates?
9. Define virtual short in an op-amp.
10. Define slew rate.

## Section B — Numerical and explanation (5 × 4 = 20 marks)

11. A network has Vth = 20 V, Rth = 5 ohm and RL = 5 ohm. Find load current, load voltage and load power.
12. A balanced three-phase load takes 415 V line voltage and 4 A line current at power factor 0.8. Find active power.
13. A balanced delta load has line current 9 A. Find phase current.
14. An inverting op-amp has Rf = 60 kohm and Rin = 15 kohm. Find ideal gain and output for input 0.2 V, assuming linear operation.
15. Explain how a Zener diode can act as a voltage reference and why current limiting is needed.

## Section C — Integrated practical reasoning (2 × 5 = 10 marks)

16. A measured waveform differs from the expected waveform. Explain five possible reasons and describe what should be checked before drawing a conclusion.
17. Compare the role of the diode in a clipper with its role in a PN-junction V–I characteristic experiment.

## Model answer outline

1. Open-circuit terminal voltage.
2. Vth = IN Rth and RN = Rth.
3. The response must obey additivity and homogeneity.
4. Average electrical power transferred to the load; watt.
5. VL = sqrt(3)Vph; IL = Iph.
6. Clipper limits a waveform portion; clamper shifts its DC level.
7. Region near the junction depleted of mobile carriers.
8. Either gate alone can implement any Boolean function.
9. With negative feedback in linear operation, input-terminal voltages are approximately equal.
10. Maximum rate of output-voltage change, usually V/us.
11. IL = 20/(5+5) = 2 A; VL = 10 V; PL = 20 W.
12. P = sqrt(3)×415×4×0.8 = about 2.30 kW.
13. Iph = 9/sqrt(3) = about 5.20 A.
14. Av = −60/15 = −4; output = −0.8 V.
15. In its specified reverse-breakdown region, the Zener voltage is approximately regulated over a permitted current range; a series resistance limits current.
16. Examples: component tolerance, source variation, loading, wiring/contact resistance, instrument settings or measurement uncertainty. Check setup and ranges against the manual.
17. In a clipper, diode conduction selects the portion limited; in a characteristic experiment, the diode's current-voltage behavior is studied.

## Marking guidance

Show formula, substitution and units for numerical questions. For explanations, award credit for correct principle, assumptions and practical limitations.
